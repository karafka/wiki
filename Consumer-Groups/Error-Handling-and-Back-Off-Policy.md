Karafka's behavior upon errors is pretty predictable. There are three stages in which the Karafka server can be:

- Initialization
- Runtime
- Shutdown

Depending on the state, Karafka behaves differently upon encountering exceptions.

## Initialization

Any error that occurs during the `initialization` phase of the `karafka server` will crash it immediately. This also includes critical configuration errors:

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    # Client id must always be present
    config.client_id = nil
  end
end
```

```shell
bundle exec karafka server
bundler: failed to load command: karafka
Karafka::Errors::InvalidConfiguration: {:client_id=>["must be filled"]}
```

If a situation like that occurs, Karafka will exit with exit code **1**.

## Runtime

Karafka has a couple of isolation layers that prevent it from being affected by **any** errors or exceptions from the application code.

In any case, as long as system resources (like memory) are available, the Karafka process will **never** crash upon application errors. Also, threads for particular consumer groups and workers are isolated, so as long as you do not do any cross-consumer group work, they will not impact each other in any way.

When processing messages from a Kafka topic, your code may raise any exception. Karafka's rescue containment is broader than `StandardError` - it catches `Exception`, so `ScriptError` and `SystemStackError` subclasses go through the same retry flow described below rather than escaping unhandled. The cause is typically because of one of the following reasons:

- Your business logic does not behave as you think it should.
- The message being processed is somehow malformed or is in an invalid format.
- You are using external resources such as a database or a network API that are temporarily unavailable.

If your application code does not catch and handle the exception, it propagates to the framework. Karafka stops processing messages from this topic partition, backs off, and waits for at least the time defined by the `config.pause.timeout` setting ([Actual Retry Delay](#actual-retry-delay) explains why the wait is often longer). This allows the consumer to continue processing messages from other partitions that may not be impacted by the problem while still making sure not to drop the original message. When the wait ends, Karafka **retries**, processing the same message again. Single Kafka topic partition messages must be processed in order. That is why Karafka **never** skips any messages.

### Actual Retry Delay

Karafka resumes paused partitions once per listener loop, before it polls, and that poll can wait up to `max_wait_time` for messages. A pause that ends during a poll is resumed only in the next loop, so the real gap between retries is often longer than `config.pause.timeout`:

- When `config.pause.timeout` is shorter than `max_wait_time` and the subscription group has no other messages to fetch, the retry runs no sooner than `max_wait_time` after the previous attempt. With the default `max_wait_time` of 1000 ms and a 200 ms pause, the gap is about 2 seconds.
- When `max_wait_time` is lower than `config.pause.timeout`, the gaps follow the pause. Retries do not get arbitrarily fast: the fetch after resuming adds its own delay, about 500 ms with the default `fetch.wait.max.ms`. See [Latency and Throughput](Infrastructure-Latency-and-Throughput) for the trade-offs of a low `max_wait_time`.

The `consumer.consuming.pause` event and the `Retrying of <Consumer> after <timeout> ms` log line report the configured pause, not the real delay.

### Critical Errors

A distinct category of errors, **critical errors**, is treated differently from the retry flow above. By default this list is `[SystemExit, SignalException, NoMemoryError]`, configurable via `config.internal.processing.critical_errors`.

Critical errors indicate that the process integrity itself may be compromised, so instead of retrying and eventually dispatching to a DLQ like other errors, Karafka:

- Records the failure and keeps the partition paused (the retry pause protects the partition during the shutdown window)
- Never dispatches the message to a DLQ, even after `max_retries` is reached
- Triggers a graceful shutdown via the auto-subscribed `Instrumentation::CriticalErrorsListener`

The failed batch is redelivered after the process restarts, once the shutdown completes.

### Retryable Methods

Understand how Karafka handles retries for different methods in the context of error handling and retries. This understanding is essential for effectively managing error scenarios in your Karafka applications. The framework's behavior varies depending on the method invoked:

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Retryable</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>#consume</code></td>
      <td>Yes</td>
      <td>Retries occur as Karafka implements a back-off policy for this method, suitable for handling transient issues in message processing.</td>
    </tr>
    <tr>
      <td><code>#revoked</code></td>
      <td>No</td>
      <td>No retries, as this method is called when a partition is lost due to reassignment. Retrying in this context is not logical.</td>
    </tr>
    <tr>
      <td><code>#shutdown</code></td>
      <td>No</td>
      <td>Retries are not applicable, as this method indicates the stopping of the process. Retrying during shutdown does not align with its purpose.</td>
    </tr>
    <tr>
      <td><code>#tick</code> (Pro)</td>
      <td>No</td>
      <td>Available via Karafka Pro's Periodic Jobs; not invoked on OSS consumers. Since this method is invoked frequently, retries are unnecessary and could lead to inefficiencies and redundancy.</td>
    </tr>
    <tr>
      <td><code>#eofed</code></td>
      <td>No</td>
      <td>This method is triggered when the end of a partition is reached. Since it is a normal part of processing when a partition is fully read, retries are unnecessary and not applicable.</td>
    </tr>
    <tr>
      <td><code>#wrap</code></td>
      <td>No</td>
      <td>Wraps the entire consumption lifecycle, including framework-level operations and user-defined logic. Must <strong>always</strong> call <code>yield</code> to ensure that all processing, synchronization, and cleanup actions are executed, even in error scenarios.</td>
    </tr>
  </tbody>
</table>

Crashes or exceptions in all these methods, including `#consume`, `#revoked`, `#shutdown`, `#tick` and `#eofed`, are reported through Karafka's error notifications system. However, only errors occurring in the `#consume` method are considered retryable.

