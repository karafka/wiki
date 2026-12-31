# KIP-932 for Karafka

!!! warning "Work in Progress"

    This document is a work in progress used for development purposes. It is subject to constant changes as it tracks research and development work related to KIP-932. It should not be used for any assumptions about future APIs, features, or implementation details.

This document captures the design decisions, architectural choices, naming conventions, and the implementation plan for adding Kafka share group (KIP-932) support to Karafka. Share groups are a cooperative consumption model for queue-like workloads, shipping as GA in Apache Kafka 4.2.

!!! info "SG Means Share Group in This Document"

    Throughout this document, `SG` is shorthand for **Share Group**. Subscription Group is abbreviated `SuG` specifically to avoid colliding with this term. Older wiki content (auto-generated changelog mirrors) may still use `SG` for Subscription Group, since it is sourced verbatim from the real repos.

**Key constraint:** librdkafka share consumer APIs were not yet available at the time of planning. The design targets a fake-broker-first approach so that Karafka-layer work can proceed independently of librdkafka timelines. librdkafka now ships a preview share consumer implementation, and `karafka-rdkafka` exposes it as `Rdkafka::ShareConsumer`. Its API may change and it is not recommended for production use. The Karafka share-group runtime is not implemented yet, so an active share group raises `Karafka::Errors::ShareGroupsNotImplementedError` at startup.

