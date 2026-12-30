# WaterDrop Transactions

!!! tip "Transactional and Exactly-Once Semantics Support in Consumers"

    Karafka Pro supports transactional operations and Exactly-Once Semantics for both producers and consumers. This enhanced functionality includes the production of messages and the committing of consumer offset within the same transaction. This ensures atomicity and consistency in message handling, making your data streaming processes more reliable and efficient. For a detailed understanding of these capabilities and their implementation, refer to the Karafka Pro [Transactions](Pro-Consumer-Groups-Transactions) documentation section.

WaterDrop transactions enable users to send multiple messages to multiple topics/partitions so that all messages are successfully published or none are, ensuring atomicity.

## Using Transactions

Before using transactions, you need to configure your producer to be transactional. This is done by setting `transactional.id` in the `kafka` settings scope:

```ruby
producer = WaterDrop::Producer.new do |config|
  config.kafka = {
    'bootstrap.servers': 'localhost:9092',
    'transactional.id': 'unique-id'
  }
end
```

The `transactional.id` is a unique identifier associated with a Kafka producer that allows it to participate in Kafka transactions. It is fundamental to achieving exactly-once semantics in Kafka.

A single `transactional.id` should only be used by one producer instance. Using the same `transactional.id` across multiple producer instances simultaneously can lead to undefined behavior and potential data inconsistencies.

### Simple Usage

The only thing you need to do to start using transactions is to wrap your code with a `#transaction` block:

```ruby
producer.transaction do
  producer.produce_async(topic: 'topic1', payload: 'data1')
  producer.produce_async(topic: 'topic2', payload: 'data2')
end
```

### Producing Messages One After Another

When a WaterDrop producer is set up in a transactional mode, every single message production will automatically start its transaction when it is not wrapped within a transaction block. While this ensures atomicity for each message, there are more efficient approaches. Each transaction will introduce additional latency due to the overhead of starting and completing a transaction for every message.

For optimized performance, it is advisable to use batch dispatches. By batching messages, you can reduce the number of transactions and, consequently, the associated overheads. This will improve throughput and minimize the latency introduced by frequent transaction initiations and completions. In a transactional setting, batching is key to balancing consistency and performance.

**BAD**:

```ruby
# This code with a transactional producer will create and commit transaction
# with each outgoing message, slowing things down
Users.find_each do |user|
  producer.produce_async(topic: 'users', payload: user.to_json)
end
```

**BETTER**:

```ruby
# This code will create one transaction
# The downside is, that the transaction can reach a timeout if there are many users
producer.transaction do
  Users.find_each do |user|
    producer.produce_async(topic: 'users', payload: user.to_json)
  end
end
```

**BEST**:

```ruby
# This code will create a transaction per batch without risk of the transaction timeout
Users.find_in_batches do |users|
  producer.transaction do
    users.each do |user|
      producer.produce_async(topic: 'users', payload: user.to_json)
    end
  end
end
```

### Producing In Batches

When using WaterDrop's `#produce_many_sync` and `#produce_many_async` methods, there is an inherent convenience built-in: WaterDrop will automatically encase the dispatch within a transaction. Hence, if your producer is already configured to be transactional, there is no need for an additional outer `#transaction` block. It streamlines the process, ensuring that your batch messages get delivered or none at all without requiring extra layers of transactional wrapping.

```ruby
# In case of batch messages production, the `#transaction` wrapper is not needed.
producer.transaction do
  producer.produce_many_async(messages)
end

# The code below will wrap the dispatch with a transaction automatically
producer.produce_many_async(messages)
```

### Aborting Transaction

Any exception or error raised within a transaction block will automatically result in the transaction being aborted. This ensures that if there are unexpected behaviors or issues during message production or processing, the entire batch of messages within that transaction will not be committed, preserving data consistency.

Below, you can find an example that ensures that all the messages are successfully processed and only in such cases all produced messages are being sent to Kafka:

```ruby
producer.transaction do
  messages.each do |message|
    payload = message.payload

    next unless message.payload.fetch(:type) == 'update'

    # If this exception is raised, none of the messages will be dispatched
    raise UnexpectedResource if message.payload.fetch(:resource) != 'user'

    # Pipe the data to users specific topic
    producer.produce_async(topic: 'users', payload: message.raw_payload)
  end
