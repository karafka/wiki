# Parallel Segments

Parallel Segments are a feature in Karafka that enables you to process data from a single topic partition across multiple processes simultaneously. This approach allows you to achieve horizontal scaling for CPU-intensive workloads and those that cannot be effectively parallelized using [Virtual Partitions](Pro-Consumer-Groups-Virtual-Partitions) alone.

Unlike Virtual Partitions, which operate within a single consumer group and are optimized for IO-bound operations, Parallel Segments create multiple independent consumer groups that each process a subset of messages from the same topic partition. This makes it particularly effective for CPU-intensive processing scenarios where the computational overhead is the primary bottleneck, as well as in cases where data clustering makes Virtual Partitions ineffective.

## How Parallel Segments Work

Parallel Segments operate by splitting a single consumer group into multiple sub-groups, each identified by a unique segment ID. Each sub-group processes only the messages assigned to it based on a partitioning strategy you define. This allows multiple processes to work on different segments of the same partition's data simultaneously.

The key difference from Virtual Partitions is that each consumer group in the Parallel Segments setup maintains its connection to Kafka and downloads all messages from the topic partition. A filtering mechanism then determines which messages each segment should process based on your partitioning logic.

Below is a diagram illustrating an example partitioning flow of a single partition of data. Work will be distributed among three parallel segment consumer groups.

<p align="center">
  <img src="https://karafka.io/assets/misc/charts/parallel_segments/partitioning.svg" />
</p>

## When to Use Parallel Segments

Parallel Segments are most beneficial in the following scenarios:

- **CPU-Intensive Processing**: When your message processing is primarily CPU-bound rather than IO-bound, and you need to distribute computational load across multiple processes
- **Complex Computations**: For workloads involving heavy mathematical calculations, data transformations, or algorithms that require significant CPU resources
- **High-Volume Processing**: When you need to process large volumes of messages and have multiple CPU cores or machines available
- **Grouped Message Processing**: When your batches contain large groups of messages with the same key (e.g., `user_id`, `session_id`) that cannot be effectively distributed via Virtual Partitions.

!!! note "Independent Error Handling Across Segments"

    Since Parallel Segments distribute processing across multiple independent consumer groups, an error affecting one segment will not impact the processing of other segments. While one segment pauses and retries due to an error, the remaining segments will continue processing their assigned messages normally.

    This behavior differs from Virtual Partitions, where an error in any virtual partition affects the entire processing. Whether this independent error handling is desirable depends on your use case - it can provide better fault isolation. Still, it may also lead to processing lag between segments if errors are frequent in specific segments.

    Consider this characteristic when designing your error handling strategy and monitoring approach.

## Basic Configuration

To enable Parallel Segments, you configure them at the consumer group level using the `parallel_segments` method:

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    # Your configuration
  end

  routes.draw do
    consumer_group :analytics do
      parallel_segments(
        count: 4,
        partitioner: ->(message) { message.headers['user_id'] }
      )

      topic :user_events do
        consumer UserEventsConsumer
      end
    end
  end
end
```

!!! tip "Migration from Existing Consumer Groups"

    Parallel Segments are **not** plug-and-play when migrating from an existing consumer group to a parallel segments setup. If you are converting an existing consumer group to use parallel segments, you must use the CLI `distribute` command to ensure that the parallel segments start processing from the correct offsets for each topic and partition.

    Without running the distribution command, the parallel segment consumer groups will start from the beginning of each topic (or from the latest offset, depending on your configuration), potentially causing message reprocessing or missing messages.

    This CLI step is only required for migrations. If you are creating a new consumer group with parallel segments enabled from the start, no additional setup is needed.

## Configuration Options

The `parallel_segments` method accepts the following options:

<table>
    <tr>
        <th>Parameter</th>
        <th>Type</th>
        <th>Default</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><code>count</code></td>
        <td>Integer</td>
        <td>1</td>
        <td>Number of parallel consumer groups to create. Must be at least 1. Setting to 1 disables parallel segments.</td>
    </tr>
    <tr>
        <td><code>partitioner</code></td>
        <td><code>#call</code></td>
        <td>nil (<strong>required</strong> when <code>count</code> is greater than 1)</td>
        <td>A callable that determines which segment a message should be assigned to. Must respond to <code>#call</code> and accept a message as argument. Parallel Segments are active when <code>count</code> is greater than 1. Boot fails with a routing-contract error if they are active without a valid <code>partitioner</code>.</td>
    </tr>
    <tr>
        <td><code>reducer</code></td>
        <td><code>#call</code></td>
        <td>Auto-generated</td>
        <td>A callable that maps the partitioner result to a segment ID (0 to count-1). If not provided, defaults to <code>->(key) { key.to_s.sum % count }</code>.</td>
    </tr>
    <tr>
        <td><code>merge_key</code></td>
        <td>String</td>
        <td><code>-parallel-</code></td>
        <td>The string used to generate unique consumer group names for each segment.</td>
    </tr>
</table>

### Multi-Topic Consumer Groups

Since the `parallel_segments` configuration applies at the consumer group level, when your consumer group contains multiple topics, you must implement a partitioner that can distinguish between topics. Use `message#topic` to route different topics using different partitioning strategies:

