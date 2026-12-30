Iterator API allows developers to subscribe to Kafka topics and perform data lookups from various Ruby processes, including Rake tasks, custom scripts, and the Rails console. This API provides a flexible way to access Kafka data without the need for complex setup, configuration, `karafka server` processes deployment or creating consumers.

The Iterator API is designed to be simple and easy to use. It allows developers to subscribe to specific Kafka topics and partitions and perform data lookups using a simple and intuitive Ruby interface.

Developers can customize their data processing logic and perform data lookups according to their specific needs, such as retrieving data from a particular offset, processing data from the beginning of the topic, or processing only the most recent messages.

One of the major benefits of the Iterator API is its flexibility. You can use it from any Ruby process, including Rake tasks, custom scripts, and the Rails console. This means you can easily integrate Kafka data processing into their existing workflows and automation tasks. It also makes it easy to perform ad-hoc data processing and analysis without complex infrastructure.

!!! info "Iterator API Skips Compacted Messages, Aborted Transactions, and Control Markers"

    When using the Iterator API to access Kafka data, this API skips offsets of compacted messages. With the default `isolation.level` (`read_committed`), it also does not return messages of aborted transactions or transaction control markers. Messages of committed transactions are returned. With `read_uncommitted`, the Iterator also returns messages of aborted transactions. Skipped messages still take up offsets, so they are included in the total counts for the partition.

    This behavior implies that if you request a certain number of the most recent messages, say the last 10, and all these 10 offsets hold compacted messages, aborted transaction messages, or transaction control markers, then the Iterator returns no data. You might find situations where you expect data based on the total count but get none due to this offset-skipping behavior.

## Usage

The iterator API requires you to create an instance of the `Karafka::Pro::Iterator` with the following arguments:

- `topics` - A topic name or a hash with topics subscriptions settings
- `settings` (keyword argument) - settings to pass to the consumer. Allow for altering the EOF behavior and other low-level settings.
- `yield_nil` (keyword argument) - indicates if `nil` values should also be yielded. Useful for long-living scenarios. Defaults to `false`.

```ruby
# A simple example to stream all partitions from beginning till the end
iterator = Karafka::Pro::Iterator.new('my_topic')

iterator.each do |message|
  puts message.payload
end
```

Read the sections below for more details.

### Subscription Modes

Iterator accepts topic lists in various formats to support multiple use cases. Depending on your specific needs, you can pass in topics as a single string, a list of strings, or a hash with options. This allows developers to easily subscribe to one or multiple Kafka topics and partitions and perform data lookups according to their requirements.

#### Subscribing to All Topic Partitions

The easiest way to subscribe to a topic or few is by providing their names. In a scenario like this, Karafka will subscribe to all the topics' partitions and consume messages from the earliest available message.

You can either provide a topic name or array with all the topics you want to subscribe to:

```ruby
iterator = Karafka::Pro::Iterator.new(['my_topic1', 'my_topic2'])

iterator.each do |message|
  puts message.payload
end
```

#### Subscribing to Fetch the Last N Messages

One everyday use case for Karafka Pro Iterator API is to fetch the last N messages from each topic partition and process them instead of starting from the beginning. This can be useful when you need to perform data analysis or processing on the most recent data without dealing with the entire dataset. By using the Iterator API to fetch the last N messages from each partition, you can save time and resources and focus on processing only the most relevant data.

When subscribing with a negative offset, Karafka computes the offset from which it should start for each partition independently. The start is the requested number of offsets before the high watermark, so the requested number counts offsets, not messages.

```ruby
# Read and iterate over the last 10 000 messages available in each
# partition of the topic users_events
iterator = Karafka::Pro::Iterator.new(
  {
    'users_events' => -10_000
  }
)

iterator.each do |message|
  puts message.payload
end
```

!!! tip "Differentiating Negative Offsets in Karafka"

    In Karafka, you may encounter a negative offset of `-1001` in the context of statistics reporting, and this does **not** represent the same concept as the Iterator negative offsets lookup. In the context of Karafka emitted statistics, the `-1001` means that the offset information is not yet available.

!!! info "Handling Compacted Topics with Negative Lookups"

    Negative lookups operate based on watermark offsets, not actual message counts. So, for compacted topics (where redundant data is removed), this could result in fetching fewer messages than requested, as the specified offset might include removed data.

#### Subscribing to Fetch Messages From a Certain Point in Time