end
```

WaterDrop also provides a manual way to abort a transaction by raising an error. By using `raise WaterDrop::AbortTransaction`, you can signal the transaction to abort. This method is advantageous when you want to abort a transaction based on some business logic or condition without throwing an actual error that would leak out of the transaction.

```ruby
producer.transaction do
  messages.each do |message|
    # Pipe all events
    producer.produce_async(topic: 'events', payload: message.raw_payload)
  end

  # And abort if more events are no longer needed
  raise(WaterDrop::AbortTransaction) if KnowledgeBase.more_events_needed?
end
```

In both behaviors, the overarching principle is to ensure data consistency and reliability. Whether you are aborting due to unforeseen errors or specific business logic, Karafka provides the tools necessary to manage your transactions effectively.

### Delivery Handles and Delivery Reports

In WaterDrop, when dispatching messages to Kafka, the feedback mechanism about the delivery status of a message depends on whether you choose synchronous or asynchronous dispatching. You will receive a delivery report for synchronous dispatches, providing immediate feedback about the message's delivery status. With synchronous dispatch, your program will pause and await a confirmation from the Kafka broker, signaling the successful receipt of the message.

Both delivery handles and delivery reports are supported when working within transactions, but they behave differently in this context. Delivery reports will have relevant details, such as the appropriate partition and offset values; however, a crucial distinction is the difference between message "delivery" and its visibility to consumers in a transactional setting. Even if the delivery report acknowledges the successful dispatch of a message, it does not guarantee that consumers will see it. Messages sent within a transaction have their offsets "reserved" in Kafka. But, unless the transaction is fully committed, these messages might not reach the consumers. Instead, they may undergo a "compaction" process, where they are essentially removed or not made visible to consumers.

In a transactional context with WaterDrop, a delivery report signals the message's successful reservation in Kafka, not its eventual consumability. The entire transaction must be successfully committed for a message to be available for consumption.

Below you can find an example of an aborted transaction with reports that indicate the offsets reserved for dispatched messages. While those offsets were reserved, they will never be passed to consumers.

```ruby
reports = []

producer.transaction do
  10.times do
    reports << producer.produce_sync(topic: 'events', payload: rand.to_s)
  end

  raise WaterDrop::AbortTransaction
end

reports.each do |report|
  puts <<~MSG.tr("\n", '')
    "Aborted message was sent to: #{report.topic_name}##{report.partition}
    and got offset: #{report.offset}"
  MSG
end

# Aborted message was sent to: events#0and got offset: 33
# Aborted message was sent to: events#0and got offset: 34
# Aborted message was sent to: events#0and got offset: 35
# Aborted message was sent to: events#0and got offset: 36
# ...
```

It is also vital to grasp a specific behavior when dealing with messages within a Kafka transaction in WaterDrop. If messages are part of a transaction but have yet to be delivered, and you attempt to use the `#wait` method on their delivery handles, you might encounter a `Rdkafka::RdkafkaError` `purge_queue` error. This error arises because the Kafka brokers did not acknowledge these undelivered messages. If the encompassing transaction is aborted, these messages are consequently removed from the delivery queue. This removal triggers the `purge_queue` error since you are essentially waiting on handles of messages that have been purged due to the transaction's abort.

```ruby
handles = []

producer.transaction do
  100.times do
    # Async is critical here
    handles << producer.produce_async(topic: 'events', payload: rand.to_s)
  end

  raise WaterDrop::AbortTransaction
end

# If messages were not yet acknowledged by the broker during the transaction
# this may raise an error as below
handles.each(&:wait)

# Local: Purged in queue (purge_queue) (Rdkafka::RdkafkaError)
```

### Risks of Early Exiting Transactional Block

In all versions of WaterDrop, using `return`, `break`, or `throw` to exit a transactional block early is not allowed.

However, the behavior differs between versions:

- **pre 2.8.0**: Exiting a transaction using `return`, `break`, or `throw` would cause the transaction to rollback.
- **2.8.0 and Newer**: Exiting a transaction using these methods will raise an error.

It is **not** recommended to use early exiting methods. To ensure that transactions are handled correctly, refactor your code to avoid using `return`, `break`, or `throw` directly inside transactional blocks. Instead, manage flow control outside the transaction block.