```ruby
consumer_group :analytics do
  parallel_segments(
    count: 4,
    partitioner: ->(message) {
      case message.topic
      when 'user_events'
        message.headers['user_id']
      when 'order_events'
        message.headers['order_id']
      else
        message.key
      end
    }
  )

  topic :user_events do
    consumer UserEventsConsumer
  end

  topic :order_events do
    consumer OrderEventsConsumer
  end
end
```

Without topic-aware partitioning, all topics in the consumer group would use the same partitioning logic, which may not be appropriate for different data types. This approach ensures that each topic can use its own optimal partitioning strategy while still benefiting from the parallel processing capabilities of Parallel Segments.

For more complex scenarios, you can also extract the partitioning logic into a dedicated class:

```ruby
class MultiTopicPartitioner
  def call(message)
    case message.topic
    when 'user_events'
      message.headers['user_id']
    when 'order_events'
      message.headers['order_id']
    when 'session_events'
      message.headers['session_id']
    else
      # Fallback strategy for unknown topics
      message.key || message.offset
    end
  end
end

consumer_group :analytics do
  parallel_segments(
    count: 4,
    partitioner: MultiTopicPartitioner.new
  )

  # Multiple topics using the same partitioner
  topic :user_events do
    consumer UserEventsConsumer
  end

  topic :order_events do
    consumer OrderEventsConsumer
  end

  topic :session_events do
    consumer SessionEventsConsumer
  end
end
```

## Partitioning Strategies

The effectiveness of Parallel Segments depends heavily on your partitioning strategy. Since Parallel Segments work by filtering messages at the consumer group level before work delegation, choosing an optimal partitioner is crucial for both performance and proper data distribution.

!!! warning "All-at-Once Deployment Required for Partitioner/Reducer Changes"

    Any modifications to the `partitioner` or `reducer` configuration **must** be deployed using a non-rolling (full restart) deployment strategy. These components are critical to message routing logic, and changing them during a rolling deployment can lead to serious data consistency issues.

    **Potential Issues with Rolling Deployments:**

    - **Double Processing**: Messages may be processed by both old and new segment assignments
    - **Missing Data**: Some messages may not be processed by any segment during the transition
    - **Inconsistent State**: Different consumer instances using different routing logic simultaneously

    **Safe Deployment Process:**

    1. Stop all consumer processes for the affected consumer group
    1. Wait for all in-flight processing to complete
    1. Deploy the updated partitioner/reducer configuration
    1. Start all consumer processes with the new configuration

    This ensures all parallel segments use consistent message routing logic from the moment processing resumes.

### Performance Considerations

Parallel Segments work the best, when messages can be filtered before deserialization, which minimizes CPU overhead during the filtering process. To maximize this benefit, your partitioner should ideally use data that does not require payload deserialization.

#### Using Message Headers (Recommended)

The most efficient approach is to use Kafka message headers, which are available without triggering Karafka's lazy deserialization:

```ruby
consumer_group :user_analytics do
  parallel_segments(
    count: 4,
    # Efficient - uses headers, no deserialization required
    partitioner: ->(message) { message.headers['user_id'] }
  )

  topic :user_events do
    consumer UserEventsConsumer
  end
end
```

#### Using Message Key

The message key is another efficient option as it is readily available:

```ruby
consumer_group :order_processing do
  parallel_segments(
    count: 3,
    # Efficient - message key is immediately available
    partitioner: ->(message) { message.key }
  )

  topic :orders do
    consumer OrderProcessor
  end
end
```

