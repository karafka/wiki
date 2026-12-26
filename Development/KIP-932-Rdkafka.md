# KIP-932 for rdkafka-ruby

!!! warning "Work in Progress"

    This document is a work in progress used for development purposes. It is subject to constant changes as it tracks research and development work related to KIP-932. It should not be used for any assumptions about future APIs, features, or implementation details.

KIP-932 introduces **Share Groups**, a new consumption model for Kafka that enables queue-like semantics. Unlike traditional consumer groups where each partition is assigned to exactly one consumer, share groups allow multiple consumers to cooperatively consume from the same partitions without exclusive assignment.

This document analyzes the changes required in rdkafka-ruby to support KIP-932.

## Critical Dependency: librdkafka

rdkafka-ruby is an FFI wrapper around librdkafka. **All KIP-932 functionality depends on librdkafka implementing share group support first.**

<table>
  <thead>
    <tr>
      <th>Component</th>
      <th>Status</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>librdkafka KIP-932</td>
      <td>Preview</td>
      <td>librdkafka has a preview share consumer implementation with a new <code>rd_kafka_share_*</code> public API. See also <a href="https://github.com/confluentinc/librdkafka/issues/5441">confluentinc/librdkafka#5441</a>.</td>
    </tr>
    <tr>
      <td>rdkafka-ruby bindings</td>
      <td>Shipped</td>
      <td><code>karafka-rdkafka</code> exposes the share consumer as <code>Rdkafka::ShareConsumer</code>, bound to the librdkafka <code>rd_kafka_share_*</code> API</td>
    </tr>
  </tbody>
</table>

karafka-rdkafka exposes the share group APIs through FFI bindings on `Rdkafka::ShareConsumer`. The share consumer requires a broker with share groups enabled.

!!! info "No Known librdkafka Stability Blocker (2026-09)"

    During early `karafka-rdkafka` share-consumer experimentation, interpreter segfaults were observed with both the plain consumer and the share consumer. These were traced to a corrupted/vanished mise-managed Ruby installation in an ephemeral development container - an environment artifact, **not** a librdkafka or karafka-rdkafka defect. No library-level stability blocker for the Preview share consumer is currently known.

## KIP-932 Overview

### What Are Share Groups?

Share groups represent a new consumption model where:

<table>
  <thead>
    <tr>
      <th>Aspect</th>
      <th>Consumer Groups (Current)</th>
      <th>Share Groups (KIP-932)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Partition Access</strong></td>
      <td>Exclusive per consumer</td>
      <td>Shared/cooperative</td>
    </tr>
    <tr>
      <td><strong>Scaling</strong></td>
      <td>Limited by partition count</td>
      <td>Can exceed partition count</td>
    </tr>
    <tr>
      <td><strong>Record Handling</strong></td>
      <td>Offset-based commits</td>
      <td>Per-record acknowledgment</td>
    </tr>
    <tr>
      <td><strong>Delivery Tracking</strong></td>
      <td>Implicit via offsets</td>
      <td>Explicit delivery counts</td>
    </tr>
    <tr>
      <td><strong>Rebalancing</strong></td>
      <td>Client or server-side</td>
      <td>Server-side only (SimpleAssignor by default)</td>
    </tr>
    <tr>
      <td><strong>Group States</strong></td>
      <td>Multiple (PREPARING_REBALANCE, etc.)</td>
      <td>Simple (EMPTY, STABLE, DEAD)</td>
    </tr>
  </tbody>
</table>

### Key Concepts

- **At-least-once delivery**: Records can be redelivered if not acknowledged
- **Per-record acknowledgment**: ACCEPT, RELEASE, or REJECT each record
- **Acquisition locks**: Records are locked for processing (default 30s)
- **Delivery attempt tracking**: Max 5 attempts by default, then archived
- **Record states**: Available → Acquired → Acknowledged/Archived

### New Protocol Components

- `ShareFetch` / `ShareAcknowledge` RPCs
- `ShareGroupHeartbeat` for membership management
- Internal topic: `__share_group_state`
- Offsets: SPSO (Share-Partition Start Offset), SPEO (Share-Partition End Offset)

## Current rdkafka-ruby Architecture

### Consumer Structure

rdkafka-ruby uses Ruby FFI to bind to librdkafka's C API:

```text
Rdkafka::Config
├── consumer() → Rdkafka::Consumer
├── producer() → Rdkafka::Producer
└── admin()    → Rdkafka::Admin

Rdkafka::Consumer
├── subscribe(topics)
├── poll(timeout)
├── each { |message| ... }
├── commit(message, async)
├── store_offset(message)
├── pause/resume(topic_partition_list)
├── seek(topic_partition)
└── close()
```

### Statistics Callback

rdkafka-ruby exposes librdkafka statistics via a callback mechanism:

