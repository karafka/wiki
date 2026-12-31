Karafka's Expiring Messages feature allows messages to be excluded from processing automatically in case they are too old. This feature is helpful in scenarios where messages become irrelevant or outdated after a specific time frame.

To use the Expiring Messages feature, you can specify the message expiration time in your routing. Once the specified time has elapsed, the message is automatically ignored and does not reach the consumer. Karafka provides the ability to configure the default message expiration time for all messages in a topic.

## How Does It Work

Karafka's Expiring Messages filtering process takes place before the virtual partitioning (if applicable) and dispatching of messages to consumers. This helps optimize resource utilization, particularly CPU usage, as consumers receive sets of messages that are already filtered. Karafka also runs this filter before the [Rate Limiting](Pro-Consumer-Groups-Rate-Limiting) throttler, whatever order you declare `expire_in` and `throttle` in, so expired messages do not use the rate limit.

By filtering messages before they are partitioned and dispatched, Karafka reduces the number of messages that need to be processed by each consumer. This approach ensures that only relevant and recent messages are dispatched to consumers, making it easier for them to process the data and reducing the overall processing load on the system. This optimization helps in improving the performance of the overall system and enables more efficient data processing.

<p align="center">
  <img src="https://karafka.io/assets/misc/charts/expiring_messages_flow.svg" />
</p>
<p align="center">
  <small>*Illustration presenting how Expiring Messages filter out too old messages.
  </small>
</p>

## Enabling Expiring Messages

To enable the Expiring Messages feature in Karafka, you need to add the `expire_in` option to your Karafka routing configuration. Here is an example of how to do that:

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    # ...
  end

  routes.draw do
    topic :orders do
      consumer OrdersConsumer
      # Skip processing of messages that would be older than 1 hour
      expire_in(60 * 60_000)
    end
  end