#### Avoiding Payload-Based Partitioning

While possible, using the message payload for partitioning defeats part of the performance benefits of Parallel Segments since it forces deserialization in the main thread:

```ruby
consumer_group :analytics do
  parallel_segments(
    count: 4,
    # Inefficient - forces deserialization before filtering
    partitioner: ->(message) { message.payload['user_id'] }
  )

  topic :user_events do
    consumer UserEventsConsumer
  end
end
```

### Testing and Validating Distribution

Test your partitioning strategy because the combination of your partitioner and the reducer may not distribute data evenly.

#### Understanding the Default Reducer

Parallel Segments use a two-step process:

1. **Partitioner**: Extracts a partition key from each message
2. **Reducer**: Maps the partition key to a segment ID (0 to count-1)

The default reducer is: `->(partition_key) { partition_key.to_s.sum % count }`

This can lead to sub-optimal behaviors where different partition keys map to the same segment.

#### Example of Reducer Collision

```ruby
# With segment count = 5, the default reducer may cause collisions:
consumer_group :analytics do
  parallel_segments(
    count: 5,
    partitioner: ->(message) { message.headers['user_id'] }
  )

  topic :user_events do
    consumer UserEventsConsumer
  end
end

# User IDs and their segment assignments with default reducer:
# user_id "0" -> "0".sum = 48 -> 48 % 5 = 3 (segment 3)
# user_id "5" -> "5".sum = 53 -> 53 % 5 = 3 (segment 3) ← collision!
# user_id "14" -> "14".sum = 101 -> 101 % 5 = 1 (segment 1)
# user_id "23" -> "23".sum = 101 -> 101 % 5 = 1 (segment 1) ← collision!
```

This means that despite configuring 5 segments, the data will only use 2 segments, leaving the remaining 3 segments idle as long as no other user IDs are present.

#### Custom Reducer for Better Distribution

If the default reducer does not provide good distribution, implement a custom one:

```ruby
consumer_group :analytics do
  parallel_segments(
    count: 5,
    partitioner: ->(message) { message.headers['user_id'] },
    # Custom reducer using hash for better distribution
    reducer: ->(partition_key) { Digest::MD5.hexdigest(partition_key.to_s).to_i(16) % 5 }
  )

  topic :user_events do
    consumer UserEventsConsumer
  end
end
```

### Best Practices

1. **Prefer Headers Over Payload**: Always use message headers or keys when possible to avoid forced deserialization
2. **Test Distribution**: Validate that your partitioner and reducer combination provides even distribution
3. **Consider Data Relationships**: Ensure related messages are routed to the same segment
4. **Monitor Segment Load**: Use logging to verify segments are receiving balanced workloads
5. **Start Simple**: Begin with straightforward partitioning strategies and optimize based on observed performance

## Partitioning Error Handling

Parallel Segments include error handling for partitioning and reduction operations:

If your partitioner or reducer throws an exception, Karafka will:

1. Emit an error event via `error.occurred` with type `parallel_segments.partitioner.error` for partitioner failures, or `parallel_segments.reducer.error` for reducer failures - these are distinct event types, so filter for both if you want to catch either
2. Assign the problematic message to a fallback segment (typically segment 0)
3. Continue processing other messages

If you do not want this automatic error recovery behavior, you need to catch and handle exceptions within your partitioner or reducer code. By handling errors yourself, you can control whether to fail fast, use alternative logic, or implement custom fallback strategies instead of relying on Karafka's default error handling.

## Consumer Group Naming

When you define a consumer group with Parallel Segments, Karafka automatically creates multiple consumer groups with unique names. For example:

```ruby
consumer_group :analytics do
  parallel_segments(
    count: 3,
    partitioner: ->(message) { message.headers['user_id'] }
  )
  # ... topics
end
```

This creates three consumer groups:

- `analytics-parallel-0`
- `analytics-parallel-1`
- `analytics-parallel-2`

Each group processes only the messages assigned to its segment ID.

## Accessing Segment Information

You can access segment information within your consumer:

```ruby
class MyConsumer < ApplicationConsumer
  def consume
    segment_id = topic.group.segment_id
    original_group = topic.group.segment_origin

    Karafka.logger.info(
      "Processing #{messages.count} messages in segment #{segment_id} " \
      "of group #{original_group}"
    )

    messages.each do |message|
      process_message(message)
    end
  end
end
```

