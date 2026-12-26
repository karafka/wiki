# Consumer Lag Spikes and Offset Resets

A specific failure pattern can cause consumer lag to jump suddenly from near zero to the full topic retention window. That jump can mean hours or days of lag. The lag then drains slowly, and the pattern repeats on a regular schedule. This document explains the two main causes of this pattern, how to tell them apart, and what to do about each.

## Symptom Pattern

The observable symptoms are distinctive:

- Consumer lag for one or more topics rises near-vertically from about zero to the topic's full retention age. For example, lag can go from 0 seconds to 9 days within minutes
- The lag plateau sits at or near the retention ceiling, then drains slowly over several hours as the consumer reprocesses already-consumed messages
- The pattern repeats on a regular schedule - often daily - and may intensify during periods of higher deployment or scaling activity
- Only a subset of topics may be affected. Topics with higher message rates tend to show the most visible spikes. More messages are reprocessed per unit of time on those topics

The key diagnostic signal is the vertical rise. A genuine message backlog from slow consumption ramps up gradually at a finite slope. A near-instant jump to multi-day lag is only physically possible if the consumer's offset pointer has been moved backward to an older position. That is an offset rewind or an offset reset.

<p align="center">
  <img src="https://karafka.io/assets/misc/charts/consumer_groups_offset_rewinds/example-spikes.png" alt="consumer lag spikes caused by offset rewinds" />
</p>

## Rule Out Operational Causes First

Before investigating client or broker bugs, rule out the most common operational causes of the same symptom:

- Consumer downtime longer than the retention window. If a consumer group was stopped or severely lagging while the topic's retention policy trimmed past its committed offset, Kafka legitimately returns `offset_out_of_range`. The client then resets per `auto.offset.reset`. Karafka sets it from `initial_offset`, `earliest` by default, unless you set `auto.offset.reset` in the `kafka` scope. This is expected behavior, not a bug.
- Manual offset reset - an operator running `kafka-consumer-groups.sh --reset-offsets --to-earliest` or equivalent tooling against the group will produce an identical lag spike.
- Retention misconfiguration - `log.retention.ms` or `retention.bytes` set too aggressively relative to consumer throughput can cause the committed offset to continuously fall off the front of the log.

If none of these apply and the pattern recurs without any operator action, the bug classes below are the likely explanation.

## Root Cause: librdkafka Cooperative-Sticky Bugs

Three related librdkafka issues interact with the `cooperative-sticky` partition assignment strategy. The latest Karafka release ships librdkafka with the fixes for the first two.