```ruby
config = Rdkafka::Config.new(
  'bootstrap.servers': 'localhost:9092',
  'statistics.interval.ms': 5000
)
config.consumer_statistics_callback = ->(stats) {
  # stats is a Hash parsed from librdkafka's JSON statistics
  # Contains: cgrp (consumer group), topics, brokers, etc.
}
```

The `cgrp` (consumer group) section currently includes:

- `state` - Consumer group state
- `stateage` - Time in state (milliseconds)
- `join_state` - Join state for rebalancing
- `rebalance_age` - Time since last rebalance
- `rebalance_cnt` - Rebalance count
- `rebalance_reason` - Last rebalance reason

### Error Handling

Errors are exposed via `Rdkafka::RdkafkaError`:

```ruby
begin
  consumer.commit(message)
rescue Rdkafka::RdkafkaError => e
  case e.code
  when :unknown_member_id
    # Handle error
  end
end
```

## Required librdkafka APIs

For rdkafka-ruby to support KIP-932, librdkafka must expose APIs for:

- **Share group subscription** - Subscribe to topics as a share group
- **Acknowledgment** - ACCEPT, RELEASE, or REJECT individual records
- **Batch acknowledgment** - Acknowledge multiple records at once
- **Commit** - Commit pending acknowledgments (for explicit mode)
- **Delivery attempt** - Get the delivery attempt count for a message
- **Statistics** - Share group metrics in the statistics JSON

The exact API signatures will depend on librdkafka's implementation decisions.

## API Design: Extended Consumer Class

This plan extends the existing `Consumer` class rather than creating a separate class. The shipped design uses a separate `Rdkafka::ShareConsumer` class instead: `#acknowledge` and `#acknowledge_batch` live there.

### New Consumer Methods

```ruby
module Rdkafka
  class Consumer
    # Existing methods remain unchanged...

    # NEW: Share group acknowledgment
    # Shipped on Rdkafka::ShareConsumer as #acknowledge(message, type = :accept)
    # @param message [Message] The message to acknowledge
    # @param type [Symbol] :accept, :release, or :reject
    def acknowledge(message, type = :accept)
      # FFI call to librdkafka acknowledge function
    end

    # NEW: Batch acknowledgment
    # Shipped on Rdkafka::ShareConsumer as #acknowledge_batch(messages, type = :accept)
    # @param messages [Array<Message>] Messages to acknowledge
    # @param type [Symbol] :accept, :release, or :reject
    def acknowledge_batch(messages, type = :accept)
      # FFI call to librdkafka batch acknowledge function
    end

    # NEW: Check if this consumer is using a share group
    # Did not ship
    def share_group?
    end
  end
end
```

Batch acknowledgment shipped on `Rdkafka::ShareConsumer` as `#acknowledge_batch(messages, type = :accept)`, not on `Consumer`. It acknowledges messages delivered by `#poll` with one acknowledge type, as one call instead of one `#acknowledge` per message.

Before acknowledging anything, `#acknowledge_batch` checks every entry. An entry that is not a `ShareConsumer::Message` and does not respond to `#topic`, `#partition` and `#offset` raises `ArgumentError` and nothing is acknowledged. `#poll` returns an `RdkafkaError` in place of a message that failed to build, so such error entries raise `ArgumentError` in a batch. Acknowledge each error entry on its own first with `#acknowledge` and an object built from the error's `details`, and leave it out of the batch.

`#acknowledge_batch` acknowledges the messages in the given order. It stops at the first message that cannot be acknowledged and raises its `RdkafkaError`. The messages before it stay acknowledged. The ones after it are not acknowledged. An unknown `type` raises `ArgumentError` before anything is acknowledged, as with `#acknowledge`.

### New Constants

```ruby
module Rdkafka
  # Share group acknowledgment types
  module ShareAckType
    ACCEPT = :accept
    RELEASE = :release
    REJECT = :reject
  end

  # Share group states (for statistics parsing)
  module ShareGroupState
    EMPTY = 'empty'
    STABLE = 'stable'
    DEAD = 'dead'
  end
end
```

### Message Extensions

```ruby
module Rdkafka
  class Message
    # NEW: Delivery attempt count (share groups)
    # Shipped on Rdkafka::ShareConsumer::Message as #delivery_count
    # Returns 1 for first delivery, increments on redelivery
    def delivery_attempt
      # FFI call to get delivery attempt from native message
    end

    # NEW: Check if this is a redelivered message
    # Did not ship
    def redelivered?
      delivery_attempt > 1
    end
  end
end
```

### Method Availability

