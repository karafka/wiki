# WaterDrop Configuration

WaterDrop is a complex tool that contains multiple configuration options. To keep everything organized, all the configuration options were divided into two groups:

- WaterDrop options - options directly related to WaterDrop and its components
- Kafka driver options - options related to `librdkafka`

To apply all those configuration options, you need to create a producer instance and use the ```#setup``` method:

```ruby
producer = WaterDrop::Producer.new

producer.setup do |config|
  config.deliver = true
  config.kafka = {
    'bootstrap.servers': 'localhost:9092',
    'request.required.acks': 1
  }
end
```

or you can do the same while initializing the producer:

```ruby
producer = WaterDrop::Producer.new do |config|
  config.deliver = true
  config.kafka = {
    'bootstrap.servers': 'localhost:9092',
    'request.required.acks': 1
  }
end
```

## WaterDrop configuration options

Some of the options are:

<table>
  <thead>
    <tr>
      <th>Option</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>id</code></td>
      <td>ID of the producer for instrumentation and logging</td>
    </tr>
    <tr>
      <td><code>logger</code></td>
      <td>Logger to use</td>
    </tr>
    <tr>
      <td><code>client_class</code></td>
      <td>Client class for creating the underlying client used to produce messages</td>
    </tr>
    <tr>
      <td><code>deliver</code></td>
      <td>Whether to send messages to Kafka or only fake the delivery</td>
    </tr>
    <tr>
      <td><code>max_wait_timeout</code></td>
      <td>Waits that long for the delivery report or raises an error</td>
    </tr>
    <tr>
      <td><code>wait_on_queue_full</code></td>
      <td>Whether to wait on a full queue or raise an error</td>
    </tr>
    <tr>
      <td><code>wait_backoff_on_queue_full</code></td>
      <td>Waits that long before a retry when the queue is full</td>
    </tr>
    <tr>
      <td><code>wait_timeout_on_queue_full</code></td>
      <td>Total wait time on a full queue before the error is raised</td>
    </tr>
    <tr>
      <td><code>wait_backoff_on_transaction_command</code></td>
      <td>How long to wait before retrying a retryable transaction related error</td>
    </tr>
    <tr>
      <td><code>max_attempts_on_transaction_command</code></td>
      <td>How many times to retry a retryable transaction related error before giving up</td>
    </tr>
    <tr>
      <td><code>reload_on_idempotent_fatal_error</code></td>
      <td>Automatically reload producer after fatal errors on idempotent producers</td>
    </tr>
    <tr>
      <td><code>wait_backoff_on_idempotent_fatal_error</code></td>
      <td>Time to wait (ms) before retrying after an idempotent fatal error reload</td>
    </tr>
    <tr>
      <td><code>max_attempts_on_idempotent_fatal_error</code></td>
      <td>Maximum number of reload attempts for idempotent fatal errors</td>
    </tr>
    <tr>
      <td><code>reload_on_transaction_fatal_error</code></td>
      <td>Automatically reload producer after fatal errors in transactions</td>
    </tr>
    <tr>
      <td><code>wait_backoff_on_transaction_fatal_error</code></td>
      <td>Time to wait (ms) before continuing after a transactional fatal error reload</td>
    </tr>
    <tr>
      <td><code>max_attempts_on_transaction_fatal_error</code></td>
      <td>Maximum number of reload attempts for transactional fatal errors</td>
    </tr>
    <tr>
      <td><code>non_reloadable_errors</code></td>
      <td>Fatal error codes that do not start a reload (idempotent and transactional)</td>
    </tr>
    <tr>
      <td><code>wait_timeout_on_transaction_abort</code></td>
      <td>Max time to wait (ms) for the first delivery before aborting a transaction</td>
    </tr>
    <tr>
      <td><code>instrument_on_wait_queue_full</code></td>
      <td>Whether to instrument when <code>queue_full</code> occurs</td>
    </tr>
    <tr>
      <td><code>partition_count_cache_ttl_ms</code></td>
      <td>Process-wide <a href="/docs/WaterDrop-Usage/#partition-key">partition count cache</a> TTL (ms); <code>nil</code> (default) keeps the karafka-rdkafka value</td>
    </tr>
    <tr>
      <td><code>statistics_decorator</code></td>
      <td>Custom decorator for controlling which statistics keys get <code>_d</code>/<code>_fd</code> deltas</td>
    </tr>
  </tbody>
</table>