This functionality is handy when you need to analyze data from a specific period or start processing from a certain point in the Kafka topic, but you do not know the offset.

To do this, you must provide a timestamp instead of a numerical offset when setting up your subscription. This timestamp should represent the exact time you wish to start processing messages. The Karafka Iterator API will then fetch all messages that were produced after this timestamp.

```ruby
# Read and iterate over the last 60 seconds of messages available in each
# partition of the topic users_events
iterator = Karafka::Pro::Iterator.new(
  {
    'users_events' => Time.now - 60
  }
)

iterator.each do |message|
  puts message.payload
end
```

This feature enables a more intuitive way of accessing and processing historical Kafka data. Instead of calculating or estimating offsets, you can directly use real-world time to navigate through your data. Just like with offsets, remember that you can only fetch messages still stored in Kafka according to its data retention policy.

#### Subscribing to Particular Partitions

One reason it may be worth subscribing only to particular partitions of a topic using the iterator API is to reduce resource consumption. Consuming all topic partitions can be resource-intensive, especially when dealing with large amounts of data. By subscribing only to specific partitions, you can significantly reduce the amount of data that needs to be processed and reduce the overall resource consumption.

Another reason subscribing only to particular partitions can be helpful is to save time. When consuming all partitions of a topic, the iterator needs to search through all the partitions to find the data that matches the consumer's criteria. If you know to which partition the data you are looking for goes, you can skip the unnecessary search in other partitions, which can save a lot of time.

To do so, you need to provide the list of the partitions with the initial offset or time. You can set the initial offset to `0` if you want to start from the beginning. If the `0` offset is unavailable, `auto.offset.reset` applies. It is `beginning` by default, so Karafka seeks to the beginning of the partition. If you override `settings`, keep `auto.offset.reset` set to `beginning`. You may also use negative per-partition offsets similar to how you use them for whole-topic subscriptions.

```ruby
# Go through four partitions: 0, 5, 7 and 9
# Get 100 most recent messages for partition 0
# Get 10 000 most recent messages for partition 5
# Get messages from last 60 seconds from partition 7
# Get messages from partition 9 starting from the committed offset
iterator = Karafka::Pro::Iterator.new(
  {
    'users_events' => {
      0 => -100,
      5 => -10_000,
      7 => Time.now - 60,
      # `true` starts from the offset committed for the iterator's consumer group.
      # Without a committed offset, 'auto.offset.reset' applies ('beginning' by default).
      # If you override settings, keep this value set.
      9 => true
    }
  }
)

iterator.each do |message|
  puts message.payload
end
```

### Stopping the Iterator

When working with the Karafka Pro Iterator, there may be scenarios where you need to halt the iteration process entirely. Using the `#stop` method is recommended in such cases. This method provides a clean and graceful termination of the iterator, ensuring that all resources are properly managed and released. This approach is recommended over simply breaking out of the iteration loop, as it allows for a more controlled and efficient shutdown process.

Using `#stop` is straightforward. Once invoked, the method sets an internal flag that indicates the iterator should cease processing as soon as possible. This check is performed internally within the iterator's loop, ensuring that the iteration stops cleanly after the current message processing completes.

Here is an example of how to use `#stop` effectively:

```ruby
iterator.each do |message, iterator|
  process_message(message)

  # A condition that determines when to stop iterating
  # No need to break is the iterator will not yield more messages
  iterator.stop if should_stop_iteration?
end
```

### Marking As Consumed

In scenarios where precise tracking of message consumption is crucial, the Karafka Pro Iterator provides functionality similar to that of a traditional Karafka consumer. This allows for marking messages as consumed, which is essential for managing the offsets of processed messages. This feature is handy to ensure that messages are not reprocessed unintentionally on subsequent iterations, maintaining the integrity and accuracy of data processing.

The Iterator can mark messages as consumed using two methods:

- `#mark_as_consumed`
- `#mark_as_consumed!` (blocking)

Example usage:

```ruby
iterator.each do |message, iterator|
  process_message(message)

  # Mark message as consumed non-blockingly
  iterator.mark_as_consumed(message)
end
```

### Long-Living Iterators

By default iterator instance will finish its work when it reaches end of data on all the partitions. This however may not be desired if you want to process data as it comes.

You can alter this behavior by setting the `enable.partition.eof` to `false` and setting the `yield_nil` to `true`. Yielding nil is required because you need a way to exit the iterator even if no messages are being produced to the topic you are iterating on.

