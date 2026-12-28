Understanding WaterDrop error handling mechanisms is crucial for developing robust and reliable Kafka-based applications.

!!! note "Covers the Standard Producer, Not Transactional"

    This document focuses on error handling for the Standard Producer (non-transactional). For information regarding the error behavior of the Transactional Producer, it is highly recommended to refer to the [Transactional Producer](WaterDrop-Transactions) documentation.

WaterDrop operates with a fully asynchronous architecture, maintaining a memory buffer for efficiently handling messages. This buffer stores messages waiting to be dispatched or already in the delivery process. Following the delivery of a message or the occurrence of an error after reaching the maximum retry limit, WaterDrop enqueues a delivery event into an internal event queue. This event includes the relevant delivery outcome, ensuring that each message's status is accurately tracked and managed within the system.

## Operational Modes

WaterDrop provides three distinct APIs, each with unique error-handling behaviors that are essential to understand for practical usage:

1. **Single Message Dispatch (`#produce_sync` and `#produce_async`)**: These methods send a single message to Kafka. Errors in this mode are specifically related to the individual message being sent. If an error occurs, it is directly tied to the single message dispatch attempt, making it straightforward to identify and handle issues related to message production or delivery.

1. **Batch Dispatch (`#produce_many_sync` and `#produce_many_async`)**: These methods allow sending multiple messages to Kafka in a batch. In this mode, errors can be more complex, as they might pertain to any single message within the batch. It is vital to have a strategy to identify which message(s) caused the error and respond accordingly. Error handling in this context needs to consider partial failures where some messages are dispatched successfully while others are not.

1. **Transactional Dispatch**: This mode supports operations within a Kafka transaction. It suits scenarios where you must maintain exactly-once delivery semantics or atomicity across multiple messages and partitions. Errors in this mode can be transaction-wide, affecting all messages sent within the transaction's scope. The transactional producer operates under its own set of rules and complexities, and it is crucial to refer to the [specific documentation](WaterDrop-Transactions) page dedicated to transactional dispatch for guidance on handling errors effectively.

## Error Types

WaterDrop errors fall into the following types:

