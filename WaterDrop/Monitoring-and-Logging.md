# WaterDrop Monitoring and Logging

WaterDrop provides two levels of event monitoring: per-producer instance monitoring and global cross-producer monitoring.

## Per-Producer Monitoring

Each producer instance after `#setup` has a custom monitor to which you can subscribe:

```ruby
producer = WaterDrop::Producer.new

producer.setup do |config|
  config.kafka = { 'bootstrap.servers': 'localhost:9092' }
end

producer.monitor.subscribe('message.produced_async') do |event|
  puts "A message was produced to '#{event[:message][:topic]}' topic!"
end

producer.produce_async(topic: 'events', payload: 'data')

producer.close
```

!!! info "See `EVENTS` for All Supported Events"

    See the `WaterDrop::Instrumentation::Notifications::EVENTS` for the list of all the supported events.

## Global Cross-Producer Monitoring

WaterDrop also provides class-level instrumentation that allows you to monitor events across all producer instances. This is particularly useful for external libraries and monitoring tools that need to hook into producer lifecycle events without requiring specific producer instance references.

```ruby
# Subscribe to global producer lifecycle events
WaterDrop.monitor.subscribe('producer.configured') do |event|
  producer = event[:producer]
  puts "Producer configured: #{producer.id}"

  # Example: Add middleware after producer is fully configured
  producer.middleware.append(
    lambda do |message|
      # Custom message processing logic
      message
    end
  )

  # Example: Set up monitoring or other integrations
  setup_monitoring_for_producer(producer)
end

# Create producers - global events will fire automatically
producer1 = WaterDrop::Producer.new do |config|
  config.kafka = { 'bootstrap.servers': 'localhost:9092' }
end

producer2 = WaterDrop::Producer.new do |config|
  config.kafka = { 'bootstrap.servers': 'localhost:9092' }
end
```

### Using `producer.configured` as a Universal Integration Point

The `producer.configured` event serves as a powerful integration point that allows you to automatically enhance all producer instances with additional functionality. This event fires after the producer is fully configured, making it the perfect hook for:

- **Middleware Injection**: Automatically add middleware to all producers
- **Monitoring Setup**: Attach custom monitoring to every producer instance
- **Instrumentation**: Add tracing, metrics collection, or logging to all producers

#### Practical Integration Patterns

**Pattern 1: Automatic Middleware Injection**

```ruby
# Automatically add custom middleware to all producers
WaterDrop.monitor.subscribe('producer.configured') do |event|
  producer = event[:producer]

  # Add logging middleware to every producer
  producer.middleware.append(
    lambda do |message|
      puts "Producing message to topic: #{message[:topic]}"
      message
    end
  )

  # Add message transformation middleware
  producer.middleware.append(MessageEnricherMiddleware.new)
end
```

**Pattern 2: Universal Monitoring Setup**

```ruby
# Set up comprehensive monitoring for all producers
WaterDrop.monitor.subscribe('producer.configured') do |event|
  producer = event[:producer]

  # Subscribe to all events for this producer
  producer.monitor.subscribe('error.occurred') do |error_event|
    ErrorTracker.report(error_event[:error])
  end

  producer.monitor.subscribe('message.acknowledged') do |ack_event|
    MetricsCollector.increment('messages.delivered')
  end
end
```

## Karafka Web UI