Errors in the other methods (`#revoked`, `#shutdown`, `#tick` and `#eofed`) are not subject to retries. They are reported for logging and monitoring purposes, but aside from this notification, they do not disrupt or halt the ongoing processing of messages. This distinction is crucial for understanding how Karafka manages its resilience and stability in the face of errors.

### Altering the Consumer Behavior upon Reprocessing

The Karafka consumer `#retrying?` method is designed to detect whether we are in retry mode after an error has occurred. This method can be helpful in a variety of use cases where you need to alter the behavior of your application when a message is being retried. For example, you might want to send an alert or notification when a message is being retried, or you might want to branch out and perform a different action based on the fact that the message is being retried. By detecting whether a message is being retried or not, you can gain better control over your application's behavior and make sure that it is able to handle errors in a way that is appropriate for your specific use case.

```ruby
class EventsConsumer < ApplicationConsumer
  def consume
    messages.each do |message|
      if retrying?
        puts 'We operate after an error'
        puts message.payload
      else
        puts message.payload
      end
    end
  end
end
```

!!! note "Retried Batches May Contain Different Messages"

    `#retrying?` indicates that an error occurred previously, but you may receive fewer or more messages and previously.

In addition to detecting retry scenarios with `#retrying?`, Karafka provides the `#attempt` method for more nuanced control. This method indicates the current attempt, offering opportunities for specific actions or alerts based on the number of retries. This advanced functionality allows tailored behavior adjustments during message processing retries, enhancing error-handling strategies.

```ruby
class EventsConsumer < ApplicationConsumer
  def consume
    # Just move on if not possible to fix error after 10 attempts
    # This is just an example, you probably want a more sophisticated flow
    if attempt > 10
      messages.each do |message|
        begin
          Processor.call(message)
        rescue
          nil
        end
      end
    else
      # Do not silence errors so there is a retry
      messages.each do |message|
        Processor.call(message)
      end
    end
  end
end
```

### Error Tracking

Karafka, in the runtime stage, publishes sync and async errors (any that would occur in background threads) to the monitor on an `error.occurred` channel. This allows you to connect any type of error logging or instrumentation by yourself:

```ruby
Karafka.monitor.subscribe 'error.occurred' do |event|
  type = event[:type]
  error = event[:error]
  details = (error.backtrace || []).join("\n")

  puts "Oh no! An error: #{error} of type: #{type} occurred!"
  puts details
end
```

### Offset Commit Errors

Karafka reports failed offset commits, sync and async, on `error.occurred`. Commit results that Karafka handles itself, such as `no_offset` or a commit after the assignment was lost, are not reported.