```ruby
iterator = Karafka::Pro::Iterator.new(
  # Start from the last message available
  { 'system_events' => -1 },
  settings: { 'enable.partition.eof': false },
  yield_nil: true
)

# Stop iterator when 100 messages are accumulated
limit = 100
buffer = []

iterator.each do |message|
  break if buffer.count >= limit

  # Message may be a nil when `yield_nil` is set to true
  buffer << message if message
end
```

!!! tip "Recommended Approach for Long-Living Iterators"

    If you find yourself working with long-living iterators that operate for a long time, we do recommend using the `karafka server` default consumption API as it provides all the needed features and components for long-running consumption.

### EOF and Termination Semantics

By default, the iterator terminates when every subscribed partition has reached its end at least once - this is the "at-least-once-EOF" rule. Understanding what happens around that boundary is important for snapshot-style iteration.

After a partition EOFs, the iterator keeps fetching it. The partition is not paused (only an explicit `#stop_partition` call pauses a partition). This means that if new messages arrive on a partition that has already EOFed - while the iterator is still alive because other partitions have not finished yet - those messages are delivered and yielded normally.

Once a partition enters the "reached its end" set, it stays there permanently. New arrivals on an already-EOFed partition do not remove it from that set. The termination condition is therefore: *all partitions have reached their end at least once*, not *all partitions are simultaneously at their end right now*.

A consequence of the at-least-once-EOF rule is that when the **last** partition EOFs, iteration ends immediately - even if another partition has fresh arrivals that are still in flight. Those in-flight messages will not be yielded.

Why this rule? The alternative - removing a partition from the "done" set whenever a new message arrives for it - would mean the iterator never terminates on any topic with steady production. The at-least-once-EOF rule keeps termination deterministic and upholds the **snapshot contract**: the iterator is guaranteed to process everything that existed in every partition at the time its end was first reached.