When using a share group consumer, certain methods do not apply:

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Consumer Group</th>
      <th>Share Group</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>subscribe</code></td>
      <td>Yes</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>poll</code></td>
      <td>Yes</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>each</code></td>
      <td>Yes</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>commit</code></td>
      <td>Yes</td>
      <td>No</td>
    </tr>
    <tr>
      <td><code>commit_sync</code></td>
      <td>No</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>commit_async</code></td>
      <td>No</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>acknowledge</code></td>
      <td>No</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>acknowledge_batch</code></td>
      <td>No</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td><code>store_offset</code></td>
      <td>Yes</td>
      <td>No</td>
    </tr>
    <tr>
      <td><code>seek</code></td>
      <td>Yes</td>
      <td>No</td>
    </tr>
    <tr>
      <td><code>pause/resume</code></td>
      <td>Yes</td>
      <td>No</td>
    </tr>
  </tbody>
</table>

`Rdkafka::ShareConsumer` does not define the methods that do not apply to share groups. `#commit_sync` and `#commit_async` send pending acknowledgments to the broker. `#commit_sync` waits for the responses, `#commit_async` does not.

## Statistics Exposure

### Share Group Statistics Structure

When librdkafka exposes share group statistics, they will likely appear in a separate section (e.g., `sgrp`) from consumer group stats (`cgrp`):

```ruby
config.consumer_statistics_callback = ->(stats) {
  if stats['sgrp']  # Share group stats
    sg = stats['sgrp']
    puts "Share group state: #{sg['state']}"
    puts "Member ID: #{sg['member_id']}"

    sg['topics']&.each do |topic, topic_stats|
      topic_stats['partitions']&.each do |partition_id, p_stats|
        puts "#{topic}[#{partition_id}]:"
        puts "  SPSO: #{p_stats['spso']}"
        puts "  SPEO: #{p_stats['speo']}"
        puts "  In-flight: #{p_stats['in_flight']}"
        puts "  Acquired: #{p_stats['acquired']}"
      end
    end
  end
}
```

### Statistics Schema Differences

<table>
  <thead>
    <tr>
      <th>Metric</th>
      <th>Consumer Group</th>
      <th>Share Group (expected)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Group state</strong></td>
      <td><code>cgrp.state</code> (up, etc.)</td>
      <td><code>sgrp.state</code> (empty/stable/dead)</td>
    </tr>
    <tr>
      <td><strong>Join state</strong></td>
      <td><code>cgrp.join_state</code></td>
      <td>N/A (no client-side joining)</td>
    </tr>
    <tr>
      <td><strong>Rebalance</strong></td>
      <td><code>cgrp.rebalance_*</code></td>
      <td>N/A (server-side assignment)</td>
    </tr>
    <tr>
      <td><strong>Partition lag</strong></td>
      <td><code>topics.*.partitions.*.consumer_lag</code></td>
      <td>N/A (different semantics)</td>
    </tr>
    <tr>
      <td><strong>SPSO/SPEO</strong></td>
      <td>N/A</td>
      <td><code>sgrp.topics.*.partitions.*.spso/speo</code></td>
    </tr>
    <tr>
      <td><strong>In-flight</strong></td>
      <td>N/A</td>
      <td><code>sgrp.topics.*.partitions.*.in_flight</code></td>
    </tr>
    <tr>
      <td><strong>Acquired</strong></td>
      <td>N/A</td>
      <td><code>sgrp.topics.*.partitions.*.acquired</code></td>
    </tr>
  </tbody>
</table>

## Error Handling

### New Error Codes

KIP-932 introduces new error codes that librdkafka defines:

<table>
  <thead>
    <tr>
      <th>Error Code</th>
      <th>Description</th>
      <th>Handling</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>share_session_not_found</code></td>
      <td>Share session expired/invalid</td>
      <td>librdkafka resets the share session when the broker returns this error. It does not retry acknowledgements that fail with this error. <code>#commit_sync</code> returns the failures of its own acknowledgements; failures from <code>#poll</code> and <code>#commit_async</code> reach the application only when a callback is set with <code>#acknowledgement_commit_callback=</code>.</td>
    </tr>
    <tr>
      <td><code>share_session_limit_reached</code></td>
      <td>Share session limit reached</td>
      <td>librdkafka resets the share session</td>
    </tr>
    <tr>
      <td><code>invalid_share_session_epoch</code></td>
      <td>Stale session epoch</td>
      <td>librdkafka resets the share session when the broker returns this error. It does not retry acknowledgements that fail with this error. <code>#commit_sync</code> returns the failures of its own acknowledgements; failures from <code>#poll</code> and <code>#commit_async</code> reach the application only when a callback is set with <code>#acknowledgement_commit_callback=</code>.</td>
    </tr>
    <tr>
      <td><code>fenced_state_epoch</code></td>
      <td>State epoch mismatch</td>
      <td></td>
    </tr>
    <tr>
      <td><code>invalid_record_state</code></td>
      <td>Invalid state transition</td>
      <td>Check acknowledgment logic</td>
    </tr>
  </tbody>