- [#4686](https://github.com/confluentinc/librdkafka/issues/4686) - The direct cause of the lag-to-retention-ceiling pattern. During a cooperative rebalance, partitions a consumer is keeping (not losing) are implicitly resumed. This can cause the consumer to resume fetching from a previous stale position rather than from the correct committed offset. If retention has since trimmed that stale position, the next fetch gets an `offset_out_of_range` response. The client then resets per `auto.offset.reset`. With `earliest`, that pins lag at the full retention age. The librdkafka issue text describes the result as the consumer resuming "from a previous position". The offset_out_of_range path is the most common consequence when the stale position has aged out of the retention window.
- [#4059](https://github.com/confluentinc/librdkafka/issues/4059) - Manual commits sent during a cooperative rebalance can cause `illegal_generation` errors that trigger follow-up rebalances, which can cascade into an extended rebalance loop. This increases the frequency of rebalances and therefore the number of opportunities to hit #4686.
- [#3891](https://github.com/confluentinc/librdkafka/issues/3891) - When a consumer shuts down, the remaining consumers may experience several rapid successive rebalance cycles, each a further opportunity to trip #4686. A maintainer indicated in 2024 that this is likely the same root cause as #4059. The issue itself remains open on GitHub as of this writing.

### What Makes #4686 Fire

Bug #4686 does not require any explicit pause/resume from your application code. The implicit resume that `cooperative-sticky` issues on kept partitions during a rebalance is enough to trigger the stale-fetch-start path. Any `cooperative-sticky` consumer on a Karafka release without the fix is exposed whenever a rebalance occurs.

How far back the rewind goes depends on the stale position. If retention has trimmed it and `auto.offset.reset` is `earliest`, the reset lands at the full retention ceiling, not a small backward nudge. Each such rebalance produces a full-retention-age lag spike, which drains over hours as the consumer catches up, then repeats on the next rebalance.

### Why the Pattern Is Often Daily

A daily spike cadence typically points to a scheduled external trigger rather than random broker noise.

<table>
  <thead>
    <tr>
      <th>Trigger</th>
      <th>Mechanism</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Automatic dyno/container cycling</td>
      <td>Platforms like Heroku restart dynos about every 24 hours. Each restart causes a consumer to leave and rejoin the group, triggering a cooperative rebalance.</td>
    </tr>
    <tr>
      <td>Daily deployments</td>
      <td>A rolling deploy cycles every consumer instance in the group, generating a burst of membership transitions each of which is its own cooperative rebalance round.</td>
    </tr>
    <tr>
      <td>Scheduled autoscaling events</td>
      <td>If instances scale down and back up on a predictable schedule, the corresponding join/leave events follow the same cadence.</td>
    </tr>
  </tbody>
</table>

If the cadence accelerates, look for an increase in deployment frequency or more aggressive autoscaling. Also look for continuing broker instability that generates more rebalances above the baseline.

## Root Cause: Broker-Side Log Segment Race (Older Kafka Versions)

A separate class of bugs in older Apache Kafka broker versions is a race with log segment rolls. KAFKA-9543 can produce the lag pattern described above even when the consumer is keeping up fine. Unlike the librdkafka cooperative-sticky issue, these are broker-side races and affect all Kafka consumer clients, not just librdkafka-based ones.

### KAFKA-2236 (Kafka < 0.10.0)

**JIRA:** [KAFKA-2236](https://issues.apache.org/jira/browse/KAFKA-2236) - Fixed in Kafka **0.10.0.0** (May 2016)

A race condition affects the broker's offset request handler. While the broker answers one offset request, it reads the size of the newest log segment twice. If that segment is empty at the first read and takes an append before the second, the broker fails the request. It logs `Error while responding to offset request` with a `java.lang.ArrayIndexOutOfBoundsException` and returns an error with no offsets. The old Scala consumer reports it as `kafka.common.UnknownException`. This can fire even when the consumer has zero lag. It is a pure broker-side race. It happens more often when topics use aggressive time-based segment rolling (`segment.ms` set low). Each roll starts a fresh segment, so more rolls mean more chances for an append to land between the two reads.

If your brokers are on Kafka 0.8.x or 0.9.x and you see this error in the broker log, upgrade them to 0.10.0.0 or later.

### KAFKA-9543 (Kafka 2.4.0 - 2.5.0)

**JIRA:** [KAFKA-9543](https://issues.apache.org/jira/browse/KAFKA-9543) - Fixed in Kafka **2.5.1**

A regression introduced in Kafka 2.4.0. Consumers receive `offset_out_of_range` errors intermittently. When an error occurs, it coincides with a log segment roll, not with falling behind retention. The root cause is the leader's cached high watermark: after a roll, it can point to the old segment. A fetch from the high watermark can return records past the log end offset. The broker has appended them but not yet updated the log end offset. The consumer's next fetch is then above the log end offset, so the broker responds with `offset_out_of_range`. Kafka before 2.4 is not affected: it looks up the high watermark position on every fetch. The fix is [KAFKA-9838](https://issues.apache.org/jira/browse/KAFKA-9838).

Timing does not separate this regression from KAFKA-2236: both correlate with segment rolls. The broker version and the broker log do: KAFKA-2236 leaves an `ArrayIndexOutOfBoundsException` in the broker log, KAFKA-9543 leaves no broker-side error.

If you are running Kafka 2.4.0, 2.4.1, or 2.5.0, upgrading to 2.5.1 or later resolves it.

### Distinguishing the Broker Race from the librdkafka Bug

<table>
  <thead>
    <tr>
      <th>Signal</th>
      <th>librdkafka #4686 (cooperative-sticky)</th>
      <th>Broker-side segment race (KAFKA-2236 / KAFKA-9543)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Affected Kafka versions</td>
      <td>Any</td>
      <td>Kafka &lt; 0.10.0 or 2.4.0-2.5.0 specifically</td>
    </tr>
    <tr>
      <td>Affected client types</td>
      <td>librdkafka-based clients. The implicit resume needs <code>cooperative-sticky</code>.</td>
      <td>All consumer clients</td>
    </tr>
    <tr>
      <td>Timing</td>
      <td>Correlates with rebalance events</td>
      <td>Correlates with log segment roll events</td>
    </tr>
    <tr>
      <td>Broker error logs</td>
      <td>No broker-side error</td>
      <td>KAFKA-2236: <code>ArrayIndexOutOfBoundsException</code> visible in broker logs. KAFKA-9543: no broker-side error - only a normal segment-roll INFO log line.</td>
    </tr>
    <tr>
      <td>Reproducible by switching assignor?</td>
      <td>Yes - switching to <code>range</code>/<code>roundrobin</code> stops it</td>
      <td>No effect from changing assignor</td>
    </tr>
    <tr>
      <td>Fix</td>
      <td>Upgrade to the latest Karafka release</td>
      <td>Upgrade Kafka brokers to fixed version</td>
    </tr>
  </tbody>
</table>

## Confirming the Cause

### Enable Consumer Group Debug Logging

The most direct confirmation is to capture librdkafka internal logs around a spike onset. Set `debug` to `cgrp,fetch` in your Kafka configuration block:

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    config.kafka = {
      'bootstrap.servers': 'your-kafka:9092',
      # other settings...
      debug: 'cgrp,fetch'
    }
  end
end
```

!!! warning "Debug Mode in Production"

    `cgrp,fetch` is far less noisy than `all`, but it still generates significant log volume. Enable it only for a short diagnostic window and disable it once you have captured the event. If possible, capture on a single consumer instance and filter logs to the affected topic and partition names.

What to look for immediately after a rebalance in the debug output:

- A rebalance event followed by a resume on a partition the consumer is keeping (not gaining or losing)
- A fetch starting at an offset significantly behind the last committed position
- An `offset_out_of_range` response from the broker
- A subsequent reset to the earliest available offset

The combination of resume -> stale fetch position -> out-of-range -> reset-to-earliest is the fingerprint of #4686. If the out-of-range errors appear without a preceding rebalance, look at broker logs. If they correlate with segment roll timing there, the KAFKA-9543 race is more likely.

### Use `auto.offset.reset` as a Diagnostic Discriminator

Setting `auto.offset.reset` to `error` in your Kafka configuration converts silent offset resets into raised errors, making the event visible in monitoring. This is useful regardless of which root cause is present, because it converts "silent lag spike" into "visible stopped partition":

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    config.kafka = {
      'bootstrap.servers': 'your-kafka:9092',
      # other settings...
      'auto.offset.reset': 'error'
    }
  end
end
```

!!! danger "Operational Impact of `auto.offset.reset: error`"

    When `auto.offset.reset` is `error`, a partition that would otherwise silently reset will instead stop consuming and surface an error. You **must** have alerting on offset-reset errors and a runbook to seek the affected partitions to the correct position before enabling this. Do **not** use `auto.offset.reset: 'latest'` to resolve these errors - doing so skips all messages between the valid committed position and the live edge, causing data loss.

!!! note "This Only Protects a Known Position"

    `auto.offset.reset` is consulted only when a consumer has **no** valid position to fall back to - that is, when it picks up with an unknown position (`-1`), such as a brand-new consumer group or a partition whose committed offset is no longer within retention. In that situation `error` simply raises instead of silently jumping to `earliest`/`latest`; it does not preserve a position, because there is none to preserve. This flag prevents an *unnecessary* rewind when a valid committed offset exists - it is a diagnostic and a guard, not a mitigation for the underlying bug.

### Reading the `OffsetOutOfRange` Context

When an `offset_out_of_range` error appears in logs, the broker includes the partition's low and high watermarks alongside the requested offset. The watermark values identify which sub-case you are in:

<table>
  <thead>
    <tr>
      <th>Requested offset vs watermarks</th>
      <th>Indicates</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Requested offset &lt; low watermark</td>
      <td>The consumer's position (stale or committed) is below the oldest retained offset. This is the #4686 path or a genuine retention-overrun case.</td>
    </tr>
    <tr>
      <td>Requested offset &gt; high watermark</td>
      <td>The committed offset is ahead of the log end. This indicates broker data loss (unclean leader election, log truncation) or the KAFKA-9543 race. A broker-side data loss event during the original crash may have contributed to the bad state.</td>
    </tr>
  </tbody>
</table>

Upgrading to the latest Karafka release fixes the #4686 path, and upgrading Kafka brokers fixes the segment races. A genuine retention overrun is expected behavior, not a bug. A requested offset above the high watermark points to broker data loss or to the KAFKA-9543 race. The KAFKA-9543 race correlates with segment roll events and needs the broker upgrade. For the data loss case, investigate broker-side log integrity for the affected partitions.

## Mitigating the librdkafka Issue Without Upgrading

If upgrading to the latest Karafka release is **not** immediately feasible, two mitigations can meaningfully reduce or eliminate the spiking while you plan the upgrade. These are independent and can be combined.

### Switch to an Eager Partition Assignor

The implicit resume that a `cooperative-sticky` rebalance issues is what triggers #4686 in this pattern. Switching to an eager assignor (`range` or `roundrobin`) eliminates the implicit-resume path entirely. Eager rebalances revoke all partitions from all members first, then reassign. There is no "kept partition resume" step for the bug to exploit.

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    config.kafka = {
      'bootstrap.servers': 'your-kafka:9092',
      # other settings...
      'partition.assignment.strategy': 'range'
    }
  end
end
```

!!! danger "Eager Rebalances Pause the Entire Group"

    Eager assignors (`range`, `roundrobin`) pause consumption for the entire consumer group on every rebalance - every consumer stops processing, partitions are fully revoked, then reassigned. The trade-off versus `cooperative-sticky` is that individual rebalances are more disruptive but do **not** produce stale offset resets. For most applications this is an acceptable trade-off as a stopgap.

!!! warning "Switching Strategies Requires a Full Group Restart"

    `cooperative-sticky` and eager assignors are **not** compatible within the same consumer group during a transition. Mixed-strategy groups will fail with an `inconsistent_group_protocol` error. You **must** bring all consumer instances in the group down before restarting them with the new strategy. A rolling deploy while members are still using different strategies will break the group. Plan for a brief downtime window when making this change.

### Enable Static Group Membership

Static group membership (`group.instance.id`) allows a consumer to leave and rejoin the group without triggering a rebalance, provided it rejoins within `session.timeout.ms`. This directly attacks the most common rebalance trigger - routine process restarts and container/dyno cycling - which is typically the source of the daily cadence.

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    config.kafka = {
      'bootstrap.servers': 'your-kafka:9092',
      # other settings...
      'group.instance.id': "my-app-worker-#{ENV.fetch('INSTANCE_ID')}",
      'session.timeout.ms': 300_000
    }
  end
end
```

The `group.instance.id` **must** be stable across restarts. The rejoining consumer is then recognized as the same member. It **must** also be **unique** within the consumer group: no two consumers may share an ID. If the ID is not stable, every restart generates a new member identity and triggers a rebalance.

!!! tip "Deriving a Stable ID on Heroku and Kubernetes"

    On Heroku, the `DYNO` environment variable holds a stable slot name (`web.1`, `worker.2`) that persists across the daily dyno cycle:

    ```ruby
    'group.instance.id': "#{ENV.fetch('APP_NAME', 'my-app')}-#{ENV.fetch('DYNO')}"
    ```

    Be aware that Heroku documents `$DYNO` as not always being unique within an app - during a deploy or restart, two dynos may briefly share the same slot identifier. If this brief overlap is a concern, append a startup timestamp or process ID to the base value to guarantee uniqueness during transitions.

    On Kubernetes, the pod name from `metadata.name` (injected via the Downward API) serves the same purpose when using a `StatefulSet` or another controller that maintains stable pod names.

Pairing `group.instance.id` with a `session.timeout.ms` large enough to cover the worst-case restart duration is essential. If the consumer is offline longer than the session timeout, the broker still treats it as a new member and triggers a rebalance. A value of 5 minutes (`300_000` ms) is a reasonable starting point for most deployment scenarios.

!!! warning "Static Membership and Fencing"

    Each `group.instance.id` value must be globally unique within the consumer group. If two consumers share the same ID, under the classic rebalance protocol the **existing** member is fenced with a `fenced_instance_id` error (the new joiner takes over the assignment). Under the next-generation consumer group protocol (KIP-848) the behavior is reversed: the joining member is rejected with an `unreleased_instance_id` error and the existing member retains its assignment. See the [Errors and Troubleshooting FAQ](Basics-FAQ-Errors-and-Troubleshooting) for more on these errors.

## Permanent Fix: Upgrade to the Latest Karafka

Upgrading to the latest available Karafka release is the permanent resolution for the librdkafka issues described here that have a fix. These are #4686 and #4059. The broker-side segment races need a Kafka broker upgrade. Karafka ships bug fixes and patch releases frequently. Staying current means you automatically receive all cumulative fixes, including librdkafka updates. You do not have to track individual issue fix versions. Running significantly behind the latest release increases the risk of operating on known bugs that have already been resolved upstream.

Before upgrading, review the [upgrade guides](Upgrades-Upgrading) for any breaking changes between your current and target versions. Some version-to-version changes can produce consumer group behavior that looks similar to the offset-reset pattern described here. See the [Versions Lifecycle and EOL](Upgrades-Versions-Lifecycle-and-EOL) page for the current support status of each release series.

## See Also

- [Offset Management](Consumer-Groups-Offset-management) - How Karafka manages offset commits under normal conditions
- [Broker Failures and Fault Tolerance](Infrastructure-Broker-Failures-and-Fault-Tolerance) - How Karafka and librdkafka handle broker failures and leader elections
- [Debugging](Infrastructure-Debugging) - Systematic approach to debugging consumer processing issues
- [Upgrading Karafka](Upgrades-Upgrading) - Upgrade strategies, best practices, and recommendations for staying current
- [Versions Lifecycle and EOL](Upgrades-Versions-Lifecycle-and-EOL) - Current support status of each Karafka release series
- [Next-Generation Consumer Group Protocol (KIP-848)](Kafka-New-Rebalance-Protocol) - The next-generation consumer group protocol; requires a Kafka 4.0+ broker
- [librdkafka Configuration](Librdkafka-Configuration) - Reference for all librdkafka configuration properties including `partition.assignment.strategy`, `group.instance.id`, and `auto.offset.reset`