## Parallel Segments vs Virtual Partitions

While both features aim to increase parallelization, they operate at different layers and solve different problems:

### Operational Differences

- **Virtual Partitions**: Distribute messages from a single batch across multiple threads within the same consumer group. They excel at IO-bound workloads where each message or sub-batches can be processed independently

- **Parallel Segments**: Filter and distribute messages across multiple consumer groups before batch processing. They excel at CPU-bound workloads and scenarios where batches contain large groups of related messages

### When Parallel Segments Excel

Parallel Segments are particularly effective when dealing with batches that contain large groups of messages with the same key (e.g., `user_id`, `session_id`, `order_id`). Virtual Partitions may struggle to distribute such batches effectively since they cannot split groups of related messages that need to be processed together.

For example, if a batch contains 1000 messages where 800 belong to user_id `123` and 200 belong to user_id `456`, Virtual Partitions cannot effectively parallelize this work since the messages with the same `user_id` should be processed together. Even with `max_messages` set to 100, Virtual Partitions would still struggle because they cannot split the grouped messages across virtual partitions - each virtual partition would end up processing messages from the same user anyway, effectively removing any option for Virtual Partitions to parallelize the work. Parallel Segments solve this by filtering at the consumer group level - one segment processes all messages for user `123` while another processes messages for user `456`.

### Combining Both Features

Since Parallel Segments and Virtual Partitions operate at different layers, they can work together effectively:

- **First Layer (Parallel Segments)**: Filter and distribute messages across consumer groups based on logical grouping

- **Second Layer (Virtual Partitions)**: Further parallelize the filtered messages within each consumer group across multiple threads

This combination allows you to handle both grouped message scenarios and achieve fine-grained parallelization within each group.

## CLI

Karafka provides CLI commands to help you manage Parallel Segments consumer groups, particularly when migrating from regular consumer groups or when you need to collapse segments back to a single group.

### Available Commands

The Parallel Segments CLI provides three main commands:

<table>
 <thead>
   <tr>
     <th>Command</th>
     <th>Description</th>
     <th>Use Case</th>
   </tr>
 </thead>
 <tbody>
   <tr>
     <td><code>karafka parallel_segments distribute</code></td>
     <td>Distribute offsets from original consumer group to parallel segments</td>
     <td>Initial setup to enable parallel processing<br>• Moving from single consumer group to multiple segments<br>• Starting parallel processing for the first time</td>
   </tr>
   <tr>
     <td><code>karafka parallel_segments collapse</code></td>
     <td>Collapse parallel segments back to original consumer group</td>
     <td>Shutting down parallel processing<br>• Consolidating back to single consumer group<br>• Maintenance or troubleshooting scenarios</td>
   </tr>
   <tr>
     <td><code>karafka parallel_segments reset</code></td>
     <td>Reset (collapse then distribute) parallel segments</td>
     <td>Restarting parallel processing from scratch<br>• Fixing offset inconsistencies<br>• Reconfiguring segment distribution: after you raise <code>count</code>, <code>reset</code> can move all segments to the original group's offset, see <a href="#reset-command">Reset Command</a></td>
   </tr>
 </tbody>
</table>

### Command Options

All commands support the following options:

<table>
    <thead>
        <tr>
            <th>Option</th>
            <th>Description</th>
            <th>Example</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>--groups</code> or <code>--consumer_groups</code></td>
            <td>Names of consumer groups to operate on. Separate multiple names with commas without spaces. If not provided, operates on all parallel segments groups.</td>
            <td><code>--groups analytics,order_processing</code></td>
        </tr>
        <tr>
            <td><code>--force</code></td>
            <td>Force the operation even when conflicts are detected.</td>
            <td><code>--force</code></td>
        </tr>
    </tbody>
</table>

### Distribute Command

The `distribute` command helps you migrate from a regular consumer group to parallel segments by distributing the original consumer group's offsets across the parallel segment consumer groups.

```shell
# Distribute offsets for all parallel segments consumer groups
karafka parallel_segments distribute

# Distribute offsets for specific consumer groups only
karafka parallel_segments distribute --groups analytics,order_processing

# Force distribution even if parallel segments already have offsets
karafka parallel_segments distribute --force
```

#### How Distribution Works