!!! tip "Tail-Following vs. Snapshot Semantics"

    If you need to process messages continuously as they arrive (tail-following), use `enable.partition.eof: false` together with `yield_nil: true` as shown in the [Long-Living Iterators](#long-living-iterators) section. The at-least-once-EOF termination rule applies only to the default snapshot-style iteration.

### Routing Awareness

If you are iterating over topics defined in your `karafka.rb`, including those marked as inactive, the iterator will know what deserializer to use and will operate accordingly. If you are iterating over an unknown topic, defaults will be used.

```ruby
# karafka.rb

class KarafkaApp < Karafka::App
  setup do |config|
    # ...
  end

  routes.draw do
    topic 'events' do
      active false
      deserializers(
        payload: XmlDeserializer
      )
    end
  end
end

# Your iterator script

iterator = Karafka::Pro::Iterator.new('events')

iterator.each do |message|
  # Karafka will know, to use the XmlDeserializer
  puts message.payload
end
```

### Partition Consumption Early Stop

There may be situations when using the iterator where you may want to stop consuming data from specific partitions while continuing to consume data from other partitions. This can be useful in scenarios where you were looking for pieces of information in each of the partitions, and in some, you have already found it. In such scenarios, further processing of those partitions will not provide any benefits and will only consume resources.

To early stop one partition without stopping the iterator process, you can use the `#stop_partition` or `#stop_current_partition` methods.

```ruby
iterator = Karafka::Pro::Iterator.new(
  {
    'users_events' => -10_000
  }
)

data_per_partition = Hash.new { |h, k| h[k] = [] }
limit_per_partition = 20

iterator.each do |message, iterator|
  data_per_partition[message.partition] << message.payload

  # Continue data collection for each partition until enough data
  next if data_per_partition[message.partition].size < limit_per_partition

  # Stop current partition from being fetched
  iterator.stop_current_partition
end
```

### Partitions Without a Leader

A partition can have no leader, for example when its only replica is on a broker that is down. The iterator resolves your start offsets against Kafka before it yields the first message. A partition without a leader can fail there or keep the iterator waiting. What you see depends on which of the partitions you ask for have a leader and on the start offset you use. The start offset kinds are: an integer (`0`, positive, or negative), a `Time`, `:earliest`, `:latest`, and a committed offset. The cases below assume every partition you ask for uses the same kind:

- **At least one of the partitions you ask for has a leader**: this case covers start offset `0`, `:earliest` or a `Time`. The iterator yields all the messages of the partitions with a leader and then blocks. It continues and finishes when the broker returns. With a `Time`, a partition that had no leader is read from its beginning once its leader returns. This follows the `auto.offset.reset` setting, `beginning` by default. You then also get messages older than the time you asked for.

- **A negative start offset, and at least one of the partitions you ask for has a leader**: the iterator raises `Rdkafka::RdkafkaError` before the first message. That happens when a partition without a leader carries a negative offset. The iterator resolves a negative offset against the watermarks of the partition that carries it. You get `leader_not_available` when partitions with and without a leader both carry a negative offset, and `noent` when only partitions without a leader carry one. A negative offset only on partitions with a leader does not fail: the iterator blocks as in the case above. When no partition you ask for has a leader, the offset lookup fails first with `unknown_partition`, as in the next case.

- **None of the partitions you ask for has a leader**: the start offset lookup fails and the iterator raises `Rdkafka::RdkafkaError` with `unknown_partition` before the first message. `:earliest` and `:latest` need no offset lookup. A committed offset (`true`) does not depend on the leader. With any of these, the iterator blocks with no messages.

- **Topic name without partitions**: the iterator reads the partition list in `Karafka::Pro::Iterator.new`. It raises `Rdkafka::RdkafkaError` with `leader_not_available` there when a partition of that topic has no leader.

- **Only partitions with a leader**: the iterator finishes normally, also when other partitions of the same topic have no leader.

A subscription that mixes these kinds can fail even when some partition has a leader. For example, one partition can use an integer offset and another a `Time`. Do not rely on one error code for a mix.

The iterator ends on its own when every subscribed partition has reached its end or was stopped. A partition reaches its end only with the default `enable.partition.eof` (`true`). With it set to `false`, no partition reports an end, so stopping every subscribed partition or calling `#stop` is what ends the iteration, as in [Long-Living Iterators](#long-living-iterators).

To keep the iterator away from partitions without a leader, select the partitions you subscribe to. `Karafka::Admin.describe_topics` reports `:leader` as `nil` for a partition without a leader, see [Describing Topics](Infrastructure-Admin-API#describing-topics):

```ruby
topic = 'users_events'

described = Karafka::Admin.describe_topics([topic]).first
with_leader = described[:partitions].select { |partition| partition[:leader] }

# Subscribe only to the partitions with a leader
iterator = Karafka::Pro::Iterator.new(
  { topic => with_leader.to_h { |partition| [partition[:partition], 0] } }
)

iterator.each do |message|
  puts message.payload
end
```

When you cannot wait for the broker and at least one of the partitions you ask for has a leader, subscribe to explicit partitions with `yield_nil: true`. Your block then runs for every message and also while no messages arrive. So you can stop the partitions you give up on at a deadline you choose. Call `#stop_partition` inside the `#each` block and pass the topic name as you subscribed to it. The iteration ends once every subscribed partition has reached its end or was stopped; the messages of a stopped partition are not returned:

```ruby
topic = 'users_events'

described = Karafka::Admin.describe_topics([topic]).first
partitions = described[:partitions].to_h { |partition| [partition[:partition], 0] }

iterator = Karafka::Pro::Iterator.new(
  { topic => partitions },
  yield_nil: true
)

# Give up on the partitions that still have no leader after 30 seconds
stop_at = Time.now + 30
gave_up = false

iterator.each do |message, iterator|
  process_message(message) if message

  next if gave_up || Time.now < stop_at

  current = Karafka::Admin.describe_topics([topic]).first

  current[:partitions]
         .reject { |partition| partition[:leader] }
         .each { |partition| iterator.stop_partition(topic, partition[:partition]) }

  gave_up = true
end
```

### Iterating with the Cleaner API

The [Cleaner API](Pro-Cleaner-API) is designed to enhance batch processing efficiency by promptly freeing up memory once a message's payload is no longer needed. This functionality is especially beneficial when working with large payloads (10KB and above) and can help manage memory usage more effectively.

The Cleaner API can be integrated with the Iterator API to ensure optimal memory management during long-running iterations. When processing large datasets or streaming data over extended periods, keep memory usage under control to avoid performance degradation or crashes due to memory overload.

Here is how you can use the Cleaner API with the Iterator API to process messages and clean up memory efficiently:

```ruby
# Initialize the iterator for a specific topic
iterator = Karafka::Pro::Iterator.new(['my_topic'])

iterator.each do |message|
  # Process the message
  process_message(message)

  # Clean the message payload from memory after processing
  # Message may be a nil when `yield_nil` is set to true
  message.clean!
end
```

In this example, the `#clean!` method is called on each message after processing, immediately removing the payload from memory. This helps maintain a low memory footprint throughout the iteration process.

### Integration with Ruby Processes

The Karafka Pro Iterator API is designed to be simple and easy to use, and there is nothing special needed to get started with it. There are also no special recommendations when using it from any specific Ruby process type.

However, the Iterator API is designed for lightweight Kafka operations and should not be used to perform extensive Kafka operations during HTTP requests or similar. This is because performing extensive Kafka operations during requests can impact the application's performance and result in slower response times.

Additionally, the Iterator API does not commit offsets unless you mark messages as consumed. It uses the admin consumer group (`karafka_admin` by default, set with `config.admin.group_id`), and you can set `group.id` in the iterator `settings` to use another one. A partition set to `true` starts from the offset committed for that group. If the group has no committed offset for the partition, `auto.offset.reset` applies. For any other value, you provide the initial offset yourself.

### Scalability and Performance

The Karafka Pro iterator API is designed to be a straightforward way to access Kafka data using Ruby. However, it is a single-threaded API, meaning it does not provide any form of parallelizing data. This means that any data processing or analysis will be performed sequentially, which may impact performance when dealing with large amounts of data or performing extensive IO operations. While this can be limiting in some cases, the Iterator API's simplicity and ease of use make it an attractive option for developers looking for a quick and easy way to access Kafka data without the need for complex configuration or deployment of additional processes. If parallelization is required, alternative approaches, such as using the Karafka consumers feature, may need to be explored.

The iterator should handle up to 100 000 messages per second.

## Example Use Cases

- **Custom Kafka data processing**: The iterator API allows developers to create custom scripts that process Kafka data in a specific way. For example, you can extract specific fields from Kafka data, transform them into a different format, or perform calculations on the data.

- **Custom data analytics**: With the iterator API, developers can perform custom data analytics on Kafka data, such as trend analysis, forecasting, or anomaly detection. This can be useful for detecting patterns in data that might take time to be noticeable.

- **Automated testing**: With the iterator API, developers can automate the testing of Kafka data and verify that data is flowing correctly between different components of an application.

- **Custom reporting**: By subscribing to specific Kafka topics and partitions, developers can create custom reports that provide insights into Kafka data. This can be useful for identifying trends or outliers in data.

- **Debugging**: The iterator API can be used to quickly diagnose and fix issues with Kafka data by providing a simple way to inspect Kafka data in real time.

- **Data Analysis**: You can use the iterator API to quickly check your message sizes and compute needed distributions.

### Iterator Usage for Message Size Distribution Computation

Below is an example of how the Iterator can be used to compute and analyze message sizes.

```ruby
iterator = Karafka::Pro::Iterator.new(
  {
    'karafka_consumers_reports' => -10_000
  },
  settings: { 'enable.partition.eof': true }
)

parts = {}

iterator.each do |message, iterator|
  scope = parts[message.partition] ||= []
  scope << message.raw_payload.bytesize
  iterator.stop_current_partition if scope.size >= 10000
  message.clean!
end

def percentile(values, percent)
  sorted = values.sort
  rank = (percent * (sorted.size - 1)).round
  sorted[rank]
end

parts.each do |part, values|
  avg = values.sum / values.size.to_f
  p95 = percentile(values, 0.95)
  p99 = percentile(values, 0.99)
  mean = values.sum.to_f / values.size

  puts "Partition: #{part}:"
  puts "  avg: #{avg} bytes"
  puts "  p95: #{p95} bytes"
  puts "  p99: #{p99} bytes"
  puts "  mean: #{mean} bytes"
end

# Partition: 0:
#   avg: 808.4875 bytes
#   p95: 903 bytes
#   p99: 907 bytes
#   mean: 808.4875 bytes
```

## Summary

Overall, the Karafka Pro Iterator API provides a flexible way to access and process Kafka data from various Ruby processes. Its simplicity, flexibility, and scalability make it an essential tool for developers who need to work with Kafka data quickly and efficiently.

## See Also

- [Adaptive Iterator](Pro-Consumer-Groups-Adaptive-Iterator) - Monitors processing time to avoid exceeding `max.poll.interval.ms`
- [Direct Assignments](Pro-Direct-Assignments) - Manual partition assignment for advanced consumption patterns
- [Cleaner API](Pro-Cleaner-API) - Memory management for large message payloads
- [Offset Management](Consumer-Groups-Offset-management) - Understanding offset control with iterators