!!! success "Status Update (2026-09): Routing Layer Merged"

    The share-group **routing layer** has been merged ([karafka#3345](https://github.com/karafka/karafka/pull/3345), targeting Karafka 2.6.2). Shipped: the `share_group` routing block, mode-first `Routing::{ConsumerGroups,ShareGroups}` namespaces with co-located contracts, `#group_type`/`#consumer_group?`/`#share_group?` introspection, `App.share_groups` plus chainable `App.routes.consumer_groups`/`App.routes.share_groups` views, `--include_share_groups`/`--exclude_share_groups` CLI filters (validated, also in swarm), cross-mode group-name uniqueness validation, share-group listing in `karafka info`, and the startup guard (`Karafka::Errors::ShareGroupsNotImplementedError`, raised at listeners assembly and pre-fork in the swarm supervisor). Namespace details in this document have been updated to match what shipped; the runtime (polling loop, share consumer runtime, ack API, processing strategies) remains as planned below.

!!! success "Status Update (2026-09): Consumer Class Hierarchy Merged"

    The mode-aware **consumer class hierarchy** has been merged ([karafka#3358](https://github.com/karafka/karafka/pull/3358), targeting Karafka 2.6.2), completing the second half of Phase 0 step 5. Shipped: `Karafka::Consumers::Base` (mode-agnostic machinery) with `Consumers::ConsumerGroup` (all current offset/pause/seek behavior) and `Consumers::ShareGroup` (share consumer shell). `Karafka::BaseConsumer` is now a backwards-compatible alias of `Consumers::ConsumerGroup`, and `Karafka::ShareConsumer` is the flat, user-facing base for share-group consumers (aliasing `Consumers::ShareGroup`). The share consumer exposes the ack API (`#mark_accepted`, `#mark_released`, `#mark_rejected`, `#extend_lock!`) as stubs that currently raise `NotImplementedError` until the runtime lands. The routing contracts now also validate consumer mode: a consumer-group topic must use a consumer-group consumer (inheriting `Karafka::BaseConsumer`) and a share-group topic must use a share consumer (inheriting `Karafka::ShareConsumer`), so a consumer can never be wired onto the wrong mode. **No flat `ShareGroupConsumer`/`ConsumerGroupConsumer` aliases were introduced** - the canonical classes are namespace-first, mirroring the routing layer, with `ShareConsumer` the only flat share primitive. Naming and namespace details in this document have been updated to match what shipped.

## Fundamental Differences Between Consumer Groups and Share Groups

### Consumer Groups (Current Karafka Model)

- Exclusive partition ownership: one partition to one consumer
- Offsets as a monotonic watermark per partition
- Parallelism capped by partition count
- Ordered processing within a partition
- Batch-oriented: poll returns all records from assigned partitions, application acks via offset commit
- Head-of-line blocking: one slow message stalls the partition

### Share Groups (KIP-932)

- No partition ownership; broker hands out individual records via time-bounded acquisition leases
- Lock duration defaults to 30s (`group.share.record.lock.duration.ms`)
- Consumers can exceed partition count
- No ordering guarantees across records
- Per-record acknowledgment: ACCEPT, RELEASE, REJECT, RENEW
- Broker tracks delivery counts; archives records after configurable max deliveries (default 5)
- No seek, no offset manipulation from the client
- Membership coordinated via `ShareGroupHeartbeat`, with a process similar to KIP-848
- Consumer and share groups share the same broker namespace; names must not collide

**No lock renewal in the librdkafka preview:** the preview share consumer supports only ACCEPT, RELEASE, and REJECT acknowledgments. It has no acquisition-lock renewal. Parts of this design marked **(needs RENEW)** depend on lock renewal, so they do not run on librdkafka until it ships RENEW. The in-memory fake broker is planned to include renew, so this work can start before librdkafka does.

### Semantic Consequences for Karafka

- **No partition affinity:** records with the same key may land on different consumers
- **No batch boundary:** records can be in-flight across polls
- **No partition pause:** there is no per-partition anything on the client side
- **Lock clock starts at fetch time, not poll time:** prefetched records can expire while buffered
- **Virtual partitions work on a poll batch:** Pro share-group virtual partitions process the records of a single partition from a poll batch in parallel, with the consumer-group API and without the offset machinery

## Core Architectural Decisions

### Polling Model: Tight Loop, Not Aggressive Prefetch

The architecture follows Spring Kafka's approach: **do not fetch more than you can immediately process.** The loop is:

```text
loop:
  wait for free worker slot
  poll(timeout)
  hand records to worker(s)
  worker processes and acks
  (loop; next poll happens when another slot frees)
```

This sidesteps the prefetch-expiry problem (records acquired by the broker but sitting in local buffers until their lock expires) by never asking for records the application is not ready to process.

### Scaling: Horizontal via Concurrency, Not Vertical via Batching

Throughput scales by running more share consumer instances, not by making each consumer process more records at once. Three tuning dimensions:

1. **`concurrency` per share group** - number of share consumer instances (threads) in one process
2. **`max_messages_per_job` per topic** - records per poll/processing unit
3. **Number of processes deployed** - horizontal scaling at the process level

This matches what KIP-932 was designed around: elastic scaling by adding consumers without over-partitioning.

### Threading: Thread Per Consumer Instance

Each share consumer instance owns its thread for the lifetime of the subscription group. librdkafka consumer instances have state that is expensive to set up and tear down; long-lived threads with dedicated consumers is the simplest and cheapest mapping.

- N threads = N `KafkaShareConsumer` instances
- Ruby GIL impact depends on workload; threading primarily helps when processing is I/O-bound
- Shared process resources (DB pools, logging, instrumentation) across threads

### The Share Consumer Handle Is Not Thread-Safe

The share consumer handle is **not thread-safe by design** (matching KIP-932): use one share consumer per thread. librdkafka gates the handle on the calling thread for the duration of a call such as `#poll` or `#subscription` and rejects a call from another thread with an `RdkafkaError` with code `conflict`. The acknowledge calls are gated the same way. `#events_poll` and `#events_poll_nb` are never rejected. `#close` may be called from any thread and waits for in-flight calls to finish before tearing down. Acks also batch internally within librdkafka.

Only at `workers_per_consumer: 1` can a worker ack without coordinating with other threads. Workers on other threads - a worker pool, or the delay manager thread that issues RENEW and RELEASE - can ack only if their calls are serialized with every other call on the handle; librdkafka allows one handle per thread or serialized access to a handle. The serialization mechanism is an open question.

### Subscription Groups Stay Mode-Homogeneous

A subscription group cannot mix consumer-group and share-group topics (protocols differ; one librdkafka consumer cannot subscribe as both kinds simultaneously). Auto-split mixed declarations at routing construction time with a warning.

### One Share Consumer Per Topic by Default

Cleaner backpressure, per-topic tuning, clearer ownership. Multi-topic share consumers are possible (Kafka allows it) but not the default.

### Isolated JobsQueue Per Mode

For share groups under the tight-loop model, a separate JobsQueue between poller and workers is not needed. Each share consumer thread is self-contained: poll, process, ack.

If a worker pool exists per consumer (for `workers_per_consumer > 1`), it is scoped to that consumer, not shared across modes.

## Consumer Instance Lifecycle

### Under Share Groups

- Consumer instance bound to **topic**, not partition
- Long-lived per topic across jobs
- No partition/offset identity on the consumer itself
- No `#partition`, `#offset`, `#coordinator` methods in the public API
- State that persisted across calls within a partition assignment now persists across calls within a topic assignment (roughly the lifetime of the process)

### Lifecycle Hooks

- **`#shutdown`** - retained, universal lifecycle hook when consumer is being torn down
- **`#revoked`** - consumer-group only, has no meaning under share groups
- **`#lock_expired(message)`** - new hook specific to share groups, called when a record's lock expires without being acked (optional; for cleanup of partial work)

### Messages and Partitions

- Batches under share groups may span multiple partitions
- Per-message access (`m.partition`, `m.offset`) remains available and reliable
- Batch-level partition aggregates are not meaningful by default (only under grouping JobsBuilders that enforce single-partition batches)

## Polling and Processing Model

### The Simple "Poll When Free" Loop

```ruby
loop do
  worker = pool.wait_for_free_slot
  records = consumer.poll(timeout)
  worker.assign(records)
  # Worker processes and acks (not concurrently with other calls on the handle); loop continues when worker frees
end
```

The worker pool size *is* the backpressure mechanism. When all workers are busy, the poller blocks. No separate capacity counter, no JobsQueue, no dispatch layer.

### Worker Pool Per Consumer

Default: `workers_per_consumer: 1` (pure tight loop - consumer thread does the processing itself).

For advanced cases (highly variable processing times, finer parallelism): `workers_per_consumer: N` spawns a small pool per consumer.

### librdkafka Prefetch Tuning

Less critical under the tight-loop model because prefetch stays naturally small, but still worth conservative defaults:

- `queued.min.messages` / equivalent should be sized to `workers * max_messages_per_job * small_factor`
- Not the streaming-workload defaults
- Surfaced as a Karafka-level config with sane defaults for job-queue workloads

### What Happens to Records on Process Crash

Broker's lock expiry (30s default) redelivers them to another consumer. No custom handling needed; this is the fail-safe built into share groups.

### Shutdown Path

- Stop polling
- Wait for in-flight workers to complete (or timeout)
- Ack any outstanding records (ACCEPT if completed, RELEASE if not)
- Close consumer

## Backoff, Retries, and Error Handling

### Four Patterns for Different Retry Semantics

<table>
  <thead>
    <tr>
      <th>Goal</th>
      <th>Pattern</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Retry with broker-decided timing</td>
      <td>Plain RELEASE</td>
    </tr>
    <tr>
      <td>Retry with precise delay, stays on this worker</td>
      <td>RENEW + in-worker sleep + retry <strong>(needs RENEW)</strong></td>
    </tr>
    <tr>
      <td>Retry with precise delay, goes back to group</td>
      <td>RENEW + delay structure + RELEASE <strong>(needs RENEW)</strong></td>
    </tr>
    <tr>
      <td>Retry with long delay (> lock ceiling)</td>
      <td>RELEASE + delay topic</td>
    </tr>
  </tbody>
</table>

### Delivery Count Semantics

- Broker increments delivery count on each acquisition
- RELEASE sends record back to broker, delivery count increments on next acquisition
- After `group.share.delivery.count.limit` (default 5), broker archives the record
- In-worker retry (RENEW without RELEASE) does not increment delivery count **(needs RENEW)**
- RENEW-then-RELEASE increments exactly once per cycle **(needs RENEW)**

### Delay Structure Design (needs RENEW)

A priority queue for delayed RELEASEs. Workers hand records with a deadline to a dedicated delay manager thread, which:

- Maintains records indexed by `min(next_renewal_deadline, release_deadline)`
- Issues RENEW before locks expire to keep records alive during backoff
- Issues RELEASE at the specified deadline
- Has bounded size; falls back to immediate RELEASE if full
- Drains via immediate RELEASE on shutdown (no persistence across restarts)
- Exceeding broker's lock-duration ceiling raises a clear error at config time

The delay manager's RENEW and RELEASE calls must not run concurrently with any other call on the handle.

### Lock Renewal for Long-Running Jobs (needs RENEW)

- User calls `extend_lock!(message)` manually, or
- Framework auto-renews based on heuristics (opt-in)
- Renewal happens at a configurable fraction of lock duration (default ~70%)
- Replaces the partition-pause-based LRJ pattern from consumer groups

### DLQ

- Pro only: the strategy (`Pro::Processing::ShareGroups::Strategies::Dlq`) and the routing feature (`Pro::Routing::Features::ShareGroups::DeadLetterQueue`) load only with Pro. Without Pro, `dead_letter_queue` on a share topic raises `NoMethodError` when the routes are drawn, like other Pro-only routing features
- OSS share groups keep the broker delivery count limit, release and redelivery, and `acknowledgements(unacknowledged:)`
- Initial implementation: client-side (REJECT + produce to DLQ topic)
- Future: broker-native DLQ when Kafka ships it
- Uses broker's delivery count as the retry limit signal
- Same DSL method name (`dead_letter_queue`) as consumer groups, different implementation internally

## Batching and JobsBuilder

### The Problem

A single poll may return records from multiple partitions. Users may want different grouping strategies for how those records get dispatched to processing units.

### JobsBuilder Concept

A first-class object per topic that decides how to split a poll result into jobs:

<table>
  <thead>
    <tr>
      <th>Builder</th>
      <th>Behavior</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>PerMessage</code> (default)</td>
      <td>N records, N jobs, one per record</td>
    </tr>
    <tr>
      <td><code>PerBatch</code></td>
      <td>N records, 1 job (or chunked by <code>max_messages_per_job</code>)</td>
    </tr>
    <tr>
      <td><code>PerPartition</code></td>
      <td>Records grouped by partition within the poll</td>
    </tr>
    <tr>
      <td><code>PerKey</code></td>
      <td>Records grouped by message key</td>
    </tr>
    <tr>
      <td><code>Custom</code></td>
      <td>User-supplied lambda or subclass</td>
    </tr>
  </tbody>
</table>

### Configuration

```ruby
share_group "x" do
  topic :events do
    consumer EventConsumer
    jobs_builder :per_message             # default
    max_messages_per_job 1
  end

  topic :bulk do
    consumer BulkConsumer
    jobs_builder :per_batch
    max_messages_per_job 100
  end

  topic :keyed do
    consumer KeyedConsumer
    jobs_builder :per_key
    max_messages_per_job 50
  end
end
```

### Separation of Concerns

- `jobs_builder` = grouping strategy
- `max_messages_per_job` = size cap where applicable
- Framework derives `max.poll.records` automatically from these

### Consumer API Under Different Builders

- PerMessage: `messages.size == 1`
- PerBatch: cross-partition, cross-key
- PerPartition: single partition (`messages.first.partition` is consistent)
- PerKey: single key (`messages.first.key` is consistent)
- Custom: whatever the user returned

Users who opt into partition/key-scoped builders regain partition or key locality within a batch (but not across batches).

### CG Doesn't Need JobsBuilders (for Now)

This is a share-group concept. CG's virtual partitions are effectively a per-key builder implemented as a special case. Potential future unification, not today.

## Priority Handling

### Poll Frequency as the Priority Knob

Under the tight-loop model, priority is expressed by how often a share group polls:

```ruby
share_group "critical" do
  concurrency 20
  poll_interval 0             # poll as fast as possible
end

share_group "background" do
  concurrency 2
  poll_interval 500           # 500ms sleep between polls
end
```

Higher-priority share groups ask for records more often; lower-priority ones sleep between polls. The broker distributes records to whoever's asking. Priority emerges naturally from polling behavior.

### Why This Works

- No central scheduler needed
- No cross-group coordination
- No shared priority queue
- Composes with `concurrency` for multi-dimensional tuning
- Runtime-tunable (just change the sleep duration)

### Caveats

- Priority is per-process local resource allocation, not distributed coordination
- Extreme ratios can cause starvation of low-priority groups; document this
- Different share groups subscribed to the same topic do not compete with each other at the broker level; the broker distributes to each group independently

### Convenience Abstraction

`priority :high | :normal | :low | :background` maps to sensible default poll intervals.

## Pauses and Flow Control

### What Goes Away

- **Per-partition pause:** no equivalent; no per-partition anything exists under share groups
- **Seek:** no offsets to seek to
- **Long-running job via partition pause:** replaced by RENEW **(needs RENEW)**

### What Replaces Each Use Case

<table>
  <thead>
    <tr>
      <th>Use case</th>
      <th>Consumer group</th>
      <th>Share group</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Backpressure</td>
      <td>Pause partitions when saturated</td>
      <td>Do not poll when workers are busy (tight loop handles this)</td>
    </tr>
    <tr>
      <td>Retry with backoff</td>
      <td>Pause + seek</td>
      <td>RELEASE, or delay structure <strong>(needs RENEW)</strong></td>
    </tr>
    <tr>
      <td>Long-running job</td>
      <td>Pause partition for heartbeats</td>
      <td>RENEW the lease <strong>(needs RENEW)</strong></td>
    </tr>
    <tr>
      <td>Manual pause</td>
      <td><code>consumer.pause</code></td>
      <td>Stop polling (consumer-wide, no <code>pause</code> API)</td>
    </tr>
    <tr>
      <td>Throttling</td>
      <td>Per-partition throttling</td>
      <td><code>poll_interval</code> on the share group</td>
    </tr>
  </tbody>
</table>

### No Per-Partition Pause, No Per-Record Pause

The closest analog to "pause this" is:

- "Do not ack, let lock expire" - record goes to another consumer
- "Stop polling for a while" - consumer-wide

Document the "not supported" list clearly so users do not try to port partition-pause patterns.

## Feature Matrix by Mode

<table>
  <thead>
    <tr>
      <th>Feature</th>
      <th>Consumer Group</th>
      <th>Share Group</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>consumer</code></td>
      <td>Yes</td>
      <td>Yes</td>
      <td>shared (Topics::Base)</td>
    </tr>
    <tr>
      <td><code>deserializers</code></td>
      <td>Yes</td>
      <td>Yes</td>
      <td>per-mode mirrored copies (shipped)</td>
    </tr>
    <tr>
      <td><code>kafka</code> (librdkafka opts)</td>
      <td>Yes</td>
      <td>Yes</td>
      <td>some keys are mode-specific</td>
    </tr>
    <tr>
      <td><code>manual_offset_management</code></td>
      <td>Yes</td>
      <td>No</td>
      <td>CG concept</td>
    </tr>
    <tr>
      <td><code>acknowledgements</code></td>
      <td>No</td>
      <td>Yes</td>
      <td>SG concept</td>
    </tr>
    <tr>
      <td><code>virtual_partitions</code></td>
      <td>Yes</td>
      <td>Yes (Pro)</td>
      <td>Same API, without the offset machinery in SG</td>
    </tr>
    <tr>
      <td><code>long_running_job</code></td>
      <td>Yes</td>
      <td>Yes <strong>(needs RENEW)</strong></td>
      <td>Different mechanism (pause vs RENEW)</td>
    </tr>
    <tr>
      <td><code>dead_letter_queue</code></td>
      <td>Yes</td>
      <td>Yes (Pro)</td>
      <td>Same name, different semantics</td>
    </tr>
    <tr>
      <td><code>delayed_release</code></td>
      <td>No</td>
      <td>Yes <strong>(needs RENEW)</strong></td>
      <td>SG only</td>
    </tr>
    <tr>
      <td><code>lock_extension</code> / auto-renew</td>
      <td>No</td>
      <td>Yes <strong>(needs RENEW)</strong></td>
      <td>SG only</td>
    </tr>
    <tr>
      <td><code>throttling</code></td>
      <td>Yes (per-partition)</td>
      <td>Yes (consumer-wide)</td>
      <td>Different scope</td>
    </tr>
    <tr>
      <td><code>filtering</code></td>
      <td>Yes</td>
      <td>Yes</td>
      <td>Per-mode implementations (CG one shipped under <code>ConsumerGroups::</code>)</td>
    </tr>
    <tr>
      <td><code>pause</code> (API)</td>
      <td>Yes</td>
      <td>No</td>
      <td>No per-partition pause in SG. Routing-level <code>#pause</code> backoff config exists on both topic classes in the same format (shipped); the runtime pause API stays CG-only</td>
    </tr>
    <tr>
      <td><code>max_messages</code></td>
      <td>Yes</td>
      <td>Yes</td>
      <td>Shared concept</td>
    </tr>
    <tr>
      <td><code>max_wait_time</code></td>
      <td>Yes</td>
      <td>Yes</td>
      <td>Shared</td>
    </tr>
    <tr>
      <td><code>jobs_builder</code></td>
      <td>No</td>
      <td>Yes</td>
      <td>SG only</td>
    </tr>
    <tr>
      <td><code>poll_interval</code></td>
      <td>No</td>
      <td>Yes</td>
      <td>SG only (priority knob)</td>
    </tr>
    <tr>
      <td>Offset-related (seek, offset metadata)</td>
      <td>Yes</td>
      <td>No</td>
      <td>No offsets in SG</td>
    </tr>
  </tbody>
</table>

## Naming Conventions

### Rules

1. **Namespaces are always plural** (with rare pragmatic exceptions for readability)
2. **Classes/modules inside are named for what they are** (singular)
3. **Mode-first namespaces with kind-only class names** (shipped): the mode lives in the namespace and the class says what it is - `Routing::ConsumerGroups::Group`, `Routing::ShareGroups::Topic`, `Consumers::ConsumerGroup`, `Consumers::ShareGroup` - rather than kind-first with full mode names (`Groups::ConsumerGroup`). The consumer hierarchy follows the same rule; the only flat, user-facing names are `Karafka::BaseConsumer` (legacy CG alias) and `Karafka::ShareConsumer` (SG base) - there is no flat `ShareGroupConsumer`.
4. **Kafka's own terminology preferred** over domain-framed names (no `JobConsumer`, `QueueConsumer`)
5. **Symmetric names across the stack** where possible
6. **Back-compat aliases at flat top level** for user-facing references (shipped: `Routing::ConsumerGroup` / `Routing::Topic` alias the mode-namespaced classes, retired in 3.0)
7. **`#group_type` / `#share_group?` / `#consumer_group?`** as canonical mode-check API (shipped)
8. **No shared features - duplicate per mode** (shipped): every routing feature lives under exactly one mode namespace (`Features::ConsumerGroups::X` / `Features::ShareGroups::X`) and declares kind-only `Group`/`Topic`/`Contracts` hooks; its mode is inferred from its namespace. Features both modes need (e.g. `deserializers`, `pausing`) are mirrored as per-mode copies rather than shared, keeping the mode distinction absolute.
9. **Legacy flat custom-feature layout stays supported** (shipped): a feature defined outside a mode namespace with flat `Topic`/`ConsumerGroup` modules and flat `Contracts::Topic`/`Contracts::ConsumerGroup` is consumer-group scoped by definition and keeps activating - this is the public extension point exercised by the `topic_custom_attributes` integration specs. Such features may alternatively nest `ConsumerGroups`/`ShareGroups` sub-modules to target either or both modes.

### Handling Asymmetry

Kafka's own naming is asymmetric: `KafkaConsumer` vs `KafkaShareConsumer`, `consumer group` vs `share group`. Karafka follows this for user-facing classes but is symmetric internally where possible.

## Namespace Layout

```text
Karafka::
  BaseConsumer                                   # SHIPPED: legacy flat alias of Consumers::ConsumerGroup (retire in 3.0)
  ShareConsumer                                  # SHIPPED: flat user-facing SG base, alias of Consumers::ShareGroup

  Consumers::                                    # plural namespace (SHIPPED, karafka#3358)
    Base                                         # mode-agnostic machinery
    ConsumerGroup                                # canonical CG consumer (BaseConsumer aliases this)
    ShareGroup                                   # canonical SG consumer (ShareConsumer aliases this)

  Messages::
    Message                                      # unchanged
    Messages                                     # unchanged, already mode-agnostic
    BatchMetadata::                              # namespace (plural rule relaxed for readability)
      LagMetrics                                 # shared module for consumption_lag / processing_lag
      ConsumerGroup                              # Struct with partition, first_offset, last_offset
      ShareGroup                                 # Struct without partition/offset aggregates

  Routing::                                      # SHIPPED as described (karafka#3345)
    Groups::
      Base                                       # shared group base (mode-agnostic machinery)
    Topics::
      Base                                       # shared topic base; `Topics` is also the
                                                 # topics collection class
    ConsumerGroups::                             # mode namespace
      Group                                      # < Groups::Base
      Topic                                      # < Topics::Base (CG features prepend here;
                                                 # carries #pause)
      Contracts::                                # co-located mode contracts
        Group
        Topic
    ShareGroups::                                # mode namespace
      Group                                      # < Groups::Base
      Topic                                      # < Topics::Base (SG features prepend here;
                                                 # carries mirrored #pause)
      Contracts::
        Group
        Topic
    ConsumerGroup                                # = ConsumerGroups::Group (legacy alias, 3.0)
    Topic                                        # = ConsumerGroups::Topic (legacy alias, 3.0)
    SubscriptionGroup                            # peer to the mode namespaces, mode-agnostic
    Contracts::
      Routing                                    # cross-group rules (group-name uniqueness,
                                                 # strict declarative topics)
    Features::                                   # plural
      Base                                       # feature framework (mode from namespace)
      Expander                                   # builder contracts expander
      ConsumerGroups::                           # CG features (each mode-owned; no shared ones)
        Deserializers                            # SHIPPED (mirrored per mode)
        Pausing                                  # SHIPPED (per-topic backoff config)
        Declaratives                             # SHIPPED
        DeadLetterQueue                          # SHIPPED
        ManualOffsetManagement                   # SHIPPED
        VirtualPartitions                        # (Pro, under Pro::Routing::Features::...)
        LongRunningJob
        Throttling
      ShareGroups::                              # SG features
        Deserializers                            # SHIPPED (mirror of the CG copy)
        Pausing                                  # SHIPPED (mirror of the CG copy)
        Acknowledgment                           # future
        DelayedRelease                           # future (needs RENEW)
        LockExtension                            # future (needs RENEW)
        DeadLetterQueue                          # future (Pro, under Pro::Routing::Features::...)
        Throttling                               # future
        JobsBuilder                              # future
        PollInterval                             # future

  Processing::
    ConsumerGroups::                             # CG processing internals
      Strategies::
      Coordinators::
      Pauses::
      OffsetManagement::
    ShareGroups::                                # SG processing internals
      Strategies::
      Coordinators::
      Leases::
      Acks::
      Backoff::                                  # delay structure (needs RENEW)
      JobsBuilders::
        Base
        PerMessage
        PerBatch
        PerPartition
        PerKey
        Custom
    JobsQueue                                    # shared class; instances per mode if used

  Connection::
    Listeners::                                  # plural
      Base
      ConsumerGroup
      ShareGroup
```

### Key Nesting Decisions

As shipped in the routing layer (some differ from the original draft of this document):

- **Mode-first namespaces** won over kind-first: concrete classes live under `Routing::ConsumerGroups::` / `Routing::ShareGroups::` with kind-only names (`Group`, `Topic`, `Contracts::*`), so everything belonging to a mode is co-located. `Groups::`/`Topics::` hold only the shared `Base` classes (and `Topics` doubles as the topics collection class, matching `Contracts::Base`/`Features::Base` precedent).
- **Contracts are co-located per mode** (`ConsumerGroups::Contracts::Group`), with only the cross-group rules (group-name uniqueness across modes, strict declarative topics) in `Routing::Contracts::Routing`.
- **`SubscriptionGroup` is a peer** to the mode namespaces, not inside them - it is a Karafka runtime construct, not a Kafka concept.
- **`Features::` has no shared features** - every feature is owned by exactly one mode and the framework infers a feature's mode from its namespace. Features both modes need are mirrored per mode (deliberate duplication for an absolutely clean mode distinction). Custom features defined outside a mode namespace remain supported (legacy flat layout = consumer-group scoped; nested `ConsumerGroups`/`ShareGroups` sub-modules target modes explicitly).
- **`ShareGroups::Topic` does not inherit `ConsumerGroups::Topic`** - both inherit `Topics::Base`, so CG feature DSL cannot leak onto share topics.
- `BatchMetadata` relaxes the plural rule because "BatchMetadatas" reads worse than the inconsistency costs

## Component Inventory

### Existing Components Moving Under `ConsumerGroups::` Namespace

- Strategies (the 5-flag matrix)
- DLQ (CG flavor)
- Retries / backoff execution
- Pause manager
- Offset management / offset store / OffsetMetadata
- Per-partition coordinators
- Seek-related logic
- Manual offset management feature
- Virtual partitions feature
- Long-running jobs (CG implementation)
- Throttling (CG per-partition flavor)

### Existing Components That Stay Shared (Mechanism, Not Policy)

- JobsQueue class (if retained for SG at all; may not be needed)
- Worker pool class (for CG; SG uses per-consumer pools if any)
- Scheduler class (for CG)
- `Messages` collection class (already mode-agnostic - no changes needed)
- `Message` value object (already has per-message partition/offset, universal)
- Instrumentation bus / monitor / event bus
- Routing DSL framework
- Configuration framework (shared mechanism, per-mode schemas)
- CLI / server bootstrap / process management
- Error class hierarchy root
- Testing framework base
- Admin API framework (extended with SG operations)
- `SubscriptionGroup` (single mode-agnostic class)

### Components Needing Structural Split

- **`BatchMetadata`** - `BatchMetadata::ConsumerGroup` (with partition/offsets) and `BatchMetadata::ShareGroup` (without), sharing `LagMetrics` module
- **Topic class** - SHIPPED as `Topics::Base` + `ConsumerGroups::Topic` / `ShareGroups::Topic` (mode-first; the group class split shipped identically as `Groups::Base` + `{ConsumerGroups,ShareGroups}::Group`)
- **Consumer base class** - SHIPPED as `Consumers::Base` + `Consumers::ConsumerGroup` / `Consumers::ShareGroup` (mode-first, karafka#3358); `BaseConsumer` preserved as the legacy alias of `Consumers::ConsumerGroup`, and `ShareConsumer` added as the flat user-facing SG base. Contracts validate that a topic's consumer matches its group mode.
- **Listener** - mode-specific subclasses under `Connection::Listeners::`

### Components Needing Refactor (Not Full Split)

- **Assignment tracker** - split into:
    - Shared `SubscriptionTracker` (topic-level subscription info)
    - CG-only partition-assignment tracker (stays under ConsumerGroups)
    - New `LeaseTracker` for SG (record-level state)

### New Components for Share Groups

- **`LeaseTracker`** - record-indexed state of currently-held leases, populated by poll/ack/renew
- **`RenewScheduler`** - watches LeaseTracker for records approaching lock expiry **(needs RENEW)**
- **`DelayedReleaseStructure`** - priority queue for delayed RELEASEs with RENEW keepalive **(needs RENEW)**
- **`PoisonRecordObserver`** - handles broker-archived records, produces to DLQ if configured
- **In-memory fake share-consumer** - for Phase 1 development and ongoing testing
- **Share-group strategies matrix** - SG version of CG's 5-flag matrix, simpler
- **Share-group DLQ implementation** (Pro) - client-side REJECT + produce (broker-native later)
- **JobsBuilders hierarchy** - PerMessage, PerBatch, PerPartition, PerKey, Custom

### Components Explicitly NOT Needed

Thanks to the tight-loop model:

- Complex capacity-gated polling logic with explicit counters
- Application-layer record buffer with deadline tracking
- Proactive RELEASE logic for about-to-expire buffered records
- Subscription-level backpressure manager (worker pool size is the backpressure)
- Separate AckDispatcher (librdkafka batches internally)
- Single-writer ack funnel (not needed when the consumer thread is the only thread that acks; with a worker pool or the delay manager it is an open question)

## User-Facing API

### Routing DSL

The `share_group` block itself is SHIPPED (declaration only; running raises
`Karafka::Errors::ShareGroupsNotImplementedError` until the runtime lands). Also shipped:
group names must be unique across modes (single Kafka group-id namespace), regexp-style topic
definitions (a `Regexp` or a librdkafka `"^"` pattern string) are rejected by the share topic
contract with a dedicated error since share consumers do not support pattern subscriptions
(Pro routing patterns remain consumer-group only), and the introspection surface -
`#group_type`, `#consumer_group?`/`#share_group?`, `Karafka::App.share_groups`, chainable
`Karafka::App.routes.consumer_groups` / `Karafka::App.routes.share_groups`,
`--include_share_groups`/`--exclude_share_groups` server/swarm CLI filters (validated against
the routing, wildcards supported), and share-group sections in `karafka info`.

The SG-specific per-topic options below (`concurrency`, `poll_interval`,
`max_messages_per_job`, `jobs_builder`, the Pro-only SG `dead_letter_queue`) are future work:

```ruby
Karafka::App.routes.draw do
  # Existing CG topics unchanged
  consumer_group "orders" do
    topic :orders do
      consumer OrdersConsumer
    end
  end

  # New SG topics
  share_group "webhook_processors" do
    concurrency 10                    # number of share consumer instances
    poll_interval 0                   # 0 = eager polling (high priority)

    topic :webhooks do
      consumer WebhookConsumer
      max_messages_per_job 1
      jobs_builder :per_message       # default
    end
  end

  share_group "bulk_indexer" do
    concurrency 5

    topic :events do
      consumer IndexerConsumer
      max_messages_per_job 100
      jobs_builder :per_batch
      dead_letter_queue topic: :events_dlq, max_retries: 3
    end
  end

  share_group "background" do
    concurrency 2
    poll_interval 1000                # low priority, 1s between polls

    topic :reports do
      consumer ReportConsumer
    end
  end
end
```

### Consumer Classes

Application consumers inherit through an application-level base per mode (the same convention as today's `ApplicationConsumer`), not directly from the framework class:

```ruby
# Application-level bases (generated / recommended), one per mode
class ApplicationConsumer < Karafka::BaseConsumer
end

class ApplicationShareConsumer < Karafka::ShareConsumer
end

# Consumer group consumer (unchanged from today)
class OrdersConsumer < ApplicationConsumer
  def consume
    messages.each do |m|
      process(m)
      mark_as_consumed(m)
    end
  end
end

# Share group consumer (new)
class WebhookConsumer < ApplicationShareConsumer
  def consume
    messages.each do |m|
      begin
        deliver(m)
        mark_accepted(m)
      rescue TransientError => e
        mark_released(m, delay: e.retry_after) # needs RENEW
      rescue PoisonPayload
        mark_rejected(m)
      end
    end
  end
end
```

### Ack API Methods (SG Consumers)

Defined on `Consumers::ShareGroup` (and therefore `Karafka::ShareConsumer`). As of karafka#3358 these are stubs that raise `NotImplementedError` - the surface exists so the shape is settled, but the behavior lands with the runtime (Phase 1+).

- `mark_accepted(message)` - ACCEPT
- `mark_released(message)` - RELEASE (broker-decided redelivery timing)
- `mark_released(message, delay: N)` - RELEASE after N milliseconds (framework handles RENEW) **(needs RENEW)**
- `mark_rejected(message)` - REJECT (poison, archives immediately)
- `extend_lock!(message)` - RENEW (for long-running processing); the lock-extension behavior is expected to live in Pro **(needs RENEW)**

### Implicit Ack Mode

Available as a convenience: on successful `#consume` return, all records ACCEPT; on raised exception, all REJECT. Users opt out via `explicit_acknowledgment true` for fine-grained control. Explicit is documented as the default for production use.

## Application-Level Organization

### Mixed-Mode Apps

Users with both CG and SG topics end up with two application-level bases:

```ruby
class ApplicationConsumer < Karafka::BaseConsumer
  # shared CG helpers
end

class ApplicationShareConsumer < Karafka::ShareConsumer
  # shared SG helpers
end
```

### Extracting Truly Shared Behavior

```ruby
module ApplicationConsumerShared
  def log_consumption(m)
    # ...
  end
end

class ApplicationConsumer < Karafka::BaseConsumer
  include ApplicationConsumerShared
end

class ApplicationShareConsumer < Karafka::ShareConsumer
  include ApplicationConsumerShared
end
```

### Generator Support

- `karafka install` generates `ApplicationConsumer` (unchanged)
- `karafka install:share_groups` (or similar) generates `ApplicationShareConsumer` alongside
- Existing users who never use SG never see `ApplicationShareConsumer`

## Backwards Compatibility Strategy

### What Must Not Break

- `class MyConsumer < Karafka::BaseConsumer` continues to work identically
- `topic :foo do ... end` without explicit mode continues to be a CG topic (shipped, unchanged)
- Existing feature DSL (`dead_letter_queue`, `manual_offset_management`, `virtual_partitions`, etc.) continues to work as-is for CG topics (shipped, unchanged)
- `is_a?(Karafka::Routing::Topic)` checks continue to resolve correctly (shipped: `Routing::Topic` and `Routing::ConsumerGroup` are aliases of the mode-namespaced classes, scheduled for retirement in 3.0)
- Custom features written in the legacy flat layout (`module Topic`, `Contracts::Topic`/`Contracts::ConsumerGroup`) continue to activate and validate (shipped, integration-covered)

### Approach

- **Additive changes only in minor releases.** Breaking changes batched for a major version if needed.
- **Alias preservation.** `Karafka::BaseConsumer` stays as the CG-capable class, now a legacy alias of `Consumers::ConsumerGroup` (shipped, karafka#3358). No flat `ConsumerGroupConsumer`/`ShareGroupConsumer` aliases were added; the canonical classes are namespace-first (`Consumers::*`), with `Karafka::ShareConsumer` exposed flat as the user-facing SG base.
- **Namespace moves with aliases.** When CG code moves under `ConsumerGroups::`, old constant paths alias to new ones for at least one release cycle.
- **Deprecation warnings before removal.** Any removed method gets a deprecation shim for a release or two.

### What Users Might Need to Adapt

- Code using `is_a?` against specific internal classes that get renamed (rare)
- Code reaching into framework internals that get reorganized (uncommon; internals were never documented as stable API)
- Ecosystem gems (karafka-web, karafka-testing, third-party extensions) that track internal changes

## Implementation Plan

30 discrete steps, each shippable as a non-breaking minor release.

### Phase 0: Structural Preparation (No librdkafka Dependency)

1. **Namespace refactor of CG code** under `ConsumerGroups::` with aliases at old paths. Purely mechanical. **DONE** (routing, processing and features namespaces reorganized across 2.6.x).
2. **Hidden-assumptions audit** in code that did not move - find places secretly depending on offsets, partitions, or exclusive assignment. **PARTIALLY DONE** - the routing-layer audit shipped with karafka#3345 (Pro swarm validation, CLI contracts, parallel segments, admin lag queries and `karafka info` now correctly scope by group type); runtime code audit remains.
3. **Subscription tracker extraction** - split responsibilities between shared `SubscriptionTracker` and CG-only partition-assignment.
4. **Per-mode JobsQueue wiring** - introduce the runtime coordinator pattern even though only CG exists for now.
5. **Topic and Consumer class hierarchies** - three-layer each, feature registry per mode, expose `group_type` introspection. **DONE.** Topic/Group half via karafka#3345 (`Topics::Base` + `{ConsumerGroups,ShareGroups}::Topic`, `Groups::Base` + `{ConsumerGroups,ShareGroups}::Group`, per-mode feature activation with mode inferred from the feature namespace, `group_type` introspection). Consumer half via karafka#3358 (`Consumers::Base` + `Consumers::ConsumerGroup` / `Consumers::ShareGroup`; `BaseConsumer` legacy alias; `ShareConsumer` flat SG base; ack-API stubs raising `NotImplementedError`; contracts validating that each topic's consumer matches its group mode).
6. **`share_group` routing block** - added as peer to `consumer_group`, raises at startup with roadmap reference. **DONE** (karafka#3345: raises `Karafka::Errors::ShareGroupsNotImplementedError` from the listeners assembly and pre-fork in the swarm supervisor; co-located per-mode contracts; cross-mode group-name uniqueness; `--include/exclude_share_groups` CLI filters; `App.share_groups` and `App.routes.{consumer_groups,share_groups}` views; `karafka info` support).

### Phase 1: Fake-Broker Foundation

1. **Public API spec for SG consumers** - RFC doc, no code yet. Drives component requirements.
2. **In-memory fake share-consumer** - pure-Ruby stub of poll/acquire/ack/release/renew/lock-expiry behavior.
3. **LeaseTracker implementation** - record-indexed state, populated by poll/ack/renew.
4. **Minimal listener loop** - capacity-gated (via worker pool), happy path, explicit ack only, one topic per consumer.
5. **Consumer base class extensions** - `#extend_lock!` **(needs RENEW)**, plus `#mark_accepted`, `#mark_released`, and `#mark_rejected`.
6. **Shutdown path** - graceful drain, flush acks, close.
7. **Instrumentation** - SG events alongside CG, separate names where semantics differ.

### Phase 2: Feature Development (Against Fake Broker)

1. **First preview release** - labeled experimental, opt-in, loud "API will change" labeling.
2. **Per-record error handling with RELEASE** - foundation for retry features.
3. **Delayed-release structure** - `mark_released(m, delay: X)` with priority queue + RENEW scheduling **(needs RENEW)**.
4. **Long-running jobs equivalent** - `#extend_lock!` exposed, auto-renew heuristics where appropriate **(needs RENEW)**.
5. **Share-group DLQ** (Pro) - client-side REJECT + produce implementation.
6. **Share-group strategies matrix** - analog of CG 5-flag matrix.
7. **Admin API extensions** - describe SG, list SGs, reset SPSO, alter SG config.

### Phase 3: librdkafka Integration

1. **Swap fake broker for librdkafka** - interface-first design means this is an adapter swap; the RENEW features **(needs RENEW)** are the exception.
2. **Real-cluster testing** - rebalance, failover, lock expiry under load, network partitions, tiered storage.
3. **Config layer completion** - all `share.*` / `group.share.*` configs mapped with job-queue defaults.
4. **Performance profiling and tuning** - ack dispatch, lease tracker lookups, delay queue ordering.

### Phase 4: Ecosystem

1. **Karafka Web UI integration** - parallel SG dashboards (members, leases, delivery count distributions, archived records, SPSO progress).
2. **karafka-testing integration** - matchers (`to accept(m)`, `to release(m)`), packaged fake broker.
3. **Migration tooling and documentation** - guides, reference implementations, capacity-planning updates.

### Phase 5: Maturation

1. **Preview to GA promotion** - after several releases of production stability.
2. **Pro features reconsidered** - scheduled messages, iterators: which get SG analogs, which stay CG-only.
3. **Consolidation / deprecation decisions** - lessons learned captured separately.

## Release Pacing

### Per-Step Pacing

- Each step ships as a non-breaking minor release
- Phase 0 spread across roughly one step per month, not rushed
- Phase 1 and 2 may be faster because they are self-contained work against the fake broker
- Phase 3 builds on `karafka-rdkafka`'s share consumer support, which ships as a preview

### Preview Labeling

- Share-groups subsystem flagged as preview / experimental for extended period
- Preview label stays across multiple releases while real-world usage accumulates
- Clear "API may change, not for production" messaging
- Matches Kafka's own roll-out pattern: early access, preview, GA

### Versioning

- Aliases maintained indefinitely for back-compat
- Major version bump only if genuinely required (likely for removing deprecated internal APIs years down the line)
- Follow Kafka's versioning cadence where reasonable

### Coordination Points

- karafka-web: parallel dashboard work starts after core SG subsystem stabilizes
- karafka-testing: matchers added once SG API surface is stable
- Third-party extensions: release-notes flags at each structural change

## Open Questions

Questions deferred for resolution during implementation:

1. **OSS vs Pro placement** for share-group support. Affects where code lives and eventual pricing model.
2. **Exact librdkafka API shape** - affects Phase 3 adapter design. The share consumer is a preview, so its API may change before general availability.
3. **DLQ naming** - same method name with different semantics, or different method names for clarity. Leaning toward same name with documented semantic differences.
4. **Generator defaults** for new projects - ask mode at install, or generate both and let users delete unused.
5. **Broker-native DLQ timing** - affects whether to ship client-side DLQ initially or wait for Kafka to provide it.
6. **Configuration precedence** when share-group and consumer-group knobs overlap in the `kafka` config block.
7. **`current_leases` API exposure** - expose LeaseTracker contents on the consumer for user observability, or keep internal-only.
8. **Prefetch defaults** - how aggressive to be. Leaning toward conservative for job-queue workloads.
9. **`workers_per_consumer` default** - 1 (pure tight loop) is probably right, but worth validating during performance testing.
10. **Auto-renew for LRJ** - opt-in or on-by-default. Probably on-by-default with opt-out for advanced users who want full control **(needs RENEW)**.
11. **Poll interval units** - milliseconds vs. duration object vs. symbol (`:eager`, `:normal`, `:low`) vs. all three. DSL ergonomics question.
12. **Worker-pool and delay-manager acks** - how to keep a worker pool's and the delay manager thread's calls off the handle while any other call is in progress (one handle per thread, or serialize access). Mechanism not chosen.

## Design Ethos

- Ship simplicity, not cleverness
- Match Kafka's terminology and ecosystem conventions
- Per-mode feature clarity over artificial unification
- Explicit over implicit, especially at API boundaries
- Tight-loop processing over complex buffering
- Scale horizontally (more consumers) over vertically (bigger batches)