- **Pre-Handle Inline Errors**: These errors occur at the initial stage of message production, preventing the creation of a delivery handle. Inline errors indicate the message has not been sent to the message queue. A typical example of this type of error is the `:queue_full`, which occurs when the message cannot be queued due to a lack of available buffer space. Another example is a failed metadata request for a message with `partition_key` when no partition count is known for its topic, or when the refresh of a known count fails on a non-transient error. In this case, WaterDrop raises `WaterDrop::Errors::ProduceError` (`WaterDrop::Errors::ProduceManyError` for batches) with `Rdkafka::Producer::PartitionCountError` as its `#cause` (see [Partition Key](WaterDrop-Usage#partition-key)).

- **Wait Timeout Errors**: This error arises when there is an exception during the invocation of the `#wait` method on a delivery handle. This can happen either when calling `#wait` directly after `#produce_async`, or when producing messages synchronously, especially if the maximum wait time is reached. Notably, a wait error does not necessarily mean that the message will not be delivered; it primarily indicates that the allotted wait time for the message to be processed was exceeded. Know that `#wait` can raise additional errors, indicating final delivery failure. With the default configuration where `max_wait_timeout` exceeds other message delivery timeouts, the `#wait` raised error should always be final.

- **Intermediate Errors**: These errors can occur anytime, are not necessarily linked to producing specific messages, do not happen inline, and are published via the `error.occurred` notifications channel. They usually signify operational problems within the system and are often temporary. Intermediate errors might indicate issues such as network interruptions or temporary system malfunctions. They are not directly tied to the fate of individual messages but rather to the overall health and functioning of the messaging system.

- **Delivery Failures**: This type of error is specifically related to the non-delivery of a message. A delivery failure occurs when a message, identifiable by its label, is retried several times but ultimately fails to be delivered. After a certain period, WaterDrop determines that it is no longer feasible to continue attempting delivery. This error signifies a definitive failure in the message delivery process, marking the end of the message's lifecycle with a non-delivery status.

- **ProduceMany Errors**: During non-transactional batch dispatches, some messages may be successfully enqueued, and some may not. In such a case, this error will be raised. It will contain a `#dispatched` method with appropriate delivery handles for successfully enqueued messages. Those messages have the potential to be delivered based on their delivery report, but messages without matching delivery handles were for sure rejected and not enqueued for delivery.

- **Transactional ProduceMany Errors**: In a transactional batch dispatch, all messages within the transaction are either successfully enqueued and delivered together or not at all. If a failure occurs during the transaction, no messages are dispatched, and a rollback is performed. Therefore, the `#dispatched` method will always be empty in this error, as either all messages have been delivered successfully or none have been delivered. The transactional nature ensures atomicity, meaning that partial success or failure is not possible, and no message delivery handles will be available for any messages in case of a rollback.

- **Producer Closed Errors**: When a concurrent `#close` stops `#produce_many_sync` or `#produce_many_async` mid-batch, WaterDrop raises `WaterDrop::Errors::ProducerClosedError`. Its `#dispatched` method works like the one on `ProduceManyError`: it holds the delivery handles of the messages enqueued before the close, and messages without a matching handle were not enqueued for delivery. Outside a batch, `#dispatched` is empty.

- **Fatal Errors**: These are critical errors that prevent the producer from continuing to operate correctly. Fatal errors can occur in both idempotent and transactional producers. When a fatal error occurs, the producer may need to be reloaded to recover. WaterDrop provides automatic recovery mechanisms to handle these errors gracefully. See the [Fatal Error Recovery](#fatal-error-recovery) section for more details.

Each error type plays a crucial role in understanding and managing the complexities of message handling in WaterDrop, providing precise categorization for troubleshooting and system optimization.

## Errors' Impact on the Delivery

<table>
    <thead>
      <tr>
        <th>Error Type</th>
        <th>Delivery Failed</th>
        <th>Details</th>
      </tr>
    </thead>
    <tbody>
        <tr>
            <td>Pre-Handle Inline Errors</td>
            <td>Yes</td>
            <td>Errors occurring before delivery confirmation suggest non-delivery. For non-transactional batches, partial delivery may occur. <code>ProduceManyError</code> is raised, detailing messages via <code>#dispatched</code> for successful sends, while <code>#cause</code> reveals the original error.</td>
        </tr>
        <tr>
            <td>Wait Timeout Errors</td>
            <td>No</td>
            <td>The <code>Rdkafka::Producer::WaitTimeoutError</code> occurs when the <code>#wait</code> exceeds its limit without receiving a delivery report. It implies prolonged waiting, not necessarily message non-delivery.</td>
        </tr>
        <tr>
            <td>Intermediate Errors on <code>error.occurred</code></td>
            <td>No</td>
            <td>Intermediate errors without a <code>delivery_report</code> key in <code>error.occurred</code> are temporary, identified by a <code>librdkafka.error</code> type, indicating ongoing processes or transient issues.</td>
        </tr>
        <tr>
            <td>Wait Inline Errors (excluding <code>WaitTimeoutError</code>)</td>
            <td>Yes</td>
            <td>Errors from <code>#wait</code> other than <code>WaitTimeoutError</code> signify an available delivery report with errors. In <code>ProduceManyError</code> cases, delivery may be partial; check <code>#dispatched</code> for success and <code>#cause</code> for error origins.</td>
        </tr>
        <tr>
            <td>ProduceMany Errors</td>
            <td>Partially Yes</td>
            <td><code>WaterDrop::Errors::ProduceManyError</code>s are raised during batch dispatches with full queues. Some messages may be sent successfully (see <code>#dispatched</code> for details), while others fail. The <code>#cause</code> method provides the specific error reason.</td>
        </tr>
        <tr>
            <td>Transactional ProduceMany Errors</td>
            <td>Yes</td>
            <td><code>WaterDrop::Errors::ProduceManyError</code>s raised during transactional batch dispatches. If a failure occurs, no messages are sent, and a rollback is performed. The <code>#dispatched</code> method will be empty, as either all messages are successfully enqueued, or none are. The <code>#cause</code> method provides the specific error reason.</td>
        </tr>
        <tr>
            <td>Producer Closed Errors</td>
            <td>Partially Yes</td>
            <td><code>WaterDrop::Errors::ProducerClosedError</code>s raised when a concurrent <code>#close</code> stops a <code>#produce_many_sync</code> or <code>#produce_many_async</code> call. Messages enqueued before the close are in <code>#dispatched</code>. Messages without a handle were not enqueued.</td>
        </tr>
    </tbody>
</table>

## Tracking Deliveries and Errors

Due to WaterDrop's asynchronous nature, we recommend either using a transactional producer with its inline collective error handling and delivery warranties or using the async API and using the `error.occurred` notifications to detect and recognize messages that were not successfully delivered with inline error tracking for issues that would arise before the message had a chance to be enqueued for delivery.

Every event published to `error.occurred` contains a type. Not every non-`librdkafka.dispatch_error` type is merely intermediate or partial: pre-handle inline failures (`message.produce_async`, `message.produce_sync`, `messages.produce_many_async`, `messages.produce_many_sync`) are definitive. The message was never enqueued for delivery. Errors with the `librdkafka.error` type are usually intermediate and worth logging, but not always: check `error.fatal?` on the wrapped error, since some `librdkafka.error` events do carry a fatal condition. Events with the type set to `librdkafka.dispatch_error` will always contain a full delivery report for each enqueued message with exact details on why a message was not delivered.

In general, we recommend following a similar flow to the one below:

### Single Message Dispatch

All the potential errors that will relate to a single dispatched message:

```ruby
begin
  # sync or async
  producer.produce_async(...)
rescue => e
  case e
  when WaterDrop::Errors::InvalidMessageError
    puts "Message is invalid and was not sent"
    raise e
  when WaterDrop::Errors::ProduceError
    puts "Final error instrumented as error.occurred so we don't need to re-raise it"
    puts "WaterDrop has already retried `Rdkafka::RdkafkaError`s due to :queue_full if wait_on_queue_full was enabled, and the wait time did not exceed wait_timeout_on_queue_full. This means we did not get the delivery handle and this dispatch will for sure not reach Kafka"
    puts "If the underlying cause was a Rdkafka::Producer::DeliveryHandle::WaitTimeoutError (for #produce_sync only), the message could still reach Kafka"
  else
    # Any other errors. This should not happen and indicates trouble.
    puts "Something else have happened. Read the error for details"
    puts "This dispatch will not reach Kafka"
    raise e
  end
end
```

```ruby
producer.monitor.subscribe('error.occurred') do |event|
  case event[:type]
  # Every single message that received a handler is either delivered or fails
  when 'librdkafka.dispatch_error'
    puts "Message with label: #{event[:delivery_report].label} failed to be delivered"
    ErrorsTracker.track(event[:error])
  else
    # Track all the others
    ErrorsTracker.track(event[:error])
  end
end
```

### Batch Messages Dispatch

Errors may refer to one of the messages from the batch, and part of the messages might have been dispatched:

```ruby
begin
  # sync or async
  producer.produce_many_async(...)
rescue => e
  case e
  when WaterDrop::Errors::ProduceManyError
    puts "Something went wrong and we need to check messages"
    successful_handles = e.dispatched
    puts "Messages with following labels have handles: #{successful_handles.map(&:label)}"
    puts "Those without handles were for sure not delivered"
    puts "The original cause was: #{e.cause}"
  when WaterDrop::Errors::ProducerClosedError
    puts "The producer was closed mid-batch"
    puts "Messages with following labels have handles: #{e.dispatched.map(&:label)}"
    puts "Those without handles were not enqueued"
  else
    # Any other errors. This should not happen and indicates trouble.
    raise e
  end
end
```

```ruby
producer.monitor.subscribe('error.occurred') do |event|
  case event[:type]
  # Every single message that received a handle is delivered or fails event
  when 'librdkafka.dispatch_error'
    puts "Message with label: #{event[:delivery_report].label} failed to be delivered"
    ErrorsTracker.track(event[:error])
  else
    # Track all the others
    ErrorsTracker.track(event[:error])
  end
end
```

`#flush_sync` and `#flush_async` also raise `ProduceManyError` and `ProducerClosedError`, with the same `#dispatched` meaning. When a flush fails mid-batch, either with `ProduceManyError` or because a concurrent `#close` stops it, WaterDrop puts the messages that were not enqueued back at the front of the buffer that `#buffer` and `#buffer_many` fill (see [Buffering](WaterDrop-Usage#buffering)), in their original order, and re-raises the error. For a non-transactional producer, only the messages after those in `#dispatched` go back to that buffer. For a transactional producer, all messages of the batch go back to it.

## Fatal Error Recovery

WaterDrop provides automatic recovery mechanisms for both idempotent and transactional producers. An idempotent producer can reload on fatal errors. Fatal errors are critical issues that prevent the producer from continuing to operate correctly, such as broker state inconsistencies or internal producer failures. A transactional producer reloads on any librdkafka error that fails a transaction, except the codes in `non_reloadable_errors`. The reload is not limited to fatal errors.

!!! warning "A Reload Purges the Buffer and the librdkafka Queue"

    A reload purges the WaterDrop buffer along with the librdkafka queue. Messages you buffered with `#buffer` or `#buffer_many` but did not flush are lost. This includes buffered messages unrelated to the failed transaction, and messages a failed `#flush_sync` put back into the buffer. The purge emits one `buffer.purged` event, not a per-message event, so that event is the only signal for the dropped buffered messages. If buffered messages must not be lost, flush them before work that may fail. For a transactional producer, setting `reload_on_transaction_fatal_error` to `false` keeps the messages in the buffer, but after a fatal error this producer cannot send them.

### Idempotent Producer Fatal Error Recovery

!!! info "Related: Idempotence Overview"

    For a comprehensive overview of idempotence concepts, configuration, and best practices, see the [Idempotence and Acknowledgements](WaterDrop-Idempotence-and-Acknowledgements) documentation.

For idempotent producers (non-transactional), WaterDrop can automatically reload the producer when fatal errors occur. This feature is **disabled by default** and must be explicitly enabled through configuration.

#### Why Idempotent Producers May Enter Fatal States

Idempotent producers may enter a fatal state when they encounter unrecoverable errors that would violate their core guarantees of message ordering and preventing duplicates. Understanding these scenarios helps in configuring appropriate recovery mechanisms:

**Sequence Desynchronization**

When the producer's internal sequence tracking becomes desynchronized with the broker's expectations, the producer cannot safely continue operations without risking message loss or duplication. This typically occurs due to:

- Kafka cluster disruptions such as major broker failures and restarts
- Partition leader reassignments during maintenance or failover
- Network partitions that cause message retries with inconsistent state

**Producer Metadata Loss**

When the broker cannot locate the producer's metadata (Producer ID and epoch information), it cannot validate whether messages are duplicates or maintain ordering guarantees. This becomes fatal when:

- There are in-flight messages or pending retries that cannot be safely recovered
- Broker loses producer state (for example, UNKNOWN_PRODUCER_ID) due to log truncation, leader changes, or prolonged inactivity, which removes state needed to validate sequence numbers for idempotency

**Message Sequence and Ordering Issues**

During retries, the producer must preserve per-record ordering and sequence numbers to maintain idempotency; fatal errors can occur when the broker detects out-of-order sequences, an unknown producer ID, or a fenced epoch.

**Impact on Applications**

When a fatal error occurs:

- In WaterDrop, subsequent produce API calls will fail with a fatal error until the producer is closed or reloaded.
- If auto-reload is enabled, WaterDrop will reload the producer; otherwise, the application should close and recreate it.
- In-flight messages that cannot be delivered will be dropped and reported as failures.

#### Configuration

```ruby
producer = WaterDrop::Producer.new do |config|
  config.kafka = {
    'bootstrap.servers': 'localhost:9092',
    'enable.idempotence': true
  }

  # Enable automatic reload on idempotent fatal errors
  config.reload_on_idempotent_fatal_error = true
  # Wait 5 seconds (5000ms) before retrying after a fatal error
  config.wait_backoff_on_idempotent_fatal_error = 5_000
  # Maximum 5 reload attempts before giving up
  config.max_attempts_on_idempotent_fatal_error = 5
end
```

**Configuration Options:**

<table>
  <thead>
    <tr>
      <th>Option</th>
      <th>Default</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>reload_on_idempotent_fatal_error</code></td>
      <td><code>false</code></td>
      <td>Enable automatic producer reload on fatal errors for idempotent producers</td>
    </tr>
    <tr>
      <td><code>wait_backoff_on_idempotent_fatal_error</code></td>
      <td><code>5000</code></td>
      <td>Time in milliseconds to wait before retrying after a fatal error</td>
    </tr>
    <tr>
      <td><code>max_attempts_on_idempotent_fatal_error</code></td>
      <td><code>5</code></td>
      <td>Maximum number of reload attempts since the last successful produce</td>
    </tr>
    <tr>
      <td><code>non_reloadable_errors</code></td>
      <td><code>[:fenced]</code></td>
      <td>Error codes that do not start a reload (idempotent and transactional)</td>
    </tr>
  </tbody>
</table>

### Transactional Producer Fatal Error Recovery

For transactional producers, the reload is **enabled by default** with more aggressive retry settings, as transactions require higher reliability guarantees. It runs on any librdkafka error that fails a transaction, not only on fatal ones. Error codes listed in `non_reloadable_errors` (`fenced` by default) do not start a reload.

```ruby
producer = WaterDrop::Producer.new do |config|
  config.kafka = {
    'bootstrap.servers': 'localhost:9092',
    'transactional.id': 'my-transactional-producer'
  }

  # Customize transactional fatal error recovery (optional)
  config.reload_on_transaction_fatal_error = true
  # Wait 1 second (1000ms) before continuing after a reload
  config.wait_backoff_on_transaction_fatal_error = 1_000
  # Maximum 10 reload attempts before giving up
  config.max_attempts_on_transaction_fatal_error = 10
end
```

**Configuration Options:**

<table>
  <thead>
    <tr>
      <th>Option</th>
      <th>Default</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>reload_on_transaction_fatal_error</code></td>
      <td><code>true</code></td>
      <td>Reload the producer when a librdkafka error fails a transaction, except for the codes in <code>non_reloadable_errors</code></td>
    </tr>
    <tr>
      <td><code>wait_backoff_on_transaction_fatal_error</code></td>
      <td><code>1000</code></td>
      <td>Time in milliseconds to wait before continuing after a transaction reload</td>
    </tr>
    <tr>
      <td><code>max_attempts_on_transaction_fatal_error</code></td>
      <td><code>10</code></td>
      <td>Maximum number of reload attempts since the last committed transaction</td>
    </tr>
    <tr>
      <td><code>non_reloadable_errors</code></td>
      <td><code>[:fenced]</code></td>
      <td>Error codes that do not start a reload (idempotent and transactional)</td>
    </tr>
  </tbody>
</table>

### How Fatal Error Recovery Works

When an error occurs during a produce or a transaction:

1. **Error Detection**: WaterDrop detects an error that can start a reload. For an idempotent producer this is a fatal error. For a transactional producer it is any librdkafka error that fails a transaction. The codes in `non_reloadable_errors` do not start a reload for either producer type.

1. **Reload Decision**: If the reload feature is enabled and the maximum number of attempts has not been exceeded, WaterDrop starts a producer reload.

1. **Producer Reload**: The underlying librdkafka producer client is completely reloaded, clearing any internal state that may have caused the error.

1. **Backoff Period**: WaterDrop waits for the configured backoff period.

1. **Retry or Raise**: An idempotent producer retries the operation with the newly reloaded producer. A transactional producer re-raises the error to the caller instead, so the failed transaction is not retried.

1. **Attempt Tracking**: WaterDrop counts the reload attempts since the last successful produce (idempotent producers) or the last committed transaction (transactional producers). When the count reaches the maximum, WaterDrop raises the error to the application and does not reload again. A successful produce or commit resets the count, so this limit does not stop a loop in which each reload is followed by a success, for example two transactional producers that fence each other. See [Transactions](WaterDrop-Transactions#timeouts).

### Monitoring Fatal Error Recovery

Fatal error recovery events are instrumented and can be monitored through WaterDrop's instrumentation system:

```ruby
# Monitor producer reload events (for both idempotent and transactional)
producer.monitor.subscribe('producer.reloaded') do |event|
  puts "Producer #{event[:producer_id]} reloaded on attempt #{event[:attempt]}"
end

# Monitor idempotent fatal errors
producer.monitor.subscribe('error.occurred') do |event|
  if event[:type] == 'librdkafka.idempotent_fatal_error'
    puts "Idempotent fatal error occurred on attempt #{event[:attempt]}"
    puts "Error: #{event[:error]}"
  end
end
```

## Summary

WaterDrop produces messages through three APIs, and error handling depends on the produce API you call. Each API needs a different approach to deliver messages reliably or retry them. WaterDrop provides detailed error information, so you can understand the context and cause of a failure and recover from it. Use [WaterDrop's Labeling capabilities](WaterDrop-Labeling) alongside monitoring errors and tracking delivery reports. A label identifies a message you produce, so you can match a delivery result back to it.