end
```

## Behavior on Errors

When Karafka retries a failed message, it pauses the partition and then fetches the message again. With a Dead Letter Queue, its settings decide whether Karafka retries the message (see [Enhanced Dead Letter Queue](Pro-Consumer-Groups-Enhanced-Dead-Letter-Queue)). The Expiring Messages filter also applies to messages Karafka fetches again: Karafka skips a failed message that is older than the expiry period by then.

This behavior can be adjusted by changing the expiry period for messages in the configuration settings. Also ensure that the message expiry period is set to a value appropriate for the use case. For example, suppose the processing time for messages is expected to be longer than the expiry period. In that case, it may be necessary to increase the expiry period to ensure that failed messages are not skipped.

## Instrumentation

Each time `expire_in` removes at least one message from a batch, Karafka instruments the `filtering.expired` event once for that batch. See [Instrumentation Events](Infrastructure-Instrumentation-Events) for the list of all events. The payload contains:

<table>
  <thead>
    <tr>
      <th>Key</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>caller</code></td>
      <td>Expiring filter instance that removed the messages</td>
    </tr>
    <tr>
      <td><code>topic</code></td>
      <td>Topic name</td>
    </tr>
    <tr>
      <td><code>partition</code></td>
      <td>Partition number</td>
    </tr>
    <tr>
      <td><code>subscription_group</code></td>
      <td>Subscription group of the topic (<code>Karafka::Routing::SubscriptionGroup</code> object, not its id)</td>
    </tr>
    <tr>
      <td><code>count</code></td>
      <td>Number of messages removed from the batch</td>
    </tr>
    <tr>
      <td><code>first_offset</code></td>
      <td>Offset of the first removed message</td>
    </tr>
    <tr>
      <td><code>last_offset</code></td>
      <td>Offset of the last removed message</td>
    </tr>
    <tr>
      <td><code>ttl</code></td>
      <td>The <code>expire_in</code> value in milliseconds</td>
    </tr>
  </tbody>
</table>

When message timestamps are out of order, the range from `first_offset` to `last_offset` can include messages that were not removed.

The `LoggerListener` logs this event at the info level:

```text
[<subscription group id>] Expired <count> messages (offsets <first offset>-<last offset>, ttl: <ttl> ms) on <topic>-<partition>
```

When Karafka fetches the same messages again (after a retry, a rebalance or a seek), it instruments the event for them again. The sum of `count` values can then be higher than the number of unique expired messages.

## Limitations

When a Karafka consumer process is heavily saturated, and there are more jobs in the internal queue than threads available, processing lag is risky. This means there may be a delay between when a message is polled and when it is processed. In some cases, the delay can be long enough that messages that were polled but not yet processed can go beyond the expiration time.

After Karafka polls messages, it filters them and then schedules them for processing. Filtering, scheduling and processing take time, mainly when Karafka processes many messages at once. If the internal queue holds more jobs than there are available threads, some messages need to wait for processing, which causes processing lag. To reduce this lag, increase the number of threads available for processing.

In case of such scenarios, we recommend running second-stage filtering to ensure that at the moment of processing particular messages, they are not expired.

## Expiring Messages vs. using `log.retention.ms`

The Karafka Expiring Messages feature and Kafka `log.retention.ms` setting serve different purposes in managing data retention. While both provide mechanisms to "exclude" messages, their scope and implications differ significantly.

Karafka's Expiring Messages feature allows you to set a maximum age for a message to be processable. If a message exceeds the time limit, it is excluded from being processed by the consumer. However, it remains in Kafka, where it can be consumed by other consumers or applications that might still find it relevant. This feature enables the processing of new data without getting stuck on old messages that might no longer be relevant to the specific consumer.

On the other hand, Kafka's `log.retention.ms` setting allows for the complete removal of old data from Kafka. This setting specifies the maximum time a message can remain in a Kafka topic before being removed. Once the retention time has passed, Kafka deletes the messages from the topic, freeing up space for new data. This setting is useful in scenarios where the data has a limited lifetime and is no longer needed after a certain period.

However, it is important to understand the limitations and behavior of `log.retention.ms`:

1. Cleanup Interval: Kafka's log retention cleanup does not run continuously. The cleanup thread checks for and deletes eligible messages once every `log.retention.check.interval.ms`. By default, `log.retention.check.interval.ms` is `300000` (5 minutes). Even if you set a short retention period, deletion happens only at these checks.

2. Deletion Conditions: The actual deletion process is subject to several conditions:

   - Kafka does not delete segments that are currently active (being written to)
   - There must be at least one segment remaining after deletion
   - The segment file must be fully rolled before it can be considered for deletion

For scenarios requiring precise message expiration control, especially with short periods, Karafka's Expiring Messages feature is more suitable as it provides immediate control over message processing. Properly tuned `log.retention.ms` settings can be used to manage topic storage for long-term data retention management.

In summary, while both features deal with message lifecycle management, they operate at different levels:

- Karafka's Expiring Messages feature controls message processing at the consumer level
- Kafka's `log.retention.ms` manages physical storage cleanup at the broker level

## Example Use Cases

- Email dispatch: In email dispatch applications, the expiring consumption of Kafka messages can be used to prevent sending emails based on old events. For example, skipping messages that would dispatch emails that would no longer be relevant or useful, such as promotions or marketing campaigns that have already ended.

- Push notifications: In e-commerce applications, the expiring consumption of Kafka messages can be used to prevent sending push notifications based on old events. For example, skipping events that would trigger outdated push notifications to the user, such as a reminder to complete a no longer-relevant purchase.

- Log analysis: In log analysis applications, the expiring consumption of Kafka messages can be used to prevent the processing of old logs that are no longer useful. For example, skipping logs that are older than a certain age or logs that have already been analyzed and processed.

## See Also

- [Filtering API](Pro-Consumer-Groups-Filtering-API) - Foundation for Expiring Messages and custom message filtering
- [Delayed Topics](Pro-Consumer-Groups-Delayed-Topics) - Processing messages at specific future times
- [Dead Letter Queue](Consumer-Groups-Dead-Letter-Queue) - Handling expired messages that need review