**BAD**:

```ruby
MAX = 10

def process(messages)
  count = 0

  producer.transaction do
    messages.each do |message|
      count += 1

      producer.produce_async(topic: 'events', payload: message.raw_payload)

      # This will trigger a rollback or an error.
      # Do not do this
      return if count >= MAX
    end
  end
end
```

**GOOD**:

```ruby
MAX = 10

def process(messages)
  producer.transaction do
    # Early return from this method will not affect the transaction.
    # It will be committed.
    insert_with_limit(messages)
  end
end

def insert_with_limit(messages)
  count = 0

  messages.each do |message|
    count += 1

    producer.produce_async(topic: 'events', payload: message.raw_payload)

    # This would not trigger a rollback or raise an error.
    return if count >= MAX
  end
end
```

## Delivery Warranties

When a WaterDrop transaction is committed without errors, it guarantees that all messages within the transaction have been successfully produced. This simplifies the process of instrumentation and monitoring of the producer and messages dispatch process significantly:

- **Single Point of Failure**: The end (commit) of the transaction is the primary focus. Its successful execution implies that all messages in the transaction have been produced, eliminating the need for additional checks.

- **Implicit Success Confirmation**: The absence of errors during transaction commitment implicitly confirms successful message production.

Because of the above, delivery reports may seem useless, however, while delivery reports are optional in transactional contexts, they still can help retrieve the offset of messages accepted by the broker, which can be valuable for tracking and auditing purposes.

## Internal Errors Retries

WaterDrop is designed to be intelligent about handling transaction-related errors. It discerns which errors can be retried and will attempt based on the configuration settings. The retries are not immediate - they come with a backoff period, giving the system a brief respite before trying again. This approach can mitigate transient issues that might resolve themselves after a short period.

Regardless of the nature of the error - whether retryable or not - WaterDrop ensures transparency by publishing instrumentation events to `error.occurred` channel. This feature keeps the stakeholders informed, and potential interventions or investigations can be started if a pattern of errors emerges.

Errors encapsulated as `Rdkafka::RdkafkaError` offer insight into their nature, helping formulate a response strategy. Here is how you can interpret them:

- **retryable**: Indicates that a particular operation, such as offset commit, can be retried after a backoff. The assumption is that the operation should function as expected after the retry. WaterDrop is configured to attempt these retries several times before deeming it a failure.

- **fatal**: These errors signify issues from which there is no recovery, irrespective of the number of retry attempts. An example is being fenced out of a transaction. When encountering fatal errors, it is recommended to investigate the root cause, as they might indicate underlying severe problems.

- **abortable**: Errors in this category are not recoverable in the current context of the ongoing transaction. While the error might not be fatal to the system, it does necessitate the abortion of the present transaction to maintain data integrity and consistency.

Below, you can find an example monitor that will print only transaction-related errors with extra status info:

```ruby
producer.monitor.subscribe('error.occurred') do |event|
  next unless event[:type].start_with?('transaction.')

  error = event[:error]

  puts 'Rdkafka error occurred during the transaction'
  puts "Error: #{error}"
  puts "Retryable: #{error.retryable?}"
  puts "Abortable: #{error.abortable?}"
  puts "Fatal: #{error.fatal?}"
end
```

Errors that are neither retryable, abortable, nor fatal are considered fatal as well.

## Purge Errors

Purge errors occur mostly when WaterDrop cannot deliver a given message for an extended period and decides to remove it from its internal queue.

In the context of a standard producer, a purge error is relatively uncommon and usually indicative of a problem. This type of error often arises when WaterDrop cannot deliver a given message to Kafka for an extended period. Common causes include network issues, Kafka broker unavailability, or misconfigurations.

Given the unexpected nature of purges in this context, they are flagged as errors. When such a situation arises, WaterDrop propagates the purge error via the `error.occurred` notification channel. As these are not typical behaviors, they should be diligently monitored and addressed.
Conversely, purge errors take on a different meaning within a transactional producer context. Specifically, during aborted transactions, it is a standard operation for WaterDrop to purge each message within the transaction that has not been dispatched to Kafka yet. This behavior is expected and part of how transactional processes ensure atomicity and consistency.