1. **Offset Collection**: Collects committed offsets from the original consumer group
2. **Validation**: Checks that parallel segment groups do not already have offsets (unless `--force` is used)
3. **Distribution**: Applies the original consumer group's offsets to all parallel segment groups
4. **Preservation**: Keeps the original consumer group intact as a backup

#### Example Migration Workflow

```ruby
# Original configuration
consumer_group :analytics do
  topic :user_events do
    consumer UserEventsConsumer
  end
end

# New configuration with parallel segments
consumer_group :analytics do
  parallel_segments(
    count: 4,
    partitioner: ->(message) { message.headers['user_id'] }
  )

  topic :user_events do
    consumer UserEventsConsumer
  end
end
```

After updating your configuration, run the distribution command:

```shell
karafka parallel_segments distribute --groups analytics
```

This will:

- Create consumer groups: `analytics-parallel-0`, `analytics-parallel-1`, `analytics-parallel-2`, `analytics-parallel-3`
- Set their offsets to match the original `analytics` consumer group
- Allow continuation of processing from where the original group left off

### Collapse Command

The `collapse` command consolidates parallel segments back to the original consumer group by taking the lowest committed offset from all segments.

```shell
# Collapse all parallel segments consumer groups
karafka parallel_segments collapse

# Collapse specific consumer groups only
karafka parallel_segments collapse --groups analytics

# Force collapse even when offsets are inconsistent
karafka parallel_segments collapse --force
```

#### How Collapse Works

1. **Offset Collection**: Gathers committed offsets from all parallel segment groups
2. **Validation**: Ensures offsets are consistent across segments (unless `--force` is used)
3. **Lowest Offset Selection**: Selects the lowest committed offset for each topic partition
4. **Application**: Sets the original consumer group's offset to the lowest offset found

#### Important Considerations

- **Potential Reprocessing**: Using the lowest offset may cause some messages to be reprocessed
- **Offset Consistency**: Without `--force`, the command will fail if parallel segments have inconsistent offsets
- **Group Preservation**: Parallel segment groups are not automatically removed after collapse

### Reset Command

The `reset` command performs a complete reset by first collapsing parallel segments and then redistributing offsets. It passes the same options to both commands, so `--force` applies to both:

```shell
# Reset parallel segments (collapse then distribute)
karafka parallel_segments reset --groups analytics --force
```

This is equivalent to running:

```shell
karafka parallel_segments collapse --groups analytics --force
karafka parallel_segments distribute --groups analytics --force
```