The full list of the root configuration options is available [here](https://github.com/karafka/waterdrop/blob/master/lib/waterdrop/config.rb#L25).

## Kafka configuration options

You can create producers with different `kafka` settings. Full list of the Kafka configuration options is available [here](Librdkafka-Configuration).

## Idempotence

When idempotence is enabled, the producer will ensure that messages are successfully produced exactly once and in the original production order.

To enable idempotence, you need to set the `enable.idempotence` kafka scope setting to `true`:

```ruby
WaterDrop::Producer.new do |config|
  config.deliver = true
  config.kafka = {
    'bootstrap.servers': 'localhost:9092',
    'enable.idempotence': true
  }
end
```

The following Kafka configuration properties are adjusted automatically (if not modified by the user) when idempotence is enabled:

- `max.in.flight.requests.per.connection` set to `5`
- `retries` set to `2147483647`
- `acks` set to `all`

The idempotent producer ensures that messages are always delivered in the correct order and without duplicates. In other words, when an idempotent producer sends a message, the messaging system ensures that the message is only delivered once to the message broker and subsequently to the consumers, even if the producer tries to send the message multiple times.

You can read more about idempotence and acknowledgements settings [here](WaterDrop-Idempotence-and-Acknowledgements).

### Fatal Error Recovery for Idempotent Producers

When working with idempotent producers, certain fatal errors may occur that prevent the producer from continuing to operate correctly. WaterDrop provides automatic recovery mechanisms to reload the producer when such errors occur.

By default, idempotent fatal error recovery is **disabled**. You can enable it by setting the `reload_on_idempotent_fatal_error` configuration option:

```ruby
WaterDrop::Producer.new do |config|
  config.deliver = true
  config.kafka = {
    'bootstrap.servers': 'localhost:9092',
    'enable.idempotence': true
  }

  # Enable automatic reload on idempotent fatal errors
  config.reload_on_idempotent_fatal_error = true
  # Wait 10 seconds before retrying after a fatal error
  config.wait_backoff_on_idempotent_fatal_error = 10_000
  # Maximum 3 reload attempts before giving up
  config.max_attempts_on_idempotent_fatal_error = 3
end
```

When enabled, WaterDrop will:

1. Detect fatal errors that prevent the idempotent producer from continuing
1. Automatically reload the underlying librdkafka producer client
1. Wait for the configured backoff period before retrying the operation
1. Track reload attempts to prevent infinite loops

The reload mechanism helps ensure that transient fatal errors do not permanently disable your producer, improving the overall resilience of your application.

!!! warning "Producer Client Reload Impact"

    Fatal error recovery involves reloading the entire producer client, which may result in a brief interruption of message production. Any messages in the internal buffer that were not yet delivered may be lost unless they are part of a transaction. However, the producer will always emit notification events for messages that are dropped during reload, and the Labeling API can be used to track and identify which messages were not delivered. Ensure your application can tolerate this behavior before enabling this feature.

!!! note "Transactional Producer Support"

    For transactional producers, similar configuration options are available with different defaults. See the [Transactional Producer documentation](WaterDrop-Transactions) for more details.

## Polling Configuration

WaterDrop supports two polling modes that control how librdkafka delivery callbacks are processed: `:fd` (default) and `:thread`.

### FD Mode (Default)

FD mode uses OS-level pipes and `IO.select` multiplexing to monitor all producers from a single Ruby thread, avoiding GVL contention. This approach provides **39-54% higher throughput** compared to thread mode, making it ideal for high-performance applications or environments with many producers.

No additional configuration is required to use FD mode, as it is the default.

### Thread Mode

In thread mode, each producer spawns a dedicated background Ruby thread that continuously calls `rd_kafka_poll` in a loop.

To use thread mode:

```ruby
producer = WaterDrop::Producer.new do |config|
  config.deliver = true
  config.kafka = {
    'bootstrap.servers': 'localhost:9092'
  }

  config.polling.mode = :thread
end
```

### Polling Configuration Options

The following options are available under the `config.polling` namespace:

| Option                              | Description                                                                                                                                                  | Default |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------- |
| `polling.mode`                      | Polling mode to use: `:fd` (`IO.select` multiplexing) or `:thread` (dedicated thread per producer)                                                           | `:fd`   |
| `polling.fd.max_time`               | Maximum time in milliseconds spent polling a single producer per cycle in FD mode                                                                            | `100`   |
| `polling.fd.periodic_poll_interval` | Maximum time in milliseconds an idle producer can go without being polled in FD mode, so its OAuth token refresh and statistics callbacks still fire on time | `1000`  |
| `polling.poller`                    | Custom `WaterDrop::Polling::Poller` instance for callback isolation                                                                                          | `nil`   |

### Global Poller Configuration

The poller that runs FD-mode producers has its own settings. They are global: they apply to all FD-mode producers, also those with a [dedicated poller](#dedicated-poller). Set them with `WaterDrop::Polling::Config.setup`, not inside the producer configuration:

```ruby
WaterDrop::Polling::Config.setup do |config|
  config.thread_priority = -1
  config.poll_timeout = 500
end
```

Run this setup before you create the first FD-mode producer. A later change does not affect the thread priority or poll timeout of a poller that already runs.

<table>
  <thead>
    <tr>
      <th>Option</th>
      <th>Description</th>
      <th>Default</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>thread_priority</code></td>
      <td>Ruby thread priority of the poller thread. An integer from <code>-3</code> to <code>3</code>; a higher value gives a higher priority.</td>
      <td><code>0</code></td>
    </tr>
    <tr>
      <td><code>poll_timeout</code></td>
      <td>Timeout in milliseconds of the <code>IO.select</code> wait. It sets how often the poller wakes up when no FD events occur. A lower value makes OAuth token refresh and statistics callbacks more responsive but uses more CPU.</td>
      <td><code>1000</code></td>
    </tr>
    <tr>
      <td><code>backoff_min</code></td>
      <td>Time in milliseconds the poller waits after the first error in its polling loop before it polls again. Each next consecutive error doubles the wait, up to <code>backoff_max</code>. After a poll that completes, the next error waits <code>backoff_min</code> again.</td>
      <td><code>100</code></td>
    </tr>
    <tr>
      <td><code>backoff_max</code></td>
      <td>Upper limit in milliseconds of the wait after consecutive errors in the polling loop. It must be greater than or equal to <code>backoff_min</code>.</td>
      <td><code>30000</code></td>
    </tr>
  </tbody>
</table>

All four values must be integers, and `poll_timeout`, `backoff_min` and `backoff_max` must be `1` or more. An invalid value makes `WaterDrop::Polling::Config.setup` raise `WaterDrop::Errors::ConfigurationInvalidError`.

### Priority Differentiation

In FD mode, you can use `polling.fd.max_time` to differentiate polling priority between producers. Producers with a higher `max_time` value will receive more polling time per cycle:

```ruby
# High-priority producer: more time per polling cycle
high_priority = WaterDrop::Producer.new do |config|
  config.kafka = { 'bootstrap.servers': 'localhost:9092' }
  config.polling.fd.max_time = 200
end

# Low-priority producer: less time per polling cycle
low_priority = WaterDrop::Producer.new do |config|
  config.kafka = { 'bootstrap.servers': 'localhost:9092' }
  config.polling.fd.max_time = 50
end
```

### Dedicated Poller

By default, all FD-mode producers share a single global poller thread. If you need callback isolation between groups of producers, you can assign a dedicated poller:

```ruby
dedicated_poller = WaterDrop::Polling::Poller.new

producer = WaterDrop::Producer.new do |config|
  config.kafka = { 'bootstrap.servers': 'localhost:9092' }
  config.polling.poller = dedicated_poller
end
```

### FD Mode Caveats

When using FD mode, keep in mind:

- **Callbacks execute on the poller thread.** Avoid performing blocking or expensive operations inside delivery callbacks, as they will delay polling of other producers sharing the same poller.
- **Closing a producer from within its own callbacks is safe.** If you call `#close` from inside a delivery callback (e.g. `message.acknowledged` or `error.occurred`), WaterDrop detects it is running on the poller thread and delegates the close to a background thread instead, avoiding a deadlock.
- **Slow callbacks can starve other producers.** If one producer's callbacks take a long time, other producers on the same poller will not be polled until those callbacks complete.

### Queue Size

WaterDrop provides the `#queue_size` method (also aliased as `#queue_length`) on the producer instance. It returns the number of messages currently pending in the librdkafka internal queue, waiting to be delivered to the broker.

```ruby
producer = WaterDrop::Producer.new do |config|
  config.deliver = true
  config.kafka = { 'bootstrap.servers': 'localhost:9092' }
end

producer.produce_async(topic: 'events', payload: 'hello')

# Returns the number of messages waiting for delivery
producer.queue_size
```

This is useful for monitoring backpressure, implementing custom flow control, or building health checks around producer readiness.

## Compression

WaterDrop supports following compression types:

- `gzip`
- `zstd`
- `lz4`
- `snappy`

To use compression, set `kafka` scope `compression.codec` setting. You can also optionally indicate the `compression.level`:

```ruby
producer = WaterDrop::Producer.new

producer.setup do |config|
  config.kafka = {
    'bootstrap.servers': 'localhost:9092',
    'compression.codec': 'gzip',
    'compression.level': 6
  }
end
```

To use `zstd`, you need to install `libzstd-dev`:

```shell
apt-get install -y libzstd-dev
```

## Message Size Validation

When working with WaterDrop, it is essential to know the various checks and validations to ensure the integrity and feasibility of producing messages. This section explains the message size validation process in WaterDrop, librdkafka, and Kafka.

There are three primary parameters to consider:

1. **WaterDrop `max_payload_size`**: this value checks only the payload size during client-side message validation.

1. **librdkafka `message.max.bytes`**: This is a configuration value determining the maximum size of a message. Maximum Kafka protocol request message size. Due to differing framing overhead between protocol versions, the producer cannot reliably enforce a strict max message limit at production time and may exceed the maximum size by one message in protocol `ProduceRequests`. The broker will enforce the topic's `max.message.bytes` limit automatically.

1. **Broker max.message.bytes**: is a broker-level configuration in Apache Kafka that determines the maximum size of a message the broker will accept. If a producer attempts to send a message larger than this specified size, the broker will reject it.

### Validation Flow

1. **WaterDrop Client-Side Validation**:

    - Before a message reaches librdkafka, WaterDrop checks the `max_payload_size` to ensure the message payload is within permissible limits.

    - This validation only concerns the payload and not additional elements like metadata, headers, and key.

1. **librdkafka Validation**:

    - librdkafka, before publishing, validates the **uncompressed** size of the message.

    - This check ensures that the message size adheres to configured standards even before compression.

1. **Broker-Side Validation**:

    - After the message is dispatched, the broker then validates the **compressed** size.

    - The distinction between compressed and uncompressed size is essential because of the potential compression ratios achievable with different compression algorithms.

Below you can find examples where each of the validations layers fails:

1. WaterDrop raising the `WaterDrop::Errors::MessageInvalidError` because of the payload being too big (1MB):

    ```ruby
    # Topic limit 1MB
    # Payload too big
    producer.produce_async(topic: 'test', payload: '1' * 1024 * 1024)
    # {payload: "is more than `max_payload_size` config value"}
    ```

1. librdkafka raising an error because of the message being too large:

    ```ruby
    # Topic limit 1MB
    # Small payload
    # Large headers
    # message.max.bytes: 10 000
    Karafka.producer.produce_sync(
      topic: 'test',
      payload: '1',
      key: '1',
      headers: { rand.to_s => '1' * 1024 * 1024 }
    )

    # Error occurred: #<Rdkafka::RdkafkaError: Broker:
    #     Message size too large (msg_size_too_large)> - message.produce_sync
    # `rescue in produce_async': #<Rdkafka::RdkafkaError:
    #     Broker: Message size too large (msg_size_too_large)> (WaterDrop::Errors::ProduceError)
    ```

1. librdkafka raising an error received from the broker

    ```ruby
    # Topic limit 1MB
    # Small payload
    # Large headers
    # message.max.bytes: 10MB

    Karafka.producer.produce_sync(
      topic: 'test',
      payload: '1',
      key: '1',
      headers: { rand.to_s => '1' * 1024 * 1024 * 10 }
    )

    # Error occurred: #<Rdkafka::RdkafkaError: Broker:
    #     Message size too large (msg_size_too_large)> - message.produce_sync
    # `rescue in produce_async': #<Rdkafka::RdkafkaError:
    #     Broker: Message size too large (msg_size_too_large)> (WaterDrop::Errors::ProduceError)
    ```

!!! note "`msg_size_too_large` Has Two Indistinguishable Causes"

    The `msg_size_too_large error` can arise from:

    - Local Validation by librdkafka: Before reaching the Kafka broker, if a message size exceeds the library's limit.

    - Kafka Broker Rejection: If the broker finds the message too big based on its configuration.

    Both scenarios produce the same `msg_size_too_large` error code, making them indistinguishable in code.

    When addressing this error, check message size settings in both librdkafka and the Kafka broker.

### Adjusting Validation Parameters

1. **Disabling max_payload_size**:

    - If you do not use dummy or buffered clients for testing, it is possible to turn off `max_payload_size`.

    - This can be done by setting it to a high value and bypassing this validation step.

    - However, librdkafka will still validate the uncompressed size of the entire message, including headers, metadata, and key.

1. **Interpreting Validation Errors**:

    - A discrepancy between `max_payload_size` and `message.max.bytes` may arise due to the additional size from metadata, headers, and keys.

    - Hence, it is possible to bypass WaterDrop's validation but fail on librdkafka's end.

### Conclusion

Understanding the nuances of message size validation is crucial to ensure smooth message production. While it may seem complex at first, being mindful of the distinctions between uncompressed and compressed sizes and client-side and broker-side validations can prevent potential pitfalls and disruptions in your Kafka workflows.

## See Also

- [WaterDrop Getting Started](WaterDrop-Getting-Started) - Quick start guide for WaterDrop producer
- [librdkafka Configuration](Librdkafka-Configuration) - Complete librdkafka configuration reference
- [Multi Cluster Setup](Infrastructure-Multi-Cluster-Setup) - Configure and manage multiple Kafka clusters
- [WaterDrop Variants](WaterDrop-Variants) - Different producer variants and their use cases