This purging process is anticipated within transactional boundaries, so these purge errors are not considered typical "errors." Instead of using the `error.occurred` notification channel, WaterDrop uses the `message.purged` channel to report these events. This distinction is crucial to ensure system monitors or logs are not flooded with false positives when working with transactional producers.

Not every message of an aborted transaction is purged, though. A message is only purged if it was still sitting in the local queue when the abort happened. If the broker had already acknowledged it, there is nothing left to purge: the message stays in the log as part of an aborted transaction, and its delivery handle carries a real partition and offset instead of a `Purged in queue` error. Both outcomes are normal, and which one you get is a matter of timing. Enabling `wait_timeout_on_transaction_abort` (see [Aborting Right After Producing](#aborting-right-after-producing)) makes the second one deliberate for the transaction's first message, because WaterDrop waits for its acknowledgement before aborting.

Neither outcome changes what consumers see. As covered in [Delivery Handles and Delivery Reports](#delivery-handles-and-delivery-reports), a delivery inside a transaction only means the message was reserved in Kafka, never that it became consumable. Visibility comes from the commit, so a message belonging to an aborted transaction is never processed by `read_committed` consumers, whether it was purged locally or written to the log. A missing `message.purged` event is therefore not a sign that something leaked out of a rolled back transaction.

## Timeouts

The `transaction.timeout.ms` parameter in Kafka is a configuration setting specifying the maximum amount of time (in milliseconds) a transactional session can remain open without being completed. Kafka aborts an expired transaction on a periodic check, not at the moment the timeout passes, so a transaction that runs a little over `transaction.timeout.ms` may still commit.

This behavior may impact you in the following ways:

- **Ensures Bounded Transaction Durations**: With `transaction.timeout.ms` in place, WaterDrop ensures that no transaction lingers indefinitely. This is especially crucial when unforeseen issues might prevent a transaction from completing normally. Having a set timeout ensures system resources are not indefinitely tied up with stalled or zombie transactions.

- **Enhances System Resilience**: By auto-aborting transactions that surpass the set timeout, we avoid potential deadlocks or long-running transactions that might block other critical operations.

- **Determines Batch Size**: If you are sending a batch of messages as a part of a single transaction in WaterDrop, you need to ensure that the entire batch can be processed within the `transaction.timeout.ms` window. If the processing time risks exceeding this timeout, consider reducing the batch size or optimizing the processing speed.

- **Error Handling**: When Kafka aborts a transaction because of this timeout, the next produce of this producer fails with `invalid_producer_epoch`, which librdkafka reports as the fatal `fenced` error. `fenced` is in the default `non_reloadable_errors`, so WaterDrop does not reload the client, and every later transaction on this producer raises `fenced`. With this default, a retry on the same producer always fails: close the producer and create a new one. To make WaterDrop reload the client instead, remove `:fenced` from `non_reloadable_errors` (for example `config.non_reloadable_errors = []`). The timed-out transaction still raises `fenced`, but WaterDrop then reloads the client, and the next transaction on this producer can commit. Do this only when each `transactional.id` is used by one producer at a time. A timeout and a takeover by another producer with the same `transactional.id` end in the same `fenced` error, so WaterDrop cannot tell them apart. After a takeover, the reload fences the newer producer, and when both producers reload, they can keep fencing each other for as long as both run. A committed transaction resets the reload attempts count, so `max_attempts_on_transaction_fatal_error` does not stop this. None of the messages from the timed-out transaction become visible to `read_committed` consumers.

- **A Balancing Act**: Setting the correct value for `transaction.timeout.ms` requires a balance. If it is too short, legitimate transactions requiring more time might get prematurely aborted, leading to increased retries and system overhead. If it is too long, it might delay the detection and resolution of genuine issues.

!!! warning "Potential Exceedance of `max_wait_timeout` in WaterDrop Transactions"

    When working with transactions in WaterDrop, especially in clusters experiencing connectivity issues or unavailability, be aware that the `max_wait_timeout` parameter may be exceeded. This behavior is due to the internal retry policies within WaterDrop, which are critical for maintaining system stability. Although this might result in longer wait times, it is an expected and necessary mechanism to ensure reliable message delivery and consistency across transactions. Therefore, this will not be addressed or altered in future updates.

## `transactional.id` Management and Fencing

One of the critical aspects of `transactional.id` is its ability to "fence out" older instances of a producer. If a producer instance with a given `transactional.id` crashes and another instance starts with the same `transactional.id`, Kafka ensures that the older producer instance cannot commit any more messages, preventing potential duplicates. This behavior is called fencing.

Below, you can find an example of how fencing works. After `producer2` first transaction, `producer1` will no longer be able to produce messages and will raise an error:

```ruby
kafka_config = {
'bootstrap.servers': 'localhost:9092',
'transactional.id': 'unique-id'
}

producer1 = WaterDrop::Producer.new do |config|
  config.kafka = kafka_config
end

producer2 = WaterDrop::Producer.new do |config|
  config.kafka = kafka_config
end

producer1.transaction do
  producer1.produce_async(topic: 'example', payload: 'data')
end

producer2.transaction do
  producer2.produce_async(topic: 'example', payload: 'data')
end

# This will raise an error as Kafka will fence out this producer instance
producer1.transaction do
  producer1.produce_async(topic: 'example', payload: 'data')
end
```

Here are some recommendations on how to set the `transactional.id` value:

1. **Uniqueness**: Ensure each producer instance has a unique `transactional.id`. This avoids conflicts and allows Kafka to correctly track and manage the state of each producer's transactions.

1. **Durability**: The `transactional.id` is meant to be durable across producer restarts. If a producer goes down and comes back up, it should use the same `transactional.id` to resume its activities.

1. **Avoid Sharing**: Never use the same transactional.id across multiple producer instances simultaneously. This can lead to unexpected behavior and data inconsistencies.

1. **Consistent Mapping**: If you have a particular processing task or a set of tasks, always assign the same `transactional.id` to them. This consistent mapping helps maintain exactly-once semantics, especially if jobs or producers restart.

1. **Storage**: Consider storing the mapping of `transactional.id` to specific tasks or workflows in durable storage. This ensures that even if your application restarts, you can consistently assign the correct `transactional.id` to each task.

1. **Monitoring**: Regularly monitor the transactions in your Kafka cluster. Look for anomalies or issues related to specific `transactional.id`, such as frequent aborts. This can help in early detection of potential problems.

1. **Fencing Awareness**: Understand that Kafka uses the `transactional.id` for producer fencing. Suppose a new producer instance starts with an existing transactional.id, older instances with the same ID will be "fenced out" and unable to send more messages. This is a protective measure to ensure data consistency, but be aware of this behavior when managing producer lifecycles.

1. **Avoid Overloading**: While it might be tempting to use highly descriptive `transactional.id` that encapsulates a lot of meta-information about the producer or task, keep them reasonably short and meaningful. This ensures better performance and manageability.

By adhering to these recommendations, you can ensure reliable transactional processing in Karafka and avoid potential pitfalls related to mismanagement of `transactional.id`.

## Nested Transaction

In certain situations, developers might inadvertently nest transactions within one another. With WaterDrop, this is gracefully handled to prevent any undesired side effects.

When using the WaterDrop producer, it possesses an inherent awareness of an ongoing transaction. If you start a nested transaction - starting another transaction inside an existing one - the producer will not get confused or start a separate, inner transaction. Instead, it will treat the entire sequence of operations as if they were under a single wrapping transaction from the beginning.

This intelligent behavior ensures:

1. **Simplicity**: You do not need to manage or be overly cautious about accidentally nesting transactions.

1. **Consistency**: Whether it is a single or mistakenly nested transaction, the outcome remains consistent; messages will either all be committed or aborted.

1. **Performance**: Since WaterDrop recognizes and avoids starting multiple transactions, there is no additional overhead or latency from nested transaction initiations.

Because there is only one transaction, an inner block does not have its own rollback:

- `raise WaterDrop::AbortTransaction` in an inner block aborts the whole outer transaction and ends the outer block. No error reaches the caller. This applies only when the outer block does not rescue it: `WaterDrop::AbortTransaction` is a `StandardError`, so an outer `rescue => e` catches it, and the outer transaction then commits as in the next point.
- An error raised in an inner block and rescued in the outer block does not undo the messages of the inner block. They are committed with the outer transaction.

While it is generally good practice to be explicit and avoid nesting, with WaterDrop, you can be assured that even if nested transactions occur, they are handled without any adverse effects.

```ruby
producer.transaction do
  producer.produce_async(topic: 'my_data', payload: rand.to_s)

  producer.transaction do
    producer.produce_async(topic: 'my_data', payload: rand.to_s)

    producer.transaction do
      producer.produce_async(topic: 'my_data', payload: rand.to_s)
    end
  end
end

# The above code conceptually behaves like that:
producer.transaction do
  producer.produce_async(topic: 'my_data', payload: rand.to_s)
  producer.produce_async(topic: 'my_data', payload: rand.to_s)
  producer.produce_async(topic: 'my_data', payload: rand.to_s)
end
```

## Instrumentation

In  WaterDrop, transaction-related events are monitored, emitting notifications for key activities. These events include:

- `transaction.started`
- `transaction.committed`
- `transaction.aborted`
- `transaction.marked_as_consumed`
- `transaction.finished`

`transaction.finished` is emitted only when the transactional block completes: after a commit, or after the block raises `WaterDrop::AbortTransaction`. When the block raises any other error or exits early, WaterDrop aborts the transaction and does not emit `transaction.finished`. `transaction.aborted` is emitted when this abort succeeds. When the abort itself fails, for example after a [timeout](#timeouts), WaterDrop emits `error.occurred` with the `transaction.abort` type instead. To track failed transactions, subscribe to both events.

Listeners can subscribe to these events, which integrate with Karafka and WaterDrop's monitoring and logging systems. This feature ensures that every crucial phase of transaction processing is observable, aiding in debugging, performance monitoring, and system reliability.

!!! warning "Event Subscription with Multiple Producers"

    In setups using WaterDrop's built-in [connection pool](WaterDrop-Connection-Pool) or multiple dedicated producers, remember to subscribe your event listeners to each producer instance. Each producer operates independently, so subscriptions are not automatically shared across instances. To avoid subscribing to every producer by hand, attach your transaction listeners from inside a global `producer.created` subscription instead, as shown in Option 2 below. Failure to subscribe to each individual producer can result in missing critical transaction-related events.

```ruby
# Option 1: Subscribe to individual producer instances (traditional approach)
producer = WaterDrop::Producer.new

producer.setup do |config|
  config.kafka = { 'bootstrap.servers': 'localhost:9092' }
end

producer.monitor.subscribe('transaction.started') do |_event|
  puts "Wow, transaction just started!"
end

producer.monitor.subscribe('transaction.committed') do |_event|
  puts "Wow, transaction just got committed!"
end

producer.monitor.subscribe('transaction.aborted') do |_event|
  puts "Wow, transaction just got aborted!"
end

# Option 2: Automatically attach transaction listeners to every producer as it's created,
# instead of subscribing to each instance manually
WaterDrop.monitor.subscribe('producer.created') do |event|
  producer = event[:producer]

  producer.monitor.subscribe('transaction.started') do |_event|
    puts "Global: Transaction started on any producer"
  end

  producer.monitor.subscribe('transaction.committed') do |_event|
    puts "Global: Transaction committed on any producer"
  end

  producer.monitor.subscribe('transaction.aborted') do |_event|
    puts "Global: Transaction aborted on any producer"
  end
end
```

## Fatal Errors Recovery Strategy

When a librdkafka error fails a transaction, the producer can close and recreate its underlying client. This ensures that the system can continue operating without being halted by a single instance failure. The failed transaction rolls back automatically, allowing the new instance to take over safely.

The reloading mechanism is used exclusively within locked transactions, eliminating the risk of race conditions. By default, `fenced` is excluded through `non_reloadable_errors`. Fencing usually means that another producer with the same `transactional.id` took over. If WaterDrop reloaded the client in that case, the new client would keep the same `transactional.id` and fence the newer producer, so the two producers could keep fencing each other for as long as both run. When Kafka aborts a transaction on `transaction.timeout.ms`, the producer also becomes `fenced`, so with the default `non_reloadable_errors` WaterDrop does not reload the client of this producer either. See [Timeouts](#timeouts) for what to do.

The reload runs on any librdkafka error that fails a transaction, including errors from the commit. The system reloads when the error itself or its cause is a `Rdkafka::RdkafkaError`, with specific exclusions to avoid unintended reloading. An error raised by other code, such as Karafka, also reloads the client when its cause is a librdkafka error. This is a trade-off: WaterDrop aborts every failed transaction anyway. The extra reload adds the overhead of closing and reconnecting and purges the WaterDrop buffer.

This reload is on by default (`reload_on_transaction_fatal_error` is `true`). After `max_attempts_on_transaction_fatal_error` reloads without a committed transaction, WaterDrop stops reloading. The reload applies to all code that produces through the producer, including the Web UI when it reports through a transactional `Karafka.producer`. See [Transactional Producer Fatal Error Recovery](WaterDrop-Error-Handling#transactional-producer-fatal-error-recovery) for the related settings and their limits.

If you find this behavior undesired, set the `reload_on_transaction_fatal_error` configuration value to `false`. The producer client is then not reloaded, giving you control over how the system responds to these errors.

## Aborting Right After Producing

Aborting a transaction right after producing to it can go wrong in two ways. Both are the same `librdkafka` defect ([#4849](https://github.com/confluentinc/librdkafka/issues/4849)), not something WaterDrop causes.

`librdkafka` registers a transaction's partitions with the coordinator via `AddPartitionsToTxn`, then ends the transaction with `EndTxn`. On abort it does not wait for the registration to be answered. If the abort wins that race, it can still complete correctly, or fail in one of two ways.

The abort can reach the coordinator before it has registered the partitions. The coordinator then rejects the abort with a fatal `INVALID_TXN_STATE`. The error is fatal, so the client is unusable and WaterDrop has to reload it (see [Fatal Errors Recovery Strategy](#fatal-errors-recovery-strategy)). This takes a producer that has just committed a previous transaction, then opens a new one, produces, and aborts before the registration completes. It appears only under load, so most users never see it. The rollback still holds; the cost is the fatal error and the reload behind it.

An async produce followed by an abort within a few milliseconds can leave the transaction open, even with no other load on the broker. The registration succeeds, but its response arrives while the abort is already running; `librdkafka` ignores it and does not send `EndTxn`, so the abort reports success while the coordinator keeps the transaction open. It stays open until `transaction.timeout.ms`, unless the producer completes another transaction before then. If the timeout is reached, the broker ends it, and the next transaction of that producer can fail with a fatal `fenced`. This case is not limited to a producer that committed a previous transaction: it can hit a producer's first one. `fenced` is in the default `non_reloadable_errors`, so WaterDrop does not reload the client. See [Timeouts](#timeouts) for what to do.

The upstream fix ([#5678](https://github.com/confluentinc/librdkafka/pull/5678)) is merged but not yet released.

### Mitigating It

Setting `wait_timeout_on_transaction_abort` to a positive number of milliseconds makes WaterDrop wait for the transaction's first delivery before aborting, for at most that long. It is an upper bound rather than a fixed delay: the wait ends as soon as the delivery is acknowledged, which normally happens immediately.

```ruby
producer = WaterDrop::Producer.new do |config|
  config.kafka = {
    'bootstrap.servers': 'localhost:9092',
    'transactional.id': 'my-transactional-id'
  }

  # Wait up to 5 seconds for the first delivery before aborting
  config.wait_timeout_on_transaction_abort = 5_000
end
```

One delivery is enough: a message cannot be acknowledged until its partition has completed registration, and one registration is all the coordinator needs to treat the transaction as ongoing. The `EndTxn` that follows is then valid, however many partitions it spans. Resolving the registration before the abort prevents both cases, so a synchronous produce before the abort works too.

The wait is bounded and best-effort: if the delivery does not arrive in time, WaterDrop aborts as before. For the `INVALID_TXN_STATE` case the fatal remains recoverable through the reload. For the open-transaction case the reload does not recover it under the default `non_reloadable_errors`: the transaction can stay open on the broker and, once the timeout passes, fence the producer; see [Timeouts](#timeouts). The wait applies only while the transaction is healthy, that is when you abort with `WaterDrop::AbortTransaction` or your own code raises. Once `librdkafka` reports an error the transaction stops delivering, so WaterDrop skips the wait rather than stalling on a delivery that can never arrive.

The setting is disabled by default (`0`). Waiting for that acknowledgement means the transaction's first message is written to the log rather than purged from the local queue, which is what [Purge Errors](#purge-errors) describes.

## Limitations

Karafka producer transactions provide atomicity over streams, but users should be mindful of the following limitations:

- **Not Database Transactions**: WaterDrop transactions are distinct from database transactions. They do not support the rollback states typically in databases. Aborting a transaction ensures that the messages are not published but will not "undo" other side effects arising from message processing.

- **Latency**: Transactions necessitate coordination amongst Kafka brokers, leading to added latency.

- **Hanging Transactions**: Transactions that do not complete (neither committed nor aborted) can impact the Last Stable Offset (LSO) in Kafka. This can block consumers from reading new data until the hanging transaction is resolved, affecting data consumption and overall system throughput.

- **Web UI Dispatch Interference**: When both user code and Karafka Web UI use `Karafka.producer`, prolonged transactions can block the Web UI from reporting data due to a held lock, blocking other dispatches to Kafka. Ensure brief transactions, avoid concurrent access or initialize additional producers to mitigate this.

- **Handling Purge Errors in Transactions**: Purge errors are common during aborted transactions. Instead of broadcasting these through the `error.occurred` notification channel, they are relayed via the `message.purged` notification. This distinction is important because undelivered messages from an aborted transaction will trigger this notification. Recognizing these as standard behavior rather than errors is crucial when working with transactions.

- **Topic Creation During Production**: While WaterDrop's transactional producer can operate with non-existent topics when `allow.auto.create.topics` is set to `true`, creating topics beforehand is **strongly** advised. Failing to do so can lead to errors like:

    > Broker: Producer attempted a transactional operation in an invalid state (invalid_txn_state)

- **Thread Safety with WaterDrop**: While WaterDrop is inherently thread-safe, there are specifics to keep in mind for transactions:
    - **Lock During Transactions**: WaterDrop locks access to itself when a transaction is underway. For those anticipating high transactional loads, consider using multiple producers. This way, while one producer is engaged in a transaction in one thread, others can operate independently.

    - **Exclusive Transactional Usage**: Should you configure a producer as transactional, be aware that it cannot then be used for non-transactional messaging, and all producer operations will be wrapped with a transaction.

- **Kafka System Records and Offset Allocation**: Kafka transactions, by design, create an additional record in the topic partition. This record is a system record and does not contain any user data. However, this, along with the messages from aborted transactions, does occupy offsets. These offsets are not merely placeholders; they represent an actual record in the Kafka log. Aborted transactions, despite not delivering messages, take up space in the log and modify the offset count. In the Karafka Web UI, these are visible as system records. This behavior can sometimes lead to confusion, as users might observe a disparity between the number of user messages and the total count of records (including system records). Recognizing and understanding these system records can help users better manage and diagnose issues with their Kafka topics and transactions.

    Below, you can find an example of how the Karafka Web UI reports topic looks when all the records are created using the transactional producer:

    <p align="center">
      <img src="https://karafka.io/assets/misc/printscreens/web-ui/explorer_transactional.png" alt="karafka web ui transactional explorer"/>
    </p>

These limitations underline the importance of a thorough understanding and careful implementation when using Kafka transactions, especially with tools like WaterDrop.

## Example Use Cases

- **Order Processing Systems**: When an order is placed, various events might be produced, such as order creation, payment processing, and inventory updates. All or none of these events must be published to ensure data consistency.

- **Financial Systems**: Consider a system responsible for handling bank transfers. Two events are produced for a transfer - debit from the source account and credit to the destination account. To maintain financial integrity, both events must be processed atomically.

- **Inventory Management**: Two actions might occur concurrently when selling a product online - updating the inventory count and notifying the shipping service. If only one of these actions is successful, it could result in data inconsistency.

- **Multi-step Workflows**: In processes involving multiple steps (like data transformation and aggregation), and each stage results in a message, all messages in the workflow must be published to maintain a consistent view of the workflow's state.

- **Audit Logging Systems**: When an action is performed, it may produce multiple audit logs. All related audit logs must be written atomically to ensure a complete trail of events.