A reset usually needs `--force`. Segments of a group that processed messages have committed offsets, and `distribute` fails on segments that already have offsets unless `--force` is used. With `--force`, `collapse` accepts inconsistent segment offsets and `distribute` overwrites the segment offsets. See [Force Override](#force-override).

Without `--force`, `reset` can stop before it finishes:

- `collapse` fails on inconsistent segment offsets. No offsets have changed. See [Consistency Checks](#consistency-checks).
- `collapse` writes the collapsed offsets to the original consumer group, then `distribute` fails because the segments already have offsets. The original consumer group keeps the collapsed offsets, while the segments keep their own. See [Offset Validation](#offset-validation).

A group with active members stops the commands too, with and without `--force`: `collapse` fails when the original consumer group has active members, and `distribute` fails when a segment group has active members. A `distribute` failure comes after `collapse` changed the original consumer group's offsets. See [Active Consumer Groups](#active-consumer-groups).

If `reset` stops halfway, stop all consumers of the group and run the full `reset --force` again. It recomputes the offsets from the current segment offsets. On partitions where every segment has a committed offset, a rerun completes the reset in each of these cases. The original consumer group's previous offsets are not restored. The CLI keeps no copy of them.

A `-1` in the `Inconclusive offsets` output means a segment has no committed offset on that partition. The check that prints it runs only without `--force`. On such a partition, `reset --force` does not change the original consumer group's offset. If the original group has a committed offset, `reset --force` copies it to every segment. If it has none either, no offsets change. Neither case reports an error.

### Validation and Safety

The CLI commands include several safety mechanisms:

#### Active Consumer Groups

Stop the consumers before you run `distribute`, `collapse`, or `reset`. Kafka accepts offset changes only for consumer groups without members. When a parallel segment consumer group (`distribute`) or the original consumer group (`collapse`) has active members, the command raises `Karafka::Errors::ConsumerGroupNotEmptyError`. `--force` does not skip this check.

#### Offset Validation

```shell
# This will fail if parallel segments already have offsets
karafka parallel_segments distribute --groups analytics

# Error output:
# Parallel segment analytics-parallel-0 already has offset 1000 set for user_events#0
```

#### Consistency Checks

```shell
# This will fail if parallel segments have inconsistent offsets
karafka parallel_segments collapse --groups analytics

# Error output:
# Inconclusive offsets for user_events#0: 1000, 1050, 1100
# Parallel segments for analytics have inconclusive offsets
```

#### Force Override

Use `--force` to bypass safety checks:

```shell
# Force distribution even with existing offsets
karafka parallel_segments distribute --groups analytics --force

# Force collapse with inconsistent offsets (uses lowest)
karafka parallel_segments collapse --groups analytics --force
```

### Best Practices for CLI Usage

#### Migration Strategy

1. **Test First**: Always test the migration process in a non-production environment
2. **Backup Offsets**: Document current offsets before running any commands
3. **Monitor Progress**: Watch consumer lag and processing rates after migration
4. **Gradual Rollout**: Consider migrating one consumer group at a time

#### Monitoring After Migration

```ruby
class MyConsumer < ApplicationConsumer
  def consume
    # Log segment information for monitoring
    Karafka.logger.info(
      "Segment #{topic.group.segment_id} processing #{messages.count} messages"
    )

    messages.each do |message|
      process_message(message)
    end
  end
end
```

#### Cleanup Strategy

After successful migration and operation, you may want to clean up:

```shell
# Remove original consumer group (optional)
# Note: This requires using Kafka's admin tools or Karafka's Admin API
# The CLI does not automatically remove consumer groups
```

## Bandwidth Considerations

The primary trade-off with Parallel Segments is network bandwidth usage. Since each consumer group downloads all messages from the topic partition, network traffic is multiplied by the number of segments. Consider this when:

- Using cloud-based Kafka services where you pay for network transfer
- Processing high-volume topics with large messages
- Operating in bandwidth-constrained environments

## Combining with Other Features

### Parallel Segments with Virtual Partitions

While not commonly needed, you can combine Parallel Segments with Virtual Partitions for extremely high-throughput scenarios:

```ruby
consumer_group :high_throughput do
  parallel_segments(
    count: 2,
    partitioner: ->(message) { message.headers['category'] }
  )

  topic :high_volume_data do
    consumer HighVolumeConsumer

    virtual_partitions(
      partitioner: ->(message) { message.headers['user_id'] },
      max_partitions: 4
    )
  end
end
```

### Parallel Segments with Dead Letter Queue

Parallel Segments work with Dead Letter Queue:

```ruby
consumer_group :resilient_processing do
  parallel_segments(
    count: 3,
    partitioner: ->(message) { message.headers['type'] }
  )

  topic :risky_data do
    consumer RiskyDataConsumer

    dead_letter_queue(
      topic: 'failed_messages',
      max_retries: 3
    )
  end
end
```

## Conclusion

Parallel Segments provide a way to scale CPU-intensive message processing in Karafka. By distributing work across multiple consumer groups, you can achieve horizontal scaling for computationally heavy workloads while maintaining message ordering guarantees within each segment.

While the trade-off in network bandwidth usage is important to consider, the performance gains for certain workloads often justify this cost. Combined with Karafka's other features like Virtual Partitions, Dead Letter Queue, and monitoring, Parallel Segments offer a solution for high-throughput, CPU-intensive message processing scenarios.

Remember to use the CLI commands for smooth migrations and ongoing management of your parallel segments deployment. The safety mechanisms built into these commands help prevent common pitfalls and ensure reliable operation of your parallel processing infrastructure.

## See Also

- [Virtual Partitions](Pro-Consumer-Groups-Virtual-Partitions) - Alternative parallelization strategy optimized for IO-bound workloads
- [Concurrency and Multithreading](Consumer-Groups-Concurrency-and-Multithreading) - Understanding Karafka's threading model and parallelization
- [Dead Letter Queue](Consumer-Groups-Dead-Letter-Queue) - Error handling with Parallel Segments
- [Enhanced Dead Letter Queue](Pro-Consumer-Groups-Enhanced-Dead-Letter-Queue) - Advanced error handling for parallel processing