Karafka [Web UI](Web-UI-Getting-Started) is a user interface for the Karafka framework. The Web UI tracks producer errors from `Karafka.producer`, the Web UI producer, and every producer created after `Karafka::Web.enable!` has run, with no extra setup. Only other producers created before the Web UI is enabled need to be subscribed manually. See [Monitoring Non-Default Producer Instances](Web-UI-Configuration#monitoring-non-default-producer-instances).

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/errors-producer.png" alt="Example producer errors in Karafka Web UI"/>
</p>

## Logger Listener

WaterDrop comes equipped with a `LoggerListener`, a useful feature designed to help report WaterDrop's operational details directly into the assigned logger. The `LoggerListener` provides a convenient way of tracking the events and operations that occur during the usage of WaterDrop. This enhances transparency and makes debugging and issue tracking easier.

However, this Logger Listener is not subscribed by default. This means that WaterDrop does not automatically send operation data to your logger out of the box. This design choice has been made to give users greater flexibility and control over their logging configuration.

To use this functionality, you need to manually subscribe the `LoggerListener` to WaterDrop instrumentation. Below, you will find an example demonstrating how to perform this subscription.

```ruby
LOGGER = Logger.new($stdout)

producer = WaterDrop::Producer.new do |config|
  config.kafka = { 'bootstrap.servers': 'localhost:9092' }
  config.logger = LOGGER
end

producer.monitor.subscribe(
  WaterDrop::Instrumentation::LoggerListener.new(
    # You can use a different logger than the one assigned to WaterDrop if you want
    producer.config.logger,
    # If this is set to false, the produced messages details will not be sent to logs
    # You may set it to false if you find the level of reporting in the debug too extensive
    log_messages: true
  )
)

producer.produce_sync(topic: 'my.topic', payload: 'my.message')
```

## Usage Statistics

!!! warning "Always keep `statistics.emitted` handlers concise and non-blocking"

    When subscribing to `statistics.emitted`, ensure your code is concise and non-blocking. Long-running handlers can impede the message production process and overall producer performance. Rigorously test your handlers - failures in processing these statistics can lead to critical exceptions that disrupt your production process.

    Operations in statistics event handlers must be fast and non-blocking. In some rdkafka configurations, fibers are used instead of threads for event delivery. This means that a slow or blocking statistics handler will prevent subsequent events from other producers/consumers from being processed, causing delays across your entire application.

WaterDrop is configured to emit internal `librdkafka` metrics every five seconds. You can change this by setting the `kafka` `statistics.interval.ms` configuration property to a value greater than or equal `0`. Emitted statistics are available after subscribing to the `statistics.emitted` publisher event. If set to `0`, metrics will not be published.

!!! tip "Statistics Are Opt-In at Client Build Time"

    Statistics emission is decided **once**, when the underlying rdkafka client is lazily constructed (typically on the first `produce_*` call). If at least one listener is subscribed to `statistics.emitted` at that moment, statistics work as before. If no listener is present, WaterDrop forces `statistics.interval.ms` to `0`, skips the statistics callback registration, and avoids all associated work (JSON parsing, hash materialization, decoration) for the lifetime of that producer.

    This means you must subscribe your statistics listeners **before the first use of the producer**. Attempting to subscribe after the client has been built without statistics raises `WaterDrop::Errors::StatisticsNotEnabledError`. The built-in Karafka Web UI and Datadog listeners work out of the box as long as they are wired up during startup, which is the standard setup.

    ```ruby
    producer = WaterDrop::Producer.new do |config|
      config.kafka = {
        'bootstrap.servers': 'localhost:9092',
        'statistics.interval.ms': 5_000
      }
    end

    # Subscribe BEFORE the first produce call
    producer.monitor.subscribe('statistics.emitted') do |event|
      MyMetrics.report(event[:statistics])
    end

    # First use - rdkafka client is built here with statistics enabled
    producer.produce_sync(topic: 'events', payload: 'hello')
    ```

The statistics include all of the metrics from `librdkafka` (complete list [here](Librdkafka-Statistics)) as well as the diff of those against the previously emitted values.

!!! note "Metrics Mix Milliseconds and Microseconds"

    In the WaterDrop statistics metrics, specific measurements are denoted in milliseconds, while others are in microseconds. It is imperative to distinguish between these scales, as mistaking one for the other can lead to significant misinterpretations. Always ensure you are referencing the correct unit for each metric to maintain accuracy in your data analysis.

### Statistics Decorator

For several attributes like `txmsgs`, `librdkafka` publishes only the totals. To make it easier to track the progress (for example number of messages sent between statistics emitted events), WaterDrop diffs all the numeric values against previously available numbers. All of those metrics are available under the same key as the metric but with additional `_d` postfix.

!!! note "Decorator Scope"

    The built-in statistics decorator only decorates the keys used by the official metrics listeners: `tx`, `txretries`, `txerrs`, and `rxerrs`. Unused subtrees (`topics`, broker window stats) are skipped to reduce overhead. If you rely on other `_d` or `_fd` delta keys in custom instrumentation, provide a custom decorator via `config.statistics_decorator`:

    ```ruby
    producer = WaterDrop::Producer.new do |config|
      config.kafka = { 'bootstrap.servers': 'localhost:9092' }

      config.statistics_decorator = ::Karafka::Core::Monitoring::StatisticsDecorator.new(
        only_keys: %w[tx txretries txerrs rxerrs your_custom_key],
        excluded_keys: %w[]
      )
    end
    ```

```ruby
producer = WaterDrop::Producer.new do |config|
  config.kafka = {
    'bootstrap.servers': 'localhost:9092',
    'statistics.interval.ms': 2_000 # emit statistics every 2 seconds
  }
end

producer.monitor.subscribe('statistics.emitted') do |event|
  sum = event[:statistics]['txmsgs']
  diff = event[:statistics]['txmsgs_d']

  p "Sent messages: #{sum}"
  p "Messages sent from last statistics report: #{diff}"
end

sleep(2)

# Sent messages: 0
# Messages sent from last statistics report: 0

20.times { producer.produce_async(topic: 'events', payload: 'data') }

# Sent messages: 20
# Messages sent from last statistics report: 20

sleep(2)

20.times { producer.produce_async(topic: 'events', payload: 'data') }

# Sent messages: 40
# Messages sent from last statistics report: 20

sleep(2)

# Sent messages: 40
# Messages sent from last statistics report: 0

producer.close
```

!!! note "Metrics May Be Inconsistent Across Levels"

    The metrics returned may not be completely consistent between brokers, toppars and totals, due to the internal asynchronous nature of librdkafka. E.g., the top level tx total may be less than the sum of the broker tx values which it represents.

## Error Notifications

WaterDrop allows you to listen to all errors that occur while producing messages and in its internal background threads. Things like reconnecting to Kafka upon network errors and others unrelated to publishing messages are all available under `error.occurred` notification key. You can subscribe to this event to ensure your setup is healthy and without any problems that would otherwise go unnoticed as long as messages are delivered.

```ruby
producer = WaterDrop::Producer.new do |config|
  config.kafka = {
    # Note invalid connection port...
    'bootstrap.servers': 'localhost:9090',
    # Make waterdrop give up on delivery after 100ms
    'message.timeout.ms': 100
  }
end

producer.monitor.subscribe('error.occurred') do |event|
  error = event[:error]

  p "WaterDrop error occurred: #{error}"
end

# Run this code without Kafka cluster
loop do
  producer.produce_async(topic: 'events', payload: 'data')

  sleep(1)
end

# After you stop your Kafka cluster, you will see a lot of those:
#
# WaterDrop error occurred: Local: Broker transport failure (transport)
#
# WaterDrop error occurred: Local: Broker transport failure (transport)
```

!!! note "`error.occurred` Includes Synchronous librdkafka Errors"

    `error.occurred` will also include any errors originating from `librdkafka` for synchronous operations, including those that are raised back to the end user.

!!! note "`error.occurred` Excludes Transaction Purge Errors"

    The `error.occurred` will **not** publish purge errors originating from transactions. Such occurrences are standard behavior during an aborted transaction and should not be classified as errors. For a deeper understanding, consult the [transactions](WaterDrop-Transactions) documentation.

## Acknowledgment Notifications

WaterDrop allows you to listen to Kafka messages' acknowledgment events. This will enable you to monitor deliveries of messages from WaterDrop even when using asynchronous dispatch methods.

That way, you can make sure, that dispatched messages are acknowledged by Kafka.

```ruby
producer = WaterDrop::Producer.new do |config|
  config.kafka = { 'bootstrap.servers': 'localhost:9092' }
end

producer.monitor.subscribe('message.acknowledged') do |event|
  producer_id = event[:producer_id]
  offset = event[:offset]

  p "WaterDrop [#{producer_id}] delivered message with offset: #{offset}"
end

loop do
  producer.produce_async(topic: 'events', payload: 'data')

  sleep(1)
end

# WaterDrop [dd8236fff672] delivered message with offset: 32
# WaterDrop [dd8236fff672] delivered message with offset: 33
# WaterDrop [dd8236fff672] delivered message with offset: 34
```

## Buffer Notifications

The `message.buffered` and `messages.buffered` events fire when you add messages with `#buffer` or `#buffer_many`. Their payload holds the added message (`event[:message]`) or messages (`event[:messages]`) and the internal buffer array of the producer (`event[:buffer]`).

!!! warning "Do Not Iterate `event[:buffer]` in a Listener"

    `event[:buffer]` is the internal buffer array of the producer as it was when the `#buffer` or `#buffer_many` call started, not a copy. A flush or `#purge` in another thread can replace the producer buffer with a new array. After that, `event[:buffer]` holds the messages taken by that flush or purge, not the current buffer, and it may not hold the messages that this call added. Do **not** use it as the current buffer state.

    WaterDrop runs the listener after it releases the buffer lock, so other threads can add messages to this array while your listener runs. Do **not** change `event[:buffer]` in a listener. Do **not** iterate it when other threads may buffer messages: on JRuby, which has no GVL, this can raise an error or return an inconsistent result. Reading `event[:buffer].size` is safe, but it is not always the current buffer size.

    When you need the buffered messages, use `producer.messages`. It returns a new array that WaterDrop builds under a lock. This array also includes messages re-buffered after a failed flush, so its content can differ from `event[:buffer]`.

## Labeling API

Tracking the progress and status of each message may be crucial when producing messages with WaterDrop. There are instances where you will need to monitor the delivery handle and report and relate them to the specific message that was dispatched. WaterDrop addresses this need with its labeling API. You can read about it in a dedicated [Labeling API](WaterDrop-Labeling) section.

## Datadog and StatsD Integration

WaterDrop comes with (optional) full Datadog and StatsD integration that you can use. To use it:

```ruby
# require datadog/statsd and the listener as it is not loaded by default
require 'datadog/statsd'
require 'waterdrop/instrumentation/vendors/datadog/metrics_listener'

# initialize your producer with statistics.interval.ms enabled so the metrics are published
producer = WaterDrop::Producer.new do |config|
  config.deliver = true
  config.kafka = {
    'bootstrap.servers': 'localhost:9092',
    'statistics.interval.ms': 1_000
  }
end

# initialize the listener with statsd client
listener = ::WaterDrop::Instrumentation::Vendors::Datadog::MetricsListener.new do |config|
  config.client = Datadog::Statsd.new('localhost', 8125)
  # Publish host as a tag alongside the rest of tags
  config.default_tags = ["host:#{Socket.gethostname}"]
end

# Subscribe with your listener to your producer and you should be ready to go!
producer.monitor.subscribe(listener)
```

You can also find [here](https://github.com/karafka/waterdrop/blob/master/lib/waterdrop/instrumentation/vendors/datadog/dashboard.json) a ready-to-import Datadog dashboard configuration file that you can use to monitor all of your producers.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/waterdrop_dd_dashboard_example.png" alt="Example WaterDrop Datadog dashboard"/>
</p>

### Metrics Reporting Enhancement

The WaterDrop Datadog listener provides a default set of metrics for reporting, but it does not cover every possible metric you might need. Fortunately, you can configure the listener to report additional metrics by enhancing its capabilities. There are two main methods to achieve this:

1. **Notification Hook Enhanced Reporting**: This method allows you to add extra instrumentation by subscribing to any events WaterDrop publishes via its notification bus. For example, if you want to count the number of `transaction.aborted` events, you can subclass the metrics listener, enhance it using the instrumentation API, and publish the relevant information:

    ```ruby
    class BetterListener < WaterDrop::Instrumentation::Vendors::Datadog::MetricsListener
      def on_transaction_aborted(_event)
        count('transactions_aborted', 1, tags: default_tags)
      end
    end

    # Create listener instance
    listener = BetterListener.new do |config|
      config.client = Datadog::Statsd.new('localhost', 8125)
      # Publish host as a tag alongside the rest of tags
      config.default_tags = ["host:#{Socket.gethostname}"]
    end

    # Subscribe your listener to the producer
    producer.monitor.subscribe(listener)
    ```

1. **Altering `librdkafka` Metrics**: Due to the volume and complexity of `librdkafka` statistical data, the WaterDrop listener allows you to define the metrics of interest by modifying the `rd_kafka_metrics` setting. This method does not require subclassing the listener. For  instance, to track throttling metrics on brokers, you can configure the  listener as follows:

    ```ruby
    # Reference for readability
    list_class_ref = ::WaterDrop::Instrumentation::Vendors::Datadog::MetricsListener

    # Merge default reporting with custom metrics
    listener = list_class_ref.new do |config|
      config.rd_kafka_metrics = config.rd_kafka_metrics + [
        list_class_ref::RdKafkaMetric.new(:gauge, :brokers, 'brokers.throttle.avg', %w[throttle avg]),
        list_class_ref::RdKafkaMetric.new(:gauge, :brokers, 'brokers.throttle.p95', %w[throttle p95]),
        list_class_ref::RdKafkaMetric.new(:gauge, :brokers, 'brokers.throttle.p99', %w[throttle p99])
      ]
    end

    # Subscribe your listener to the producer
    producer.monitor.subscribe(listener)
    ```

    The structure and details about the librdkafka statistical metrics can be found [here](Librdkafka-Statistics).

!!! tip "Mixing Approaches"

    Both notification hook enhanced reporting and altering librdkafka metrics can be combined to create a custom listener that fully suits your monitoring needs.