<table>
  <tr>
    <th>Type</th>
    <th>When</th>
  </tr>
  <tr>
    <td><code>connection.client.commit_offsets.error</code></td>
    <td>An offset commit failed. <code>:error</code> holds the commit error and <code>:tpl</code> holds the offsets of that commit.</td>
  </tr>
  <tr>
    <td><code>callbacks.offset_commit.error</code></td>
    <td>An error was raised while Karafka processed a commit result, including an error raised in your <code>client.offsets.committed</code> subscriber. <code>:tpl</code> can be <code>nil</code>.</td>
  </tr>
</table>

Both payloads also include `:subscription_group_id`, `:consumer_group_id`, `:group_id` and `:client_id`. To track successful commits, see [Tracking Offset Commits](Infrastructure-Monitoring-and-Logging#tracking-offset-commits).

### Rebalance and Token Refresh Errors

Karafka reports errors raised by your subscribers of rebalance and token refresh events on `error.occurred`.

<table>
  <tr>
    <th>Type</th>
    <th>When</th>
  </tr>
  <tr>
    <td><code>callbacks.rebalance.partitions_assign.error</code></td>
    <td>A subscriber of the <code>rebalance.partitions_assign</code> event raised.</td>
  </tr>
  <tr>
    <td><code>callbacks.rebalance.partitions_assigned.error</code></td>
    <td>A subscriber of the <code>rebalance.partitions_assigned</code> event raised.</td>
  </tr>
  <tr>
    <td><code>callbacks.rebalance.partitions_revoke.error</code></td>
    <td>A subscriber of the <code>rebalance.partitions_revoke</code> event raised.</td>
  </tr>
  <tr>
    <td><code>callbacks.rebalance.partitions_revoked.error</code></td>
    <td>A subscriber of the <code>rebalance.partitions_revoked</code> event raised.</td>
  </tr>
  <tr>
    <td><code>callbacks.oauthbearer_token_refresh.error</code></td>
    <td>A subscriber of the <code>oauthbearer.token_refresh</code> event raised, including <code>config.oauth.token_provider_listener</code>.</td>
  </tr>
</table>

A subscriber that raises does not stop Karafka's own rebalance handling: revocation tracking, buffer cleanup and consumer `#revoked` execution run regardless.

A rebalance error payload carries `:subscription_group_id`, `:consumer_group_id`, `:group_id` and `:client_id`, but no `:tpl`. The token refresh error payload carries none of these. For how Karafka and WaterDrop handle a raising token refresh subscriber, see [Custom OAuth Token Providers](Infrastructure-Deployment#custom-oauth-token-providers).

### Dead Letter Queue

Karafka provides out-of-the-box Dead Letter Queue pattern implementation that can be used to move failing messages to a separate topic.

You can read about it [here](Consumer-Groups-Dead-Letter-Queue).

### Finding the Failing Message

Whenever a `consumer.consume.error` error occurs, Karafka will publish the `seek_offset` alongside other things. It contains the offset of the first uncommitted message in the `messages` batch.

```ruby
Karafka.monitor.subscribe 'error.occurred' do |event|
  type = event[:type]
  error = event[:error]

  # Skip any other error types
  next unless type == 'consumer.consume.error'

  messages = event[:caller].messages
  seek_offset = event[:seek_offset]

  failing_message = messages.find { |message| message.offset == seek_offset }

  puts "We have failed while processing message with offset: #{failing_message.offset}"
end
```

!!! note "Batch Errors May Not Pinpoint the Message"

    When doing batch operations, this message may not be the exact cause of the processing error.

### Exponential Backoff

Karafka is configured with `config.pause.with_exponential_backoff` enabled (`true`) by default. This configuration doubles the timeout period after each pause until a message from the partition is processed successfully. To prevent the timeout from extending indefinitely, `config.pause.max_timeout` can be set to your preferred maximum duration. By default, this maximum timeout is set to 30 seconds.

Each backoff step is subject to the same [retry delay limits](#actual-retry-delay): when the subscription group has no other messages to fetch, the retry after a step shorter than `max_wait_time` runs no sooner than `max_wait_time` after the previous attempt.

Regardless of the error's nature, the Monitoring and Logging feature can track any issues encountered during operation.

A monitoring and logging layer is strongly recommended to ensure prompt notification of errors that arise while processing Kafka messages.

### Pause Offset Selection

Karafka keeps track of the last committed offset alongside Kafka when you mark a message as consumed. This means that after the pause, Karafka will start back from the failed message, not from the first message from the batch. This approach severely reduces the number of messages that must be reprocessed upon errors.

<p align="center">
  <img src="https://karafka.io/assets/misc/charts/on_errors_behaviour.svg" />
</p>

!!! note "Virtual Partitions Behave Differently on Errors"

    This behavior is different in the case of Virtual Partitions. Refer to [this Wiki section](Pro-Consumer-Groups-Virtual-Partitions#behavior-on-errors) for more details.

### Offset Management Errors

Karafka supports immediate error raising for offset-related issues when `auto.offset.reset` is set to `error`. This configuration provides strict control over consumer behavior when encountering missing or invalid offsets, preventing reprocessing or skipping messages.

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    config.kafka = {
      'bootstrap.servers': '127.0.0.1:9092',
      # Raise errors immediately on offset issues
      'auto.offset.reset': 'error'
    }
  end
end
```

With this configuration:

- **Missing Offsets**: When a consumer attempts to read from a partition with no committed offset, Karafka will immediately raise an error instead of automatically resetting to the earliest/latest
- **Out-of-Range Offsets**: If the requested offset is no longer available (due to log retention), an error will be raised immediately

This setting is particularly useful for:

- **Strict Data Processing**: When you need a guarantee that no messages are skipped due to automatic offset resets
- **Audit Requirements**: Applications requiring a complete processing history without automatic recovery
- **Debugging**: Identifying offset-related issues in consumer group management

!!! note "Alternative Offset Reset Strategies"

    For less strict requirements, you can use:

    - `'earliest'` or `'beginning'`: Reset to the oldest available message
    - `'latest'` or `'end'`: Reset to the newest available message

    These alternatives provide automatic recovery but may result in message skipping or reprocessing.

## Shutdown

Karafka will wait for `shutdown_timeout` milliseconds before forcefully stopping in case of errors or problems during the shutdown process. `shutdown_timeout` defaults to 60 seconds and must be a positive Integer - it cannot be unset or made to wait indefinitely.

Setting this value high enough is highly recommended so that Karafka will not stop itself in the middle of some non-transactional partially finished operations.

## Internal Framework Errors

Karafka handles framework and Kafka-related errors on several layers, ensuring reliable message processing. Most errors are either recovered automatically or retried based on predefined strategies.

### Error Recovery and Retry Mechanisms

Karafka employs multiple layers of error handling to manage issues:

- **Framework-Level Recovery**: Errors related to Karafka's internal operations are handled within the framework. This includes automatic retries and recovery procedures to maintain the stability of the message processing flow.
- **Kafka-Related Errors**: Issues originating from Kafka, such as connectivity problems or message fetching errors, are managed through retries and connection resets. Karafka ensures that these errors do not disrupt the overall processing pipeline.

### Final Recovery Strategy

In cases of unexpected errors within the listeners' loops, Karafka applies a final recovery strategy. This strategy involves resetting the client connection and restarting all associated resources. While this mechanism ensures continued operation, it is considered the last layer of defense.

!!! warning "User Responsibility for Listener Errors"

    Users should **not** rely on the final recovery strategy as a primary error-handling method. Any errors originating from listeners should be deeply investigated and resolved to prevent recurring issues. Proper error management at the listener level is crucial for maintaining the efficiency and reliability of your Karafka application.

## See Also

- [Dead Letter Queue](Consumer-Groups-Dead-Letter-Queue) - Handling messages that consistently fail processing
- [Enhanced Dead Letter Queue](Pro-Consumer-Groups-Enhanced-Dead-Letter-Queue) - Advanced DLQ with ordering preservation
- [Granular Backoffs](Pro-Consumer-Groups-Granular-Backoffs) - Fine-tuned exponential backoff strategies
- [Virtual Partitions](Pro-Consumer-Groups-Virtual-Partitions) - Understanding error handling in parallel processing
