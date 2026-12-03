Karafka uses a simple monitor with an API compatible with `dry-monitor` and `ActiveSupport::Notifications` to which you can easily hook up with your listeners. You can use it to develop your monitoring and logging systems or perform additional operations during certain phases of the Karafka framework lifecycle.

The framework itself always subscribes a couple of internal listeners (for example `Instrumentation::CriticalErrorsListener` and `Instrumentation::AssignmentsTracker`). On top of those, the generated `karafka.rb` template wires up the Karafka logger listener (```Karafka::Instrumentation::LoggerListener```) for you by convention - it is not subscribed automatically by the framework itself. It is based on a standard [Ruby logger](https://ruby-doc.org/stdlib-3.1.2/libdoc/logger/rdoc/Logger.html) or Ruby on Rails logger when used with Rails. You can find it in your `karafka.rb` file:

```ruby
Karafka.monitor.subscribe(Karafka::Instrumentation::LoggerListener.new)
```

If you are looking for examples of implementing your listeners, [here](https://github.com/karafka/karafka/blob/master/lib/karafka/instrumentation/logger_listener.rb), you can take a look at the default Karafka logger listener implementation.

The only thing you need to be aware of when developing your listeners is that the internals of the payload may differ depending on the instrumentation place.

A complete list of the supported events can be found [here](https://github.com/karafka/karafka/blob/master/lib/karafka/instrumentation/notifications.rb).

!!! warning "Handle Instrumentation Listener Errors Carefully"

    Instrumentation listeners in Karafka must not generate errors as they can cause severe disruptions, including forcing the framework into a recovery mode or even shutting down processes. Errors within worker threads can lead to improper message acknowledgment, resulting in message loss or duplication. Always thoroughly test your instrumentation code and incorporate robust internal error handling to prevent any impact on the stability and functionality of your Karafka application.

## Subscribing to the instrumentation events

The best place to hook your listener is at the end of the ```karafka.rb``` file. This will guarantee that your custom listener will be already loaded into memory and visible for the Karafka framework.

!!! note "Set Up Listeners After Configuring the App"

    You should set up listeners **after** configuring the app because Karafka sets up its internal components right after the configuration block. That way, we can be sure everything is loaded and initialized correctly.

### Subscribing with a listener class/module

```ruby
Karafka.monitor.subscribe(MyAirbrakeListener.new)
```

### Subscribing with a block

```ruby
Karafka.monitor.subscribe 'error.occurred' do |event|
  type = event[:type]
  error = event[:error]
  details = (error.backtrace || []).join("\n")

  puts "Oh no! An error: #{error} of type: #{type} occurred!"
  puts details
end
```

## Using the app.initialized event to initialize additional Karafka framework settings dependent libraries

Lifecycle events can be used in various situations, for example, to configure external software or run additional one-time commands before messages receiving flow starts.

```ruby
# Once everything is loaded and done, assign the Karafka app logger as a Sidekiq logger
# @note This example does not use config details, but you can use all the config values
#   via Karafka::App.config method to setup your external components
Karafka.monitor.subscribe('app.initialized') do |_event|
  Sidekiq::Logging.logger = Karafka::App.logger
end
```

## Using the `Karafka.monitor` for application specific events

`Karafka.monitor` can be used for monitoring Karafka's internal events and for instrumenting and observing custom, application-specific events. Allowing developers to register and monitor their own events provides a unified way to instrument Karafka and custom business operations within Karafka.

### Registering and Instrumenting Custom Events

To register your custom event with the Karafka monitor, you can use the `#register_event` method:

```ruby
# Register the event
Karafka.monitor.notifications_bus.register_event('app.custom.event')
```

After registering an event, you can instrument with it as follows:

```ruby
Karafka.monitor.instrument('app.custom.event') do
  puts 'This is my instrumented custom logic!'
end
```

You can subscribe to those events the same way as you subscribe to the internal Karafka events:

```ruby
# Via a block:
Karafka.monitor.subscribe('app.custom.event') do |event|
  puts "Custom logic was executed. Details: #{event}"
end

# Or by using a listener with `#on_app_custom_event` method:
Karafka.monitor.subscribe(AppEventsListener.new)
```

## Custom Uptime/Liveness Log-Based Listeners

For monitoring and alerting systems that track Karafka server uptime, you can create custom listeners that log specific events at the desired log levels. This is particularly useful for production environments where you need to monitor polling activity or other critical events at the `info` level, rather than the default `debug` level.

Rather than modifying Karafka's default logger behavior, the recommended approach is to create custom listeners that subscribe to specific instrumentation events and log them at your desired level. This maintains complete isolation between Karafka's internal logging and your custom monitoring requirements.

### Creating a Simple Uptime Listener

Here is a basic example that logs polling activity at the `info` level:

```ruby
class UptimeListener
  def on_connection_listener_fetch_loop(event)
    listener_id = event[:caller].id
    Rails.logger.info "[#{listener_id}] Polling messages..."
  end
end

Karafka.monitor.subscribe UptimeListener.new
```

You can also use the block-based subscription approach for simpler cases:

```ruby
Karafka.monitor.subscribe 'connection.listener.fetch_loop' do |event|
  listener_id = event[:caller].id
  Rails.logger.info "[#{listener_id}] Polling messages..."
end
```

### Advanced Uptime Monitoring

For more comprehensive uptime monitoring, you can subscribe to multiple events and create structured logs:

```ruby
class ComprehensiveUptimeListener
  def on_connection_listener_fetch_loop(event)
    listener_id = event[:caller].id
    Rails.logger.info "[UptimeMonitor] #{listener_id} - Polling messages..."
  end

  def on_connection_listener_fetch_loop_received(event)
    listener_id = event[:caller].id
    messages_count = event[:messages_buffer].size
    Rails.logger.info "[UptimeMonitor] #{listener_id} - Polled #{messages_count} messages"
  end

  def on_error_occurred(event)
    Rails.logger.error "[UptimeMonitor] Error occurred: #{event[:error]}"
  end
end

Karafka.monitor.subscribe ComprehensiveUptimeListener.new
```

### Integration with Monitoring Systems

For automated alerting systems like CloudWatch or Splunk, you can structure your logs to be easily parseable:

```ruby
Karafka.monitor.subscribe 'connection.listener.fetch_loop' do |event|
  listener_id = event[:caller].id
  timestamp = Time.current.iso8601

  # Structured log for monitoring systems
  Rails.logger.info({
    timestamp: timestamp,
    service: 'karafka',
    event: 'polling_heartbeat',
    listener_id: listener_id,
    status: 'active'
  }.to_json)
end
```

### Recommended Setup Location

Place your custom uptime listeners in your `karafka.rb` file after the configuration block, ensuring they are loaded when Karafka starts:

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    # Your configuration here
  end
end

# Subscribe to uptime monitoring events
Karafka.monitor.subscribe 'connection.listener.fetch_loop' do |event|
  listener_id = event[:caller].id
  Rails.logger.info "[UptimeMonitor] #{listener_id} - Karafka is alive and polling..."
end
```

This approach provides clean separation between Karafka's internal logging and your monitoring requirements, making it easy to maintain and debug both systems independently.

### Use Cases for Custom Events

Here are some examples where instrumenting custom events can be beneficial:

- **Performance Monitoring**: If your application has a particular business operation or function that you suspect might be a performance bottleneck, you can instrument it and measure its execution time.

- **External Service Calls**: If your application interacts with external APIs or services, you can instrument events to monitor the success, failure, and response time of these external calls.

- **Data Flow Monitoring**: In data-intensive applications, you can instrument events to monitor data flow as it is ingested, processed, transformed, or exported.

### Naming Considerations for Custom Events

Ensuring that your custom events' names do not clash with Karafka's internal events is essential. As a best practice, consider prefixing your event names with a unique identifier like `app.` or any other prefix that distinguishes your events from Karafka's. This approach prevents naming conflicts and provides clarity when observing and debugging events.

For example, a custom event to monitor external API calls could be named `app.external_api_call`:

```ruby
Karafka.monitor.notifications_bus.register_event('app.external_api_call')
```

## Usage Statistics and Subscribing to `statistics.emitted` Event

!!! warning "Always keep `statistics.emitted` handlers concise and non-blocking"

    When subscribing to `statistics.emitted`, ensure your code is concise and non-blocking, as this runs every 5 seconds and during active processing. Long-running handlers can impede the polling process, affecting message consumption. Rigorously test your handlers - failures in processing these statistics can lead to critical exceptions that disrupt your consumption process.

    Operations in statistics event handlers must be fast and non-blocking. In some rdkafka configurations, fibers are used instead of threads for event delivery. This means that a slow or blocking statistics handler will prevent subsequent events from other producers/consumers from being processed, causing delays across your entire application.

!!! note "Metrics Emit Every 5 Seconds by Default"

    Karafka emits metrics every 5 seconds by default, governed by the Kafka setting `statistics.interval.ms`. Metrics are also published during processing and long polling. Whether you are processing data or waiting on more information being shipped from Kafka, metrics publishing will occur.

Karafka may be configured to emit internal metrics at a fixed interval by setting the `kafka` `statistics.interval.ms` configuration property to a value > `0`. Once that is done, emitted statistics are available after subscribing to the `statistics.emitted` publisher event. By default this setting is set to 5 seconds.

The statistics include all of the metrics from `librdkafka` (full list [here](Librdkafka-Statistics)) as well as the diff of those against the previously emitted values.

For several attributes like `rxmsgs`, `librdkafka` publishes only the totals. To make it easier to track the progress (for example number of messages received between statistics emitted events) and state changes, Karafka compares all the numeric values against previously available numbers enriching the original payload with following values:

- `METRIC_KEY_d` - delta computed as a difference between current and previous value - useful for trends.
- `METRIC_KEY_fd` - freeze duration. Informs how long (in milliseconds) the given metric did not change - helpful for staleness detection.

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    config.kafka = {
      'bootstrap.servers': 'localhost:9092',
      # Emit statistics every second
      'statistics.interval.ms': 1_000
    }
  end
end

Karafka::App.monitor.subscribe('statistics.emitted') do |event|
  sum = event[:statistics]['rxmsgs']
  diff = event[:statistics]['rxmsgs_d']

  p "Received messages: #{sum}"
  p "Messages received from last statistics report: #{diff}"
end
```

### Event Payload Structure

The `statistics.emitted` event provides more than just the statistics data. The full event payload includes:

| Key                      | Type   | Description                                                      |
| ------------------------ | ------ | ---------------------------------------------------------------- |
| `:statistics`            | Hash   | The librdkafka statistics object with Karafka delta enrichments  |
| `:consumer_group_id`     | String | The consumer group ID that emitted the statistics                |
| `:subscription_group_id` | String | The subscription group ID that emitted the statistics            |
| `:group_id`              | String | Duplicates consumer_group_id, added for future share groups work |

### Understanding Statistics Scope

Statistics are emitted at the **subscription group level**, not per-topic. Each subscription group maintains its own connection to Kafka and emits its own statistics every 5 seconds. The relationship hierarchy is:

- **Consumer Group** → contains one or more **Subscription Groups** → each subscribes to one or more **Topics**

To access per-topic metrics, iterate through the `topics` key in the statistics hash:

```ruby
Karafka::App.monitor.subscribe('statistics.emitted') do |event|
  consumer_group_id = event[:consumer_group_id]
  statistics = event[:statistics]

  # Per-topic statistics are nested within the statistics hash
  statistics['topics'].each do |topic_name, topic_stats|
    topic_stats['partitions'].each do |partition_id, partition_stats|
      lag = partition_stats['consumer_lag']
      puts "CG: #{consumer_group_id}, Topic: #{topic_name}, Partition: #{partition_id}, Lag: #{lag}"
    end
  end
end
```

### Lag Compensation for Long-Paused Partitions (Pro)

`librdkafka` updates watermark offsets and consumer lag only from fetch responses. A paused partition does **not** fetch, so once it has stayed paused for a while, its watermark offset and `consumer_lag` values stop changing in `statistics.emitted` and remain frozen for as long as the pause lasts. The growing `consumer_lag_fd` freeze duration described above makes this visible. Any dashboard, alert, or Web UI view built on those values then shows stale lag for the paused partition, even though the partition may be falling further behind.

Karafka Pro can compensate for this. When enabled, it periodically refreshes the watermark offsets and lags of long-paused partitions through the running consumer connection (a single batched `ListOffsets` query) and overlays the refreshed values onto the emitted statistics, so long-paused partitions report an accurate, moving lag.

The feature is disabled by default and controlled by two internal settings:

<table>
  <tr>
    <th>Setting</th>
    <th>Default</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><code>config.internal.statistics.consumer_groups.lag_compensation.interval</code></td>
    <td><code>0</code></td>
    <td>How often, in milliseconds, to refresh the watermarks and lags of long-paused partitions at most. <code>0</code> disables the feature entirely.</td>
  </tr>
  <tr>
    <td><code>config.internal.statistics.consumer_groups.lag_compensation.pause_age</code></td>
    <td><code>30_000</code></td>
    <td>How long, in milliseconds, a partition needs to stay continuously paused before it qualifies for compensation. Short pause and resume cycles reset the clock and never qualify. The minimum accepted value is <code>5_000</code>, because statistics of partitions paused for a shorter time are fresh enough that compensating them is pointless.</td>
  </tr>
</table>

To enable it, set the interval to a value greater than zero. The compensated values are overlaid onto the same `statistics.emitted` payload, so `statistics.interval.ms` must be enabled as well:

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    config.kafka = {
      'bootstrap.servers': 'localhost:9092',
      'statistics.interval.ms': 5_000
    }

    # Refresh the lag of partitions paused for 30s or more, at most every 30s
    config.internal.statistics.consumer_groups.lag_compensation.interval = 30_000
    config.internal.statistics.consumer_groups.lag_compensation.pause_age = 30_000
  end
end
```

When a partition resumes, the refreshing stops, but the last compensated values are kept until the post-resume `librdkafka` fetches catch up. This hands over to the live statistics only once the fresh fetch values are available, instead of the emitted lag snapping back to the frozen pre-resume value in the meantime. The kept values are dropped in bulk on the next rebalance.

!!! warning "Compensated Lag Can Overstate `read_committed` Lag During a Transaction"

    The refresh uses the batched `ListOffsets` API, which resolves the end offset to the high watermark regardless of the consumer isolation level. While a transaction is in flight on a paused partition, the compensated lag can transiently overstate the `read_committed` lag by the number of uncommitted messages. It self-corrects once the transaction resolves. Non-transactional topics are unaffected.

## Tracking Offset Commits

Karafka publishes each successful offset commit, sync and async, as the `client.offsets.committed` event. Failed commits go to `error.occurred` instead, except the results that Karafka handles itself, such as `no_offset` or a commit after the assignment was lost. See [Offset Commit Errors](Consumer-Groups-Error-Handling-and-Back-Off-Policy#offset-commit-errors).

The event payload includes:

<table>
  <tr>
    <th>Key</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><code>:tpl</code></td>
    <td>An <code>Rdkafka::Consumer::TopicPartitionList</code> with every partition assigned to the client and the offset this commit committed for it.</td>
  </tr>
  <tr>
    <td><code>:client_id</code></td>
    <td>ID of the client that committed the offsets.</td>
  </tr>
  <tr>
    <td><code>:subscription_group_id</code>, <code>:subscription_group</code></td>
    <td>The subscription group of the client and its ID.</td>
  </tr>
  <tr>
    <td><code>:consumer_group_id</code>, <code>:consumer_group</code></td>
    <td>The consumer group of the client and its ID.</td>
  </tr>
  <tr>
    <td><code>:group_id</code>, <code>:group</code></td>
    <td>Duplicate <code>:consumer_group_id</code> and <code>:consumer_group</code>.</td>
  </tr>
</table>

A partition with nothing committed in this commit has a `nil` offset. A committed offset is the offset of the next message to consume.

```ruby
Karafka.monitor.subscribe('client.offsets.committed') do |event|
  event[:tpl].to_h.each do |topic, partitions|
    Array(partitions).each do |partition|
      # Nothing was committed for this partition in this commit
      next if partition.offset.nil?

      puts "#{event[:consumer_group_id]} #{topic}/#{partition.partition}: #{partition.offset}"
    end
  end
end
```

## Web UI monitoring and error tracking

Karafka Web UI is a user interface for the [Karafka framework](https://github.com/karafka/karafka). The Web UI provides a convenient way for developers to monitor and manage their Karafka-based applications, without the need to use the command line or third party software. It does **not** require any additional database beyond Kafka itself.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui.png" alt="Karafka Web UI"/>
</p>

You can read more about its features [here](Web-UI-Features), and the installation documentation can be found [here](Web-UI-Getting-Started).

## AppSignal Metrics and Error Tracking

!!! tip "Karafka Officially Recommends AppSignal"
    [AppSignal](https://www.appsignal.com/) has had and continues to have, a **tremendous** impact on the Karafka ecosystem. Without their invaluable contributions and support, the progress and evolution of this ecosystem would not have been possible. For those searching for a top-notch monitoring system for Ruby and Rails applications, AppSignal stands out as a prime choice. Karafka officially recommends AppSignal as the supported integration for its community and users.

Karafka's integration with [AppSignal](https://www.appsignal.com/) offers comprehensive support for error reporting and performance monitoring, making it a solution for monitoring your Kafka-based applications.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/karafka_appsignal_dashboard_example.png" alt="Example Karafka AppSignal dashboard"/>
</p>

The Karafka AppSignal integration provides an extensive set of metrics with both per-topic and per-partition resolution. This granularity allows you to drill down into specific aspects of your Kafka processing pipeline.

Key Metrics Include:

- Performance Metrics: Monitor the performance of your Karafka consumers, ensuring optimal message processing times.

- Error Reporting: Gain insights into errors and exceptions within your Karafka application. AppSignal will help you identify and diagnose issues quickly, including asynchronous operation-related errors.

- Dead Letter Queue: Keep an eye on messages that have failed to be processed and understand why they ended up in the dead letter queue.

By using the Karafka AppSignal integration, you can proactively manage your Kafka-based applications, ensuring they operate smoothly and reliably.

!!! note "Subscribe to Error Listener Before Metrics"

    When setting up listeners for both metrics and errors, it is **crucial** to subscribe to the error listener first and then the metrics listener. Doing so in reverse may result in incorrect propagation of namespace and transaction details, leading to potential data inconsistencies. Ensure the correct sequence for accurate monitoring and data integrity.

### Error Tracking

Monitoring errors in Karafka consumers and producers is as critical as tracking performance and stability. Doing so provides a holistic view of system health, ensuring no issues or anomalies are overlooked. With the integration of Appsignal, you gain an additional layer of instrumentation specifically for this purpose. Appsignal integration tracks and reports all errors, including the internal asynchronous ones that might arise while working with Kafka. This comprehensive error tracking ensures timely detection and resolution, safeguarding your Kafka operations' integrity and reliability.

Below, you can find instructions on how to enable the errors instrumentation:

```ruby
# First configure your app in karafka.rb
class KarafkaApp < Karafka::App
  setup do |config|
    # setup goes here...
  end
end

# require appsignal errors listener as it is not loaded by default
require 'karafka/instrumentation/vendors/appsignal/errors_listener'

# Create an appsignal errors listener
appsignal_errors_listener = ::Karafka::Instrumentation::Vendors::Appsignal::ErrorsListener.new

# Subscribe with your errors listener to Karafka and its producer and you should be ready to go!
Karafka.monitor.subscribe(appsignal_errors_listener)
Karafka.producer.monitor.subscribe(appsignal_errors_listener)

# setup the metrics listener here if you want
```

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/karafka_appsignal_dashboard_errors_example.png" alt="Example Karafka AppSignal Errors dashboard"/>
</p>

### Metrics Instrumentation

The AppSignal integration offers comprehensive instrumentation, ensuring that you have a clear view of your application's performance and other vital metrics. In addition, a ready-to-import dashboard has been made available for instant insights. You can access and explore this dashboard [here](https://github.com/karafka/karafka/blob/master/lib/karafka/instrumentation/vendors/appsignal/dashboard.json).

Below, you can find instructions on how to enable the metrics instrumentation:

```ruby
# First configure your app in karafka.rb
class KarafkaApp < Karafka::App
  setup do |config|
    # setup goes here...
  end
end

# require appsignal metrics listener as it is not loaded by default
require 'karafka/instrumentation/vendors/appsignal/metrics_listener'

# Create an appsignal metrics listener
appsignal_metrics_listener = ::Karafka::Instrumentation::Vendors::Appsignal::MetricsListener.new

# Subscribe with your listener to Karafka and you should be ready to go!
Karafka.monitor.subscribe(appsignal_metrics_listener)
```

Remember to import the Appsignal ready-to-import dashboard that you can find [here](https://github.com/karafka/karafka/blob/master/lib/karafka/instrumentation/vendors/appsignal/dashboard.json).

## Sentry Error Tracking Integration

If you are using Sentry and want to track errors that occurred in Karafka for both consumptions as well as any errors happening in the background threads, all you need to do is to connect to the `error.occurred` using Sentry `#capture_exception` API:

```ruby
Karafka.monitor.subscribe 'error.occurred' do |event|
  Sentry.capture_exception(event[:error])
end
```

## Datadog and StatsD integration

!!! info "Two Datadog Integration Options Available"

    Karafka offers two Datadog integration options: a native Karafka-maintained instrumentation (documented below) and Datadog's own Ruby APM integration. **Do not trace consumer jobs with both:** the Karafka Datadog `LoggerListener` conflicts with dd-trace-rb's Karafka integration (see [Datadog Ruby APM Integration](#datadog-ruby-apm-integration)). The native Karafka integration provides Kafka-specific metrics and we maintain it for compatibility with new Karafka releases, independent of Datadog's release cycles. Datadog's APM offers broader Ruby application monitoring.

!!! note "Enable WaterDrop Instrumentation Separately"

    WaterDrop has a separate instrumentation layer that you need to enable if you want to monitor both the consumption and production of messages. See [WaterDrop Datadog and StatsD Integration](WaterDrop-Monitoring-and-Logging#datadog-and-statsd-integration) for more details.

!!! info "Default Instrumentation Reporting Can Be Extensive"

    The default Datadog MetricsListener provides comprehensive metrics coverage, reporting rdkafka statistics, consumer events, worker metrics, and errors. While excellent for development and initial production monitoring, this can significantly increase Datadog costs in high-throughput environments. We recommend revisiting your instrumentation setup before deploying to production at scale. See the [Reducing Datadog Metrics to Lower Costs](#reducing-datadog-metrics-to-lower-costs) section below for guidance on customizing the listener to report only the metrics you need.

### Karafka Native Datadog Integration

Karafka comes with (optional) full Datadog and StatsD integration that you can use. To use it:

```ruby
# First configure your app in karafka.rb
class KarafkaApp < Karafka::App
  setup do |config|
    # setup goes here...
  end
end

# require datadog/statsd and the listener as it is not loaded by default
require 'datadog/statsd'
require 'karafka/instrumentation/vendors/datadog/metrics_listener'

# initialize the listener with statsd client
dd_listener = ::Karafka::Instrumentation::Vendors::Datadog::MetricsListener.new do |config|
  config.client = Datadog::Statsd.new('localhost', 8125)
  # Publish host as a tag alongside the rest of tags
  config.default_tags = ["host:#{Socket.gethostname}"]
end

# Subscribe with your listener to Karafka and you should be ready to go!
Karafka.monitor.subscribe(dd_listener)
```

You can also find [here](https://github.com/karafka/karafka/blob/master/lib/karafka/instrumentation/vendors/datadog/dashboard.json) a ready-to-import Datadog dashboard configuration file that you can use to monitor your consumers.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/karafka_dd_dashboard_example.png" alt="Example Karafka Datadog dashboard"/>
</p>

#### Extending Datadog Metrics with Custom Tags

By default, the Datadog MetricsListener only includes `consumer_group` as a tag to minimize cardinality costs. If you need additional tags like `topic`, you can subclass the listener:

```ruby
require 'datadog/statsd'
require 'karafka/instrumentation/vendors/datadog/metrics_listener'

class CustomDatadogListener < Karafka::Instrumentation::Vendors::Datadog::MetricsListener
  def on_statistics_emitted(event)
    statistics = event[:statistics]
    consumer_group_id = event[:consumer_group_id]

    # Report per-topic lag with topic tag
    statistics['topics'].each do |topic_name, topic_stats|
      topic_stats['partitions'].each do |partition_id, partition_stats|
        next if partition_stats['consumer_lag'] < 0 # Skip invalid lag values

        tags = default_tags + [
          "consumer_group:#{consumer_group_id}",
          "topic:#{topic_name}",
          "partition:#{partition_id}"
        ]

        gauge('consumer.lag', partition_stats['consumer_lag'], tags: tags)
      end
    end
  end
end

dd_listener = CustomDatadogListener.new do |config|
  config.client = Datadog::Statsd.new('localhost', 8125)
  config.default_tags = ["host:#{Socket.gethostname}"]
end

Karafka.monitor.subscribe(dd_listener)
```

!!! warning "Tag Cardinality Costs"

    Adding high-cardinality tags (like topic, partition) significantly increases Datadog costs. The default listener intentionally limits tags to keep costs manageable. Consider your monitoring budget before adding additional tags.

#### Reducing Datadog Metrics to Lower Costs

The default Datadog MetricsListener reports a comprehensive set of metrics across multiple dimensions (rdkafka statistics, consumer events, worker metrics, errors). While this provides excellent observability, it can significantly increase Datadog costs, especially in high-throughput environments. You can reduce costs by excluding specific metrics or customizing which metrics to report.

##### Excluding Specific Metrics from Defaults

If you want to keep most default metrics but exclude a few, you can use this extended listener class that provides an `exclude_rd_kafka_metrics` setting:

```ruby
require 'datadog/statsd'
require 'karafka/instrumentation/vendors/datadog/metrics_listener'

# Extended listener with metric exclusion support
class CustomDatadogListener < Karafka::Instrumentation::Vendors::Datadog::MetricsListener
  # Metric names to exclude from the default rdkafka metrics
  setting :exclude_rd_kafka_metrics, default: []

  # Override to apply exclusions dynamically
  def rd_kafka_metrics
    metrics = config.rd_kafka_metrics
    exclusions = config.exclude_rd_kafka_metrics

    return metrics if exclusions.empty?

    # Only apply exclusions when using the default metrics
    # If user provided custom metrics, we don't touch them
    if metrics == self.class.superclass.config.rd_kafka_metrics
      metrics.reject { |metric| exclusions.include?(metric.name) }
    else
      metrics
    end
  end
end

# Use the extended listener
dd_listener = CustomDatadogListener.new do |config|
  config.client = Datadog::Statsd.new('localhost', 8125)
  config.default_tags = ["host:#{Socket.gethostname}"]

  # Exclude specific metrics
  config.exclude_rd_kafka_metrics = [
    "network.latency.avg",
    "network.latency.p99",
    "connection.connects",
    "connection.disconnects"
  ]
end

Karafka.monitor.subscribe(dd_listener)
```

This approach is ideal when you want to keep most default metrics but remove a few high-cardinality or unnecessary ones. The exclusions only apply when using the default metrics - if you provide a custom `rd_kafka_metrics` list, exclusions are ignored.

##### Customizing librdkafka Statistics Metrics

For complete control, you can configure exactly which metrics to report by providing a custom list:

```ruby
require 'datadog/statsd'
require 'karafka/instrumentation/vendors/datadog/metrics_listener'

class ReducedDatadogListener < Karafka::Instrumentation::Vendors::Datadog::MetricsListener
  configure do |config|
    # Only report essential lag metrics, skip network latency and connection metrics
    config.rd_kafka_metrics = [
      RdKafkaMetric.new(:gauge, :topics, "consumer.lags", "consumer_lag_stored")
    ]
  end
end

dd_listener = ReducedDatadogListener.new do |config|
  config.client = Datadog::Statsd.new('localhost', 8125)
  config.default_tags = ["host:#{Socket.gethostname}"]
end

Karafka.monitor.subscribe(dd_listener)
```

##### Disabling Specific Event Handlers

You can also disable specific event handlers entirely by overriding them with empty methods:

```ruby
class MinimalDatadogListener < Karafka::Instrumentation::Vendors::Datadog::MetricsListener
  configure do |config|
    # Disable all rdkafka statistics metrics
    config.rd_kafka_metrics = []
  end

  # Disable worker metrics by overriding with empty methods
  def on_worker_process(event); end
  def on_worker_processed(event); end

  # Disable polling metrics
  def on_connection_listener_fetch_loop_received(event); end

  # Keep only essential consumption metrics
  def on_consumer_consumed(event)
    consumer = event.payload[:caller]
    messages = consumer.messages
    tags = consumer_tags(consumer) + default_tags

    # Only report message count and batch count, skip histograms
    count("consumer.messages", messages.size, tags: tags)
    count("consumer.batches", 1, tags: tags)
  end

  # Keep error tracking (recommended)
  # on_error_occurred is inherited and remains active
end
```

#### Tracing Consumers using Datadog Logger Listener

If you are interested in tracing your consumers' work with Datadog, you can use our Datadog logger listener:

```ruby
# you need to add datadog to your Gemfile
require 'datadog'
require 'karafka/instrumentation/vendors/datadog/logger_listener'

# Initialize the listener
dd_logger_listener = Karafka::Instrumentation::Vendors::Datadog::LoggerListener.new do |config|
  config.client = Datadog::Tracing
end

# Use the DD tracing only for staging and production
Karafka.monitor.subscribe(dd_logger_listener) if %w[staging production].include?(Rails.env)
```

Do not use this listener together with dd-trace-rb's Karafka integration. See [Datadog Ruby APM Integration](#datadog-ruby-apm-integration).

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/karafka_dd_tracing.png" alt="Example Karafka consumer trace in Datadog"/>
</p>

Tracing capabilities were added by [Bruno Martins](https://github.com/bruno-b-martins).

##### Async Producer Tracing With The Consumption Context

Tracing asynchronous producer operations in data consumption requires a mechanism to persist the trace context from consumer to producer. This ensures that a message's lifecycle - from consumption to its asynchronous production and delivery is fully traceable coherently. This is crucial for systems where you must maintain traceability across distributed systems and ensure that messages produced asynchronously are linked to their consumption traces.

One powerful tool to facilitate this traceability in Karafka using Datadog is the WaterDrop [Labeling API](WaterDrop-Labeling). It allows you to attach consumer trace information directly to messages being produced, preserving the trace context. This enables Datadog to accurately associate the producer actions with the consumer context, without prematurely finalizing the trace.

Here is how you can modify the message payload to include trace context information:

```ruby
# Check if there is an active parent span already (for example from consumer)
parent_span = Datadog::Tracing.active_span
span = Datadog::Tracing.trace('karafka.producer.produce')
# Set some defaults on your span if needed
set_span_tags(span, message, DEFAULT_SPAN_TAGS)

label = { span: span }

# If there is a parent span that is from the consumer, include it in the label so
# it gets passed into the producer flow
if parent_span && parent_span.name.start_with?('karafka.consumer')
  label[:parent_span] = parent_span
end

kafka_message[:label] = label

Karafka.producer.produce_async(kafka_message)
```

To complete the tracing lifecycle, you must handle the acknowledgment of message delivery or manage delivery failures. This involves finalizing the spans you started during the production step.

Here is how to handle the finalization of the trace when a message is acknowledged or when an error occurs:

```ruby
def on_message_acknowledged(event)
  report = event[:delivery_report]
  label = report.label

  if label
    span = label[:span]

    if span
      # update offset and partition tags
      span.set_tag('offset', report.offset)
      span.set_tag('partition', report.partition)
      span.finish
    end

    # close parent span (karafka.consumer trace)
    label[:parent_span]&.finish
  end
end

def on_error_occurred(event)
  if event[:type] == 'librdkafka.dispatch_error'
    report = event[:delivery_report]
    label = report.label

    if label
      span = label[:span]
      message = label[:message]
      err = report.error
      # set the error in case it's not set
      span.set_error(err) if span.status.zero?
      span.finish

      # close parent span (karafka.consumer trace)
      label[:parent_span]&.finish

      # additional error handling behavior follows
      # ...
    end
  end
end
```

In these methods, the `#on_message_acknowledged` is responsible for finalizing the span when the message is successfully delivered, updating the trace with the offset and partition information. The `#on_error_occurred` method handles situations where a delivery error occurs, ensuring that the span is marked with the error and then finished.

By using these mechanisms, you can maintain a continuous trace from the point of message consumption to its final acknowledgment in the production process, providing a comprehensive view of your data's lifecycle within the distributed system.

### Datadog Ruby APM Integration

Datadog also provides its own Ruby APM integration, dd-trace-rb, which can automatically instrument Karafka applications. `require 'datadog/auto_instrument'` alone enables its Karafka integration.

This integration offers broader Ruby application monitoring capabilities beyond Kafka metrics. However, since Datadog maintains this instrumentation, we do not control its release cycles or compatibility updates with new Karafka versions.

For setup instructions and configuration details, refer to the [Datadog Ruby APM documentation](https://docs.datadoghq.com/tracing/trace_collection/dd_libraries/ruby/).

!!! warning "Do Not Trace Consumer Jobs With Both Integrations"

    dd-trace-rb's Karafka integration and the Karafka Datadog `LoggerListener` both trace consumer jobs, so each job gets duplicate spans. Use only one of them. The `MetricsListener` reports metrics only and does not conflict with dd-trace-rb.

    When dd-trace-rb's Karafka integration is active, the `LoggerListener` logs this warning once through `Karafka.logger`, at `warn` level, on the first job it processes:

    ```text
    dd-trace-rb Karafka integration is active together with the Karafka Datadog LoggerListener. Both trace consumer jobs, which duplicates spans. Use only one of them.
    ```

## New Relic Metrics

Karafka includes a New Relic metrics listener that publishes consumer, worker and librdkafka metrics as New Relic custom metrics with `NewRelic::Agent.record_metric`. The New Relic agent aggregates each metric (min, max, average and count) over its reporting interval.

The listener requires the `newrelic_rpm` gem with a configured agent. Karafka does not load it by default:

```ruby
# First configure your app in karafka.rb
class KarafkaApp < Karafka::App
  setup do |config|
    # setup goes here...
  end
end

# require the New Relic metrics listener as it is not loaded by default
require 'karafka/instrumentation/vendors/new_relic/metrics_listener'

# Subscribe with your listener to Karafka and you should be ready to go!
Karafka.monitor.subscribe(
  Karafka::Instrumentation::Vendors::NewRelic::MetricsListener.new
)
```

The listener publishes all metrics under `Custom/{namespace}/`, with `karafka` as the default namespace. To use a different namespace, set it in the setup block:

```ruby
Karafka.monitor.subscribe(
  Karafka::Instrumentation::Vendors::NewRelic::MetricsListener.new do |config|
    config.namespace = 'my_app'
  end
)
```

You can query the metrics with the New Relic metric timeslice API or use them in custom dashboard widgets. For the full list of published metrics and their names, see the [listener source code](https://github.com/karafka/karafka/blob/master/lib/karafka/instrumentation/vendors/new_relic/metrics_listener.rb).

!!! note "Context Is Part of the Metric Name"

    New Relic custom metrics do not support tags. The listener puts the context (consumer group, topic, partition and broker) into the metric name. For example, the stored consumer lag of partition `0` of the `orders` topic in the `app` consumer group is `Custom/karafka/consumer.lags.app.orders.0`.

### Customizing librdkafka Statistics Metrics

The `rd_kafka_metrics` setting holds the librdkafka statistics that the listener publishes on each `statistics.emitted` event. Metrics with the `_d` suffix in their statistics key (for example `rxmsgs_d`) are deltas that Karafka computes, not raw librdkafka values. To publish only the metrics you need, provide your own list:

```ruby
Karafka.monitor.subscribe(
  Karafka::Instrumentation::Vendors::NewRelic::MetricsListener.new do |config|
    # Only report the stored consumer lag per topic partition
    config.rd_kafka_metrics = [
      Karafka::Instrumentation::Vendors::NewRelic::MetricsListener::RdKafkaMetric.new(
        :topics, 'consumer.lags', 'consumer_lag_stored'
      )
    ]
  end
)
```

Each `RdKafkaMetric` takes a scope (`:root`, `:brokers` or `:topics`), the metric name and the location of the value in the statistics. As with the [Datadog listener](#disabling-specific-event-handlers), you can subclass the listener and override its `#on_*` methods to stop publishing metrics of a given event.

## Kubernetes

Kubernetes is an open-source platform for automating the deployment and management of containerized applications. For integrating Karafka with Kubernetes, including liveness and readiness probe setup, detailed guidance is provided in the [Deployment section](Infrastructure-Deployment#kubernetes).

## OpenTelemetry

!!! note "WaterDrop Needs Its Own Instrumentation Layer"

    WaterDrop has a separate instrumentation layer that you need to enable if you want to monitor both the consumption and production of messages. You can use the same approach as Karafka and WaterDrop share the same core monitoring library.

You can trace an event without the `#in_span` block of the OpenTelemetry tracer. Open a span with `Tracer#start_span` on the "before" event, for example `consumer.consume`. To make the span current, pass `OpenTelemetry::Trace.context_with_span(span)` to `OpenTelemetry::Context.attach`, which returns a token. On the matching "after" event, for example `consumer.consumed`, close the span with `Span#finish` and pass the token to `OpenTelemetry::Context.detach`. When `#consume` raises, Karafka does not publish `consumer.consumed`: close the span on the `error.occurred` event of type `consumer.consume.error` instead.

Another way is to subclass the default `Monitor` and run the traced events inside the `#in_span` block of the OpenTelemetry tracer. Below is an example that traces the `consumer.consumed` event. You can use this approach to trace any events Karafka publishes:

```ruby
class MonitorWithOpenTelemetry < ::Karafka::Instrumentation::Monitor
  # Events we want to trace with OpenTelemetry
  TRACEABLE_EVENTS = %w[
    consumer.consumed
  ].freeze

  def instrument(event_id, payload = EMPTY_HASH, &block)
    # Always run super, so the default instrumentation pipeline works
    return super unless TRACEABLE_EVENTS.include?(event_id)

    # If event is trackable, run it inside the opentelemetry tracer
    MyAppTracer.in_span(
      "karafka.#{event_id}",
      attributes: extract_attributes(event_id, payload)
    ) { super }
  end

  private

  # Enrich the telemetry with custom attributes information
  def extract_attributes(event_id, payload)
    payload_caller = payload[:caller]

    case event_id
    when 'consumer.consumed'
      {
        'topic' => payload_caller.topic.name,
        'consumer' => payload_caller.class.to_s
      }
    else
      raise ArgumentError, event_id
    end
  end
end
```

Once created, assign it using the `config.monitor` setting:

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    config.monitor = MonitorWithOpenTelemetry.new
  end
end
```

## Example Listener with Errbit/Airbrake Support

Here is a simple example of a listener used to handle errors logging into Airbrake/Errbit.

```ruby
# Example Airbrake/Errbit listener for error notifications in Karafka
module AirbrakeListener
  def on_error_occurred(event)
    Airbrake.notify(event[:error])
  end
end
```

## Publishing Karafka and WaterDrop notifications events using `ActiveSupport::Notifications`

If you already use `ActiveSupport::Notifications` for notifications event tracking, you may also want to pipe all the Karafka and WaterDrop notifications events there.

To do so, subscribe to all Karafka and WaterDrop events and publish those events via `ActiveSupport::Notifications`:

```ruby
# Karafka subscriptions piping
::Karafka::Instrumentation::Notifications::EVENTS.each do |event_name|
  ::Karafka.monitor.subscribe(event_name) do |event|
    # Align with ActiveSupport::Notifications default naming convention
    as_event_name = (event_name.split('.').reverse << 'karafka').join('.')

    # Instrument via ActiveSupport
    ::ActiveSupport::Notifications.instrument(as_event_name, **event.payload)
  end
end
```

```ruby
# WaterDrop subscriptions piping
::WaterDrop::Instrumentation::Notifications::EVENTS.each do |event_name|
  ::Karafka.producer.subscribe(event_name) do |event|
    # Align with ActiveSupport::Notifications default naming convention
    as_event_name = (event_name.split('.').reverse << 'waterdrop').join('.')

    ::ActiveSupport::Notifications.instrument(as_event_name, **event.payload)
  end
end
```

Once that is done, you can subscribe directly to the events published there:

```ruby
# Note that the events naming is reverted to follow ActiveSupport::Notifications conventions
ActiveSupport::Notifications.subscribe('consumed.consumer.karafka') do |event|
  Rails.logger.info "[consumer.consumed]: #{event.inspect}"
end
```

!!! note "Each Producer Has Its Own Instrumentation"

    Each Karafka producer has its instrumentation instance, so if you use more producers, you need to pipe each of them independently.

## Monitor Wrapping and Replacement

Karafka's monitor can be replaced or wrapped to add custom instrumentation while preserving core functionality. Use this when a tracing, metrics, or error tracking tool needs the instrumented code to run inside a block. For tracing without a block, you can open a span on a "before" event and close it on the matching "after" event, as the [OpenTelemetry](#opentelemetry) section shows.

```ruby
class CustomMonitor < ::Karafka::Instrumentation::Monitor
  # Events where we want custom handling
  INTERCEPTED_EVENTS = %w[
    consumer.consume
    consumer.consumed
    connection.listener.fetch_loop
  ].freeze

  def instrument(event_id, payload = EMPTY_HASH, &block)
    return super unless INTERCEPTED_EVENTS.include?(event_id)

    # Pre-processing
    MyLogger.info("Starting #{event_id}")

    # Maintain core functionality
    super
  ensure
    # Post-processing (runs even after errors)
    MyMetrics.increment("karafka.#{event_id}")
  end
end

# Use custom monitor
class KarafkaApp < Karafka::App
  setup do |config|
    config.monitor = CustomMonitor.new
  end
end
```

Such a custom monitor will intercept specific events while delegating to the parent monitor to maintain framework functionality. This pattern enables proper error handling, cleanup, and integration with external monitoring systems that require execution to be wrapped in a block.

!!! warning "Avoid Calling `super` Multiple Times in Custom Monitors"

    When overriding Karafka’s instrumentation monitor (`Karafka::Instrumentation::Monitor`), it is crucial **not** to invoke `super` more than once within the `#instrument` method. Calling `super` multiple times will cause the original wrapped block of code to execute repeatedly. This can lead to severe and unintended side-effects, such as duplicated message processing, incorrect consumption behaviors, and unexpected logic execution. Always ensure your custom monitor calls `super` exactly once per event, guarding against unintended duplicate invocations.

## Implications of Broken Instrumentation listeners/listeners Causing Errors

Instrumentation and monitoring listeners are essential components in Karafka-based applications as they provide insight into the app's performance and behavior. They are critical in collecting metrics, measuring response times, and tracking other performance data. When functioning correctly, they enable efficient identification of issues and performance optimization. However, their malfunctioning could lead to several challenges and problems.

The first significant impact of broken instrumentation and monitoring listeners is the loss of visibility into the application's internal workings. This obscures your understanding of its performance and makes debugging more difficult. Such listeners are instrumental in spotting errors, bottlenecks, and irregular behaviors in your Karafka applications. Their malfunctioning can thus complicate the identifying of the root causes of issues and effective debugging.

Secondly, faulty listeners can adversely affect your Karafka application's performance. Their roles include collecting metrics and measuring response times, among other performance-related tasks. Any malfunctioning might result in missing essential performance bottlenecks, leading to performance degradation like decreased throughput and increased latency.

In specific scenarios, instrumentation errors in the Kafka listener threads can force Karafka into a recovery mode, causing continuous attempts to reconnect to Kafka and triggering rebalances. This can temporarily halt message consumption and impact workload distribution among consumer instances. Furthermore, instrumentation listener errors in worker threads responsible for processing messages might prevent proper acknowledgment of work or cause double processing of messages, resulting in issues like message loss or duplicate processing.

For those using custom instrumentation listeners, it is vital to ensure they are thoroughly tested and not performing heavy or error-prone tasks. These listeners can introduce additional complexity, and maintaining a balance between gathering valuable insights and keeping the listeners lightweight and error-free is essential.

To avert these issues, ensure your Karafka applications' instrumentation and monitoring listeners function correctly.

In conclusion, maintaining the stability, performance, and reliability of Karafka-based applications requires the proper functioning of any custom instrumentation and monitoring listeners.

## See Also

- [Instrumentation Events](Infrastructure-Instrumentation-Events) - Complete reference of all available instrumentation events
- [Deployment](Infrastructure-Deployment) - Setting up liveness probes and health checks in production
- [Web UI Getting Started](Web-UI-Getting-Started) - Visual monitoring and observability with Web UI
- [Enhanced Inline Insights](Pro-Consumer-Groups-Enhanced-Inline-Insights) - Metrics-based processing and monitoring
- [Latency and Throughput](Infrastructure-Latency-and-Throughput) - Performance monitoring and optimization