</table>

### Error Class Extensions

```ruby
module Rdkafka
  class RdkafkaError < StandardError
    # Existing error codes...

    # NEW: Helper to check if error is share group related
    def share_group_error?
      # Check against share group error codes
    end
  end
end
```

## Configuration Options

### Share Group Client Settings

Set these client properties in `Rdkafka::Config`:

<table>
  <thead>
    <tr>
      <th>Config Key</th>
      <th>Default</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>group.id</code></td>
      <td>none</td>
      <td>Share group id. Required</td>
    </tr>
    <tr>
      <td><code>share.acknowledgement.mode</code></td>
      <td><code>implicit</code></td>
      <td>Acknowledgment mode: <code>implicit</code> or <code>explicit</code></td>
    </tr>
    <tr>
      <td><code>max.poll.records</code></td>
      <td><code>500</code></td>
      <td>Maximum records per poll (a soft limit; share consumers only)</td>
    </tr>
  </tbody>
</table>

### Broker-Side Share Group Settings

The acquisition lock, heartbeat and session timings are Kafka broker settings for the share
group, set on the broker. They are not client properties. Setting one makes `#share_consumer`
raise `Rdkafka::Config::ConfigError`.

<table>
  <thead>
    <tr>
      <th>Config Key</th>
      <th>Default</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>group.share.record.lock.duration.ms</code></td>
      <td><code>30000</code></td>
      <td>Acquisition lock duration</td>
    </tr>
    <tr>
      <td><code>group.share.heartbeat.interval.ms</code></td>
      <td><code>5000</code></td>
      <td>Heartbeat interval</td>
    </tr>
    <tr>
      <td><code>group.share.session.timeout.ms</code></td>
      <td><code>45000</code></td>
      <td>Session timeout</td>
    </tr>
    <tr>
      <td><code>group.share.min.record.lock.duration.ms</code></td>
      <td><code>15000</code></td>
      <td>Minimum lock duration</td>
    </tr>
    <tr>
      <td><code>group.share.max.record.lock.duration.ms</code></td>
      <td><code>60000</code></td>
      <td>Maximum lock duration</td>
    </tr>
  </tbody>
</table>

### Configuration Example

```ruby
config = Rdkafka::Config.new(
  'bootstrap.servers': 'localhost:9092',
  'group.id': 'my-share-group',
  'share.acknowledgement.mode': 'explicit'
)

consumer = config.share_consumer
```

### Acknowledgment Mode

KIP-932 defines two acknowledgment modes:

- **Implicit**: Records acknowledged via `#poll`, `#commit_sync` or `#commit_async`
- **Explicit**: Per-record acknowledgment via `#acknowledge`

```ruby
# Implicit mode (auto-acknowledge on next poll)
config = Rdkafka::Config.new(
  # ...
  'share.acknowledgement.mode': 'implicit'
)

# Explicit mode (must call acknowledge)
config = Rdkafka::Config.new(
  # ...
  'share.acknowledgement.mode': 'explicit'
)
```

## Usage Example

```ruby
# Create a share group consumer
config = Rdkafka::Config.new(
  'bootstrap.servers': 'localhost:9092',
  'group.id': 'job-processors',
  'share.acknowledgement.mode': 'explicit'
)

consumer = config.share_consumer
consumer.subscribe('jobs')

# A record that fails to build is yielded as an RdkafkaError. In explicit mode it must be
# acknowledged before the next poll. It cannot be processed, so reject it, using an acknowledge
# target built from its details.
ack_target = Struct.new(:topic, :partition, :offset)

consumer.each do |message|
  if message.is_a?(Rdkafka::RdkafkaError)
    details = message.details
    consumer.acknowledge(
      ack_target.new(details[:topic], details[:partition], details[:offset]),
      :reject
    )
    next
  end

  # A record-level error (for example an unauthorized topic): its payload is not a consumed
  # record. It needs no acknowledgment.
  next if message.error?

  puts "Processing job (delivery #{message.delivery_count})"

  begin
    process_job(message.payload)
    consumer.acknowledge(message, :accept)
  rescue TransientError
    # Release for immediate redelivery to any consumer
    consumer.acknowledge(message, :release)
  rescue PermanentError
    # Reject: archive the record, no more deliveries
    consumer.acknowledge(message, :reject)
  end
end
```

## Open Questions

### librdkafka Design Dependencies

- What will the statistics JSON structure look like for share groups?
- Will there be new callbacks for share group events (member joined, etc.)?

### rdkafka-ruby API Decisions

- Should statistics parsing be unified or separate for consumer/share groups?

### Compatibility

- Minimum librdkafka version required for KIP-932?
- Will there be feature detection for share group support?
