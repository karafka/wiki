1. [Why am I seeing `Rdkafka::RdkafkaError (Local: Timed out (timed_out)` error when producing larger quantities of messages?](#why-am-i-seeing-rdkafkardkafkaerror-local-timed-out-timed_out-error-when-producing-larger-quantities-of-messages)
1. [Can I use several producers with different configurations with Karafka?](#can-i-use-several-producers-with-different-configurations-with-karafka)
1. [Is there a way to run Karafka in a producer-only mode?](#is-there-a-way-to-run-karafka-in-a-producer-only-mode)
1. [Why am I getting the `can't alloc thread (ThreadError)` error from the producer?](#why-am-i-getting-the-cant-alloc-thread-threaderror-error-from-the-producer)
1. [Can I intercept WaterDrop messages in tests?](#can-i-intercept-waterdrop-messages-in-tests)
1. [What is the difference between `partition_key` and `key` in the WaterDrop gem?](#what-is-the-difference-between-partition_key-and-key-in-the-waterdrop-gem)
1. [How can I make sure, that `Karafka.producer` does not block/delay my processing?](#how-can-i-make-sure-that-karafkaproducer-does-not-blockdelay-my-processing)
1. [Can `at_exit` be used to close the WaterDrop producer?](#can-at_exit-be-used-to-close-the-waterdrop-producer)
1. [What is the difference between WaterDrop's `max_payload_size` and librdkafka's `message.max.bytes`?](#what-is-the-difference-between-waterdrops-max_payload_size-and-librdkafkas-messagemaxbytes)
1. [Why am I getting `WaterDrop::Errors::ProduceError`, and how can I know the underlying cause?](#why-am-i-getting-waterdroperrorsproduceerror-and-how-can-i-know-the-underlying-cause)
1. [Why does WaterDrop hang when I attempt to close it?](#why-does-waterdrop-hang-when-i-attempt-to-close-it)
1. [What can be done to log why the `produce_sync` has failed?](#what-can-be-done-to-log-why-the-produce_sync-has-failed)
1. [Can I use a Karafka producer without setting up a consumer?](#can-i-use-a-karafka-producer-without-setting-up-a-consumer)
1. [Where can I find producer idempotence settings?](#where-can-i-find-producer-idempotence-settings)
1. [Can I use `Karafka.producer` to produce messages that will then be consumed by Active Job jobs?](#can-i-use-karafkaproducer-to-produce-messages-that-will-then-be-consumed-by-active-job-jobs)
1. [Can I use `Karafka.producer` from within Active Job jobs running in the karafka server?](#can-i-use-karafkaproducer-from-within-active-job-jobs-running-in-the-karafka-server)
1. [Do you recommend using the singleton producer in Karafka for all apps/consumers/jobs in a system?](#do-you-recommend-using-the-singleton-producer-in-karafka-for-all-appsconsumersjobs-in-a-system)
1. [Is it acceptable to declare short-living producers in each app/jobs as needed?](#is-it-acceptable-to-declare-short-living-producers-in-each-appjobs-as-needed)
1. [What are the consequences if you call a `#produce_async` and immediately close the producer afterward?](#what-are-the-consequences-if-you-call-a-produce_async-and-immediately-close-the-producer-afterward)
1. [Is it problematic if a developer creates a new producer, calls `#produce_async`, and then closes the producer whenever they need to send a message?](#is-it-problematic-if-a-developer-creates-a-new-producer-calls-produce_async-and-then-closes-the-producer-whenever-they-need-to-send-a-message)
1. [Could the async process remain open somewhere, even after the producer has been closed?](#could-the-async-process-remain-open-somewhere-even-after-the-producer-has-been-closed)
1. [Could a single producer be saturated, and if so, what kind of max rate of message production would be the limit?](#could-a-single-producer-be-saturated-and-if-so-what-kind-of-max-rate-of-message-production-would-be-the-limit)
1. [How does the batching process in WaterDrop work?](#how-does-the-batching-process-in-waterdrop-work)
1. [Can you control the batching process in WaterDrop?](#can-you-control-the-batching-process-in-waterdrop)
1. [How can I namespace messages for producing in Karafka?](#how-can-i-namespace-messages-for-producing-in-karafka)
1. [Does librdkafka queue messages when using WaterDrop's `#produce_sync` method?](#does-librdkafka-queue-messages-when-using-waterdrops-produce_sync-method)
1. [How reliable is the WaterDrop async produce? Will messages be recovered if the Karafka process dies before producing the message?](#how-reliable-is-the-waterdrop-async-produce-will-messages-be-recovered-if-the-karafka-process-dies-before-producing-the-message)
1. [Will WaterDrop start dropping messages upon librdkafka buffer overflow?](#will-waterdrop-start-dropping-messages-upon-librdkafka-buffer-overflow)
1. [Is there any way to measure message sizes post-compression in WaterDrop?](#is-there-any-way-to-measure-message-sizes-post-compression-in-waterdrop)
1. [What are some good default settings for sending large "trace" batches of messages for load testing?](#what-are-some-good-default-settings-for-sending-large-trace-batches-of-messages-for-load-testing)
1. [Is it worth pursuing transactions for a low throughput but high-importance topic?](#is-it-worth-pursuing-transactions-for-a-low-throughput-but-high-importance-topic)
1. [Does the WaterDrop producer retry to deliver messages after errors such as `librdkafka.error` and `librdkafka.dispatch_error`, or are the messages lost?](#does-the-waterdrop-producer-retry-to-deliver-messages-after-errors-such-as-librdkafkaerror-and-librdkafkadispatch_error-or-are-the-messages-lost)
1. [In a Rails request, can I produce a message asynchronously, continue the request, and block at the end to wait for the produce to finish?](#in-a-rails-request-can-i-produce-a-message-asynchronously-continue-the-request-and-block-at-the-end-to-wait-for-the-produce-to-finish)
1. [Why do I see WaterDrop error events but no raised exceptions in sync producer?](#why-do-i-see-waterdrop-error-events-but-no-raised-exceptions-in-sync-producer)
1. [What's the difference between `key` and `partition_key` in WaterDrop?](#whats-the-difference-between-key-and-partition_key-in-waterdrop)
1. [How can I distinguish between sync and async producer errors in the `error.occurred` notification?](#how-can-i-distinguish-between-sync-and-async-producer-errors-in-the-erroroccurred-notification)
1. [Why am I seeing paired `disconnect (after ~600000ms in state UP)` and `msg_timed_out` errors on MSK or other managed Kafka?](#why-am-i-seeing-paired-disconnect-after-600000ms-in-state-up-and-msg_timed_out-errors-on-msk-or-other-managed-kafka)
1. [Why did my producer start timing out right after upgrading EC2 instance types?](#why-did-my-producer-start-timing-out-right-after-upgrading-ec2-instance-types)
1. [How do I produce messages to a secondary Kafka cluster?](#how-do-i-produce-messages-to-a-secondary-kafka-cluster)

## Why am I seeing `Rdkafka::RdkafkaError (Local: Timed out (timed_out)` error when producing larger quantities of messages?

If you are seeing following error:

```ruby
Rdkafka::RdkafkaError (Local: Timed out (timed_out)
```

It may mean one of four things:

1. High probability: Broker cannot keep up with the produce rate.
1. High probability if you use `partition_key`: Broker is temporarily overloaded and cannot return the topic metadata, and WaterDrop has no known partition count for this topic. In this case, WaterDrop raises `WaterDrop::Errors::ProduceError` with `Rdkafka::Producer::PartitionCountError` as its `#cause`, an `Rdkafka::RdkafkaError` with the `timed_out` code. Once WaterDrop knows the count, it keeps it when a refresh fails on a transient error. See [Partition Key](WaterDrop-Usage#partition-key).
1. Low probability: Slow network connection.
1. Low probability: SSL configuration issue. In this case, no messages would reach the broker.

WaterDrop dispatches messages to `librdkafka` and `librdkafka` constructs message sets out of it. By default, it does it every five milliseconds. If you are producing messages fast, it may become inefficient for Kafka because it has to deal with separate incoming message sets and needs to keep up. Consider increasing the `queue.buffering.max.ms`, so the batches are constructed less often and are bigger.

Additionally, you may also:

- Produce smaller batches using `#produce_many_sync`. It waits for the delivery of all its messages before it returns, so each batch finishes before the next one starts.
- Establish a limit on how many messages you want to dispatch at once. This will prevent you from scenarios where you accidentally flush too much. If you dispatch based on an array of samples, you can do it that way:

```ruby
data_to_dispatch.each_slice(2_00) do |data_slice|
  Karafka.producer.produce_many_sync(data_slice)
end
```

## Can I use several producers with different configurations with Karafka?

**Yes**. You can create as many producers as you want using [WaterDrop API](WaterDrop-Getting-Started) directly:

```ruby
producer = WaterDrop::Producer.new do |config|
  config.deliver = true
  config.kafka = {
    'bootstrap.servers': 'localhost:9092',
    'request.required.acks': 1
  }
end
```

and you can use them.

There are a few things to keep in mind, though:

1. Producers should be long-lived.
1. Producers should be closed before the process shutdown to ensure proper resource finalization.
1. You need to instrument each producer using the WaterDrop instrumentation API.
1. Karafka itself uses the `Karafka#producer` internal reasons such as error tracking, DLQ dispatches, and more. This means that the default producer instance should be configured to operate within the scope of Karafka's internal functionalities.

## Is there a way to run Karafka in a producer-only mode?

Yes, it is possible to run Karafka in producer-only mode. Karafka will not consume any messages from Kafka in this mode but only produce messages to Kafka.

To run Karafka in producer-only mode, do not define any topics for consumption or set all of them as inactive:

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    # ...
  end

  routes.draw do
    # Leave this empty or set `active false` for all the topics
  end
end
```

With this configuration, Karafka will not create any consumer groups and will only initialize the `Karafka.producer`.

With this configuration, you will not be able to start `karafka server` but you will be able to access `Karafka.producer` from other processes like Puma or Sidekiq.

## Why am I getting the `can't alloc thread (ThreadError)` error from the producer?

If you see this error from your Ruby process that is **not** a running Karafka process, you did not close the producer before finishing the process.

It is recommended to **always** run `Karafka.producer.close` before finishing processes like rake tasks, Puma server, or Sidekiq, so Karafka producer has a chance to dispatch all pending messages and gracefully close.

You can read more about producer shutdown [here](Basics-Producing-Messages#producer-shutdown).

## Can I intercept WaterDrop messages in tests?

**Yes**. You need to configure WaterDrop producer to use the `karafka-testing` spec dummy client:

```ruby
require 'karafka/testing/errors'
require 'karafka/testing/spec_producer_client'

RSpec.describe MyTestedLib do
  subject(:my_lib) { described_class.new }

  let(:karafka_producer_client) { Karafka::Testing::SpecProducerClient.new(self) }

  before do
    allow(MY_KARAFKA_PRODUCER).to receive(:client).and_return(karafka_producer_client)
  end

  it 'expect to dispatch one message' do
    my_lib.do_something

    expect(karafka_producer_client.messages.count).to eq(1)
  end
end
```

You can find the `SpecProducerClient` API [here](https://karafka.io/docs/code/karafka-testing/Karafka/Testing/SpecProducerClient.html).

## What is the difference between `partition_key` and `key` in the WaterDrop gem?

In the WaterDrop gem, `partition_key` and `key` are two distinct options that can be used to set message keys, but they have different purposes and work slightly differently.

- `partition_key` is used to determine the partition to which a message is sent and computes the destination partition in the Ruby process using the configured `partitioner` algorithm. The partitioner calculates a hash value based on the partition_key value and uses this hash value to select a partition for the message. For this, WaterDrop reads the topic partition count inline from a process-wide cache (see [Partition Key](WaterDrop-Usage#partition-key)).
- `key` is an optional property that can be set for a message. The Kafka broker uses the message key for log compaction, which ensures that only the latest message for a specific key is retained in the topic. Unless partition is explicitly provided via `partition` or `partition_key`, the `key` value will also be used for partition assignment.

## How can I make sure, that `Karafka.producer` does not block/delay my processing?

To ensure that Karafka.producer does not block or delay your processing, you can use the `produce_async` and `produce_many_async`. These methods only block the execution flow if the underlying `librdkafka` queue is full.

By default, if the queue is full, Karafka will enter a backoff state and wait for a specified time before retrying. The `wait_backoff_on_queue_full` and `wait_timeout_on_queue_full` settings in your Karafka configuration file control this behavior. If you want to disable the waiting behavior altogether, you can set the `wait_on_queue_full` option to `false`.

Additionally, you can adjust the `message.timeout.ms` setting in `librdkafka` settings to potentially ignore the delivery handles of produced messages. By appropriately setting this value, you can reduce the time spent waiting for delivery confirmation, thus avoiding potential delays in your processing pipeline.

When `wait_on_queue_full` is disabled and the queue becomes full, the producer raises `WaterDrop::Errors::ProduceError` with the queue full error as its `#cause`. You can rescue and ignore it if you do not want it to disrupt the execution flow of your program.

Here is an example of how you can use `produce_async` and handle the exception:

```ruby
begin
  Karafka.producer.produce_async(topic: topic, payload: payload)
rescue WaterDrop::Errors::ProduceError => e
  cause = e.cause
  raise unless cause.is_a?(Rdkafka::RdkafkaError) && cause.code == :queue_full
end
```

If you aim for maximum performance in your Karafka application, you can disable metrics collection by setting the `statistics.interval.ms` configuration to `0`. Doing so effectively disables the collection and emission of statistics data. This can be beneficial in scenarios where every bit of performance matters and you want to minimize any overhead caused by metric aggregation. Producer error visibility in the Karafka Web UI is unaffected: the error callback is registered independently of the statistics callback, so disabling statistics does not disable producer-error reporting, including errors from background threads. Other Web UI data that is derived from statistics, such as throughput and topic-level metrics, will be missing or incomplete when statistics are disabled.

## Can `at_exit` be used to close the WaterDrop producer?

`at_exit` is a Ruby method that allows you to register a block of code to be executed when the program is about to exit. It can be used for performing cleanup tasks or finalizing resources. However, using `at_exit` to close the WaterDrop producer in Karafka is not recommended.

Instead of relying on `at_exit`, it is generally better to handle the cleanup and proper closing of the WaterDrop producer explicitly in your code. For example, you can use signal handlers from other Ruby libraries like Sidekiq or Puma.

You can read more about this [here](Basics-Producing-Messages#producer-shutdown).

## What is the difference between WaterDrop's `max_payload_size` and librdkafka's `message.max.bytes`?

WaterDrop's `max_payload_size` and librdkafka's `message.max.bytes` are both settings related to message size in Kafka, but they play distinct roles and operate at different stages.

WaterDrop's `max_payload_size` is a configuration parameter employed for internal validation within the WaterDrop producer library. This setting is used to limit the size of the messages before they are produced. If a message exceeds the `max_payload_size`, an error is raised, preventing the message from being produced. This setting helps ensure that you do not send messages larger than intended.

On the other hand, librdkafka's `message.max.bytes` configuration is concerned with the Kafka protocol's message size. It represents the maximum permissible size of a message in line with the Kafka protocol, and the librdkafka library validates it. It determines the maximum size of a ProduceRequest in Kafka.

It is advisable to align these two settings to maintain consistency between the maximum payload size defined by WaterDrop and the Kafka protocol. To ensure that larger-than-expected messages are not accepted, it is beneficial to set the `max_payload_size` in WaterDrop. And for `message.max.bytes` in librdkafka, you might want to set it to the same value or even higher, bearing in mind its role in the Kafka protocol.

There are a few nuances to be aware of, which are often seen as "edge cases." One notable aspect is that the producer checks the uncompressed size of a message against the `message.max.bytes` setting while the broker validates the compressed size.

Another noteworthy point is that if you set `message.max.bytes` to a low yet acceptable value, it could affect the batching process of librdkafka. Specifically, librdkafka might not be able to build larger message batches, leading to data being sent in much smaller batches, sometimes even as small as a single message. This could consequently limit the throughput.

A detailed discussion on this topic can be found on this [GitHub thread](https://github.com/confluentinc/librdkafka/issues/3246). This discussion remains open, indicating this topic's complexity and continuous exploration.

Lastly, while the term `message.max.bytes` may not be intuitively understandable, its role in managing message size within the Kafka ecosystem is crucial.

## Why am I getting `WaterDrop::Errors::ProduceError`, and how can I know the underlying cause?

The specifics of why you are encountering this error will depend on the context of your use of WaterDrop and Kafka. Here are some possible causes:

- Kafka is not running or unreachable: Ensure that Kafka is running and accessible from your application. If your application is running in a different environment (e.g., Docker, a different server, etc.), ensure there are no networking issues preventing communication.

- Invalid configuration: Your WaterDrop and/or Kafka configuration may be incorrect. This could involve things like incorrect broker addresses, authentication details, etc.

- Kafka topic does not exist: If you are trying to produce to a topic that does not exist, and if topic auto-creation is not enabled in your Kafka settings, the message production will fail.

- Kafka cluster is overloaded or has insufficient resources: If Kafka is not able to handle the volume of messages being produced, this error may occur.

- Kafka cluster is in a remote location with significant latency: Apache Kafka is designed to handle high-volume real-time data streams with low latency. If your Kafka cluster is located in a geographically distant location from your application or the network connectivity between your application and the Kafka cluster could be better, you may experience high latency. This can cause a variety of issues, including `WaterDrop::Errors::ProduceError`.

- Access Control Lists (ACLs) misconfiguration: ACLs control the permissions for Kafka resources; incorrect configurations might prevent messages from being produced or consumed. To diagnose, verify your Kafka ACLs settings to ensure your producer has the correct permissions for the operations it is trying to perform.

When you receive the `WaterDrop::Errors::ProduceError` error, you can check the underlying cause by invoking the `#cause` method on the received error:

```ruby
error = nil

begin
  Karafka.producer.produce_sync(topic: 'topic', payload: 'payload')
rescue WaterDrop::Errors::ProduceError => e
  error = e
end

puts error.cause

#<Rdkafka::AbstractHandle::WaitTimeoutError: Waiting for delivery timed out after 5 seconds>
```

In the case of the `WaitTimeoutError`, the message may actually be delivered but in a more extended time because of the network or other issues. Always instrument your producers to ensure that you are notified about errors occurring in Karafka and WaterDrop internal background threads as well.

The exact cause can often be determined by examining the error message and stack trace accompanying the `WaterDrop::Errors::ProduceError`. Also, check the Kafka logs for more information. If the error message or logs are not clear, you should debug your code or configuration to identify the problem.

If you are having trouble sending messages, a good debugging step is to set up a new producer with a shorter `message.timeout.ms` kafka setting. This means `librdkafka` will not keep retrying for long, and you will see the main issue faster.

```ruby
# Create a producer configuration based on the Karafka one
producer_kafka_cfg = ::Karafka::Setup::AttributesMap.producer(
  Karafka::App.config.kafka.dup
)

# Set the message timeout to five seconds to get the underlying error fast
producer_kafka_cfg[:'message.timeout.ms'] = 5_000

# Build a producer
producer = ::WaterDrop::Producer.new do |p_config|
  p_config.kafka = producer_kafka_cfg
  p_config.logger = Karafka::App.config.logger
end

# Print all async errors details
producer.monitor.subscribe('error.occurred') do |event|
  p event
  p event[:error]
end

# Try to dispatch message to the topic with which you have problem
#
# Please note, that we use `#produce_async` here and wait.
# That's because we do not want to crash the execution but instead wait on
# the async error to appear.
producer.produce_async(
  topic: 'problematic_topic',
  payload: 'test'
)

# Wait for the async error (if any)
# librdkafka will give up after 5 seconds, so this should be more than enough
sleep(30)
```

## Why does WaterDrop hang when I attempt to close it?

WaterDrop works so that when the producer is requested to be closed, it triggers a process to flush out all the remaining messages in its buffers. The process is synchronous, meaning that it will hold the termination of the application until all the messages in the buffer are either delivered successfully or evicted from the queue.

If Kafka is down, WaterDrop will still attempt to wait before closing for as long as there is even a single message in the queue. This waiting time is governed by the `message.timeout.ms` setting in the Kafka configuration. This setting determines how long the `librdkafka` library should keep the message in the queue and how long it should retry to deliver it. By default, WaterDrop sets this to 150,000ms (150 seconds).

Effectively, this means that if the Kafka cluster is down, WaterDrop will not terminate or give up on delivering the messages until after this default timeout period of 2.5 minutes. This ensures maximum efforts are made to deliver the messages even under difficult circumstances.

If a message is eventually evicted from the queue due to unsuccessful delivery, an error is emitted via the `error.occurred` channel in the WaterDrop's instrumentation bus. This allows developers to catch, handle, and log these events, giving them insight into any issues that might be causing message delivery failures.

In summary, the hanging issue you are experiencing when attempting to close WaterDrop is a designed behavior intended to ensure all buffered messages are delivered to Kafka before the client stops, even if the Kafka cluster is temporarily unavailable.

## What can be done to log why the `produce_sync` has failed?

WaterDrop allows you to listen to all errors that occur while producing messages and in its internal background threads. Things like reconnecting to Kafka upon network errors and others unrelated to producing messages are all available under the `error.occurred` notification key. You can subscribe to this event to make sure that your setup is healthy. It surfaces problems that would otherwise go unnoticed as long as messages are delivered:

```ruby
Karafka.producer.monitor.subscribe('error.occurred') do |event|
  error = event[:error]

  p "WaterDrop error occurred: #{error}"
end

# Run this code without Kafka cluster
loop do
  Karafka.producer.produce_async(topic: 'events', payload: 'data')

  sleep(1)
end

# After you stop your Kafka cluster, you will see a lot of those:
#
# WaterDrop error occurred: Local: Broker transport failure (transport)
#
# WaterDrop error occurred: Local: Broker transport failure (transport)
```

It is also recommended to check if the standard `LoggerListener` is enabled for the producer in your `karafka.rb`:

```ruby
Karafka.producer.monitor.subscribe(
  WaterDrop::Instrumentation::LoggerListener.new(Karafka.logger)
)
```

!!! note "`error.occurred` Also Captures librdkafka Errors"

    `error.occurred` will also include any errors originating from `librdkafka` for synchronous operations, including those that are raised back to the end user.

## Can I use a Karafka producer without setting up a consumer?

Yes, it is possible to use a Karafka producer without a consumer in two ways:

1. You can use WaterDrop, a standalone Karafka component for producing Kafka messages. WaterDrop was explicitly designed for use cases where only message production is required, with no need for consumption.

1. Alternatively, if you have Karafka already in your application, avoid running the `karafka server` command, as it will not make sense without any topics to consume. You can run other processes and produce messages from them. In scenarios like that, there is no need to define any routes. `Karafka#producer` should operate without any problems.

Remember, if you are using Karafka without a consumer and encounter errors, ensure your consumer is set to inactive (active false), and refrain from running commands that necessitate a consumer, such as karafka server.

## Where can I find producer idempotence settings?

They are located in the WaterDrop wiki [idempotence section](WaterDrop-Configuration#idempotence).

## Can I use `Karafka.producer` to produce messages that will then be consumed by Active Job jobs?

You cannot use `Karafka#producer` to produce messages that will then be consumed by Active Job jobs. The reason is that when integrating Active Job with Karafka, you should use Active Job's scheduling API, specifically `Job.perform_later`, and not the Karafka producer methods.

Attempting to use the Karafka producer to send messages for Active Job consumption results in mismatches and errors. Karafka's Active Job integration has its way of handling messages internally, and how those messages look and what is being sent is abstracted away from the developer. The developer's responsibility is to stick with the Active Job APIs.

When you want to consume a message produced by an external source, it is not the domain of Active Job anymore. That would be regular Karafka consuming, which is different from job scheduling and execution with Active Job.

## Can I use `Karafka.producer` from within Active Job jobs running in the karafka server?

**Yes**, any Active Job job running in the karafka server can access and use the `Karafka.producer`.

## Do you recommend using the singleton producer in Karafka for all apps/consumers/jobs in a system?

Yes, unless you use transactions. In that case, you can use a connection pool. Using a long-living pool is fine.

## Is it acceptable to declare short-living producers in each app/jobs as needed?

It is not recommended to have a short-lived producer or per job class (e.g., 20 job classes and 20 producers). Instead, create producers that vary with usage or settings, not per class.

## What are the consequences if you call a `#produce_async` and immediately close the producer afterward?

No consequences. WaterDrop will wait until it is delivered because it knows the internal queue state.

## Is it problematic if a developer creates a new producer, calls `#produce_async`, and then closes the producer whenever they need to send a message?

**Yes**, this is problematic. WaterDrop producers are designed to be long-lived. Creating short-lived Kafka connections can be expensive.

## Could the async process remain open somewhere, even after the producer has been closed?

No.

## Could a single producer be saturated, and if so, what kind of max rate of message production would be the limit?

This depends on factors like your cluster, number of topics, number of partitions, and how and where you send the messages. However, you can get up to 100k messages per second from a single producer instance.

## How does the batching process in WaterDrop work?

librdkafka batches messages under the hood and produces them in groups. WaterDrop hands each message to librdkafka right away. It keeps messages itself only when you call `#buffer` or `#buffer_many` (see [Buffering](WaterDrop-Usage#buffering)). librdkafka has an internal queue limit you can set. When that queue is full, WaterDrop backs off and retries for up to `wait_timeout_on_queue_full` (10 seconds by default), then raises `WaterDrop::Errors::ProduceError` with the queue full error as its `#cause`. Set `wait_on_queue_full` to `false` to raise on the first full queue.

## Can you control the batching process in WaterDrop?

librdkafka batches the requests automatically. WaterDrop waits on queue full errors by default; set `wait_on_queue_full` to `false` to raise instead. The general approach is to produce in batches (or in transactions) and wait on batches or finalize a transaction.

## How can I namespace messages for producing in Karafka?

You can namespace messages topics for producing automatically in Karafka by using the [middleware in WaterDrop](WaterDrop-Middleware) to transform the destination topics.

## Does librdkafka queue messages when using WaterDrop's `#produce_sync` method?

Yes, librdkafka does queue messages internally. Even when WaterDrop does not use additional queues to accumulate messages before passing them to librdkafka, librdkafka maintains an internal queue. This queue is used to build message batches that are dispatched to the appropriate brokers.

By default, librdkafka flushes this internal queue every `5` milliseconds. This means that when you call `#produce_sync`, the message is moved to librdkafka's internal queue, flushed within this 5ms window. The synchronous produce call waits for the result of this flush.

WaterDrop also manages buffer overflows for this internal queue in synchronous and asynchronous modes. It backs off and retries, and once the queue has space librdkafka accepts the message for delivery. If the queue is still full when `wait_timeout_on_queue_full` passes, it raises `WaterDrop::Errors::ProduceError`. With `wait_on_queue_full` set to `false` it raises at once.

## How reliable is the WaterDrop async produce? Will messages be recovered if the Karafka process dies before producing the message?

The WaterDrop async produce is not reliable in terms of message recovery if the Karafka process dies before producing the message. If the process is killed while a message is being sent to Kafka, the message can be lost. The broker may have written it before the kill, so you cannot tell afterwards whether it reached Kafka. This applies to both asynchronous and synchronous message production. This, however, is not specific to Kafka. SQL database transactions in the middle of being sent will also be interrupted, as will any other type of communication that did not finish.

For improved performance and reliability, you might want to consider using the Karafka transactional producer. This feature can enhance the efficiency and robustness of your message production workflow.

## Will WaterDrop start dropping messages upon librdkafka buffer overflow?

By default, WaterDrop will not drop messages when the librdkafka buffer overflows. Instead, it has a built-in mechanism to handle such situations by backing off and retrying the message production.

When WaterDrop detects that the librdkafka queue is full, an exception will not be immediately raised. Instead, it waits for a specified amount of time before attempting to resend the message. This backoff period allows librdkafka to dispatch previously buffered messages, freeing up space in the queue. During this waiting period, an error is logged in the `error.occurred` notification pipeline. While this error is recoverable, frequent occurrences might indicate underlying issues that need to be addressed.

If the queue is still full when `wait_timeout_on_queue_full` (10 seconds by default) passes, WaterDrop raises `WaterDrop::Errors::ProduceError` with the queue full error as its `#cause`. The message is not produced.

This behavior can be aligned by changing appropriate configuration settings.

## Is there any way to measure message sizes post-compression in WaterDrop?

WaterDrop does not report the size of a single message after compression.

The librdkafka statistics that WaterDrop emits through [`statistics.emitted`](WaterDrop-Instrumentation-Events) give you two values that reflect compression. The topic `batchsize` window holds rolling statistics over the sizes of produced batches after compression: minimum, maximum, average and percentiles. The broker `txbytes` counter counts all bytes sent to that broker. Neither is per message or per partition. The partition `txbytes` counter sums key and payload sizes before compression, so it does not show what compression saved. See [librdkafka statistics](Librdkafka-Statistics) for the fields.

## What are some good default settings for sending large "trace" batches of messages for load testing?

You can use the `#produce_many_sync` method to send large batches of messages, as it tends to avoid buffer overflows and performs well even with default settings. You might also want to increase the `queue.buffering.max.ms` setting. Consider dispatching multi-partition messages to delegate faster if you have a larger cluster.

## Is it worth pursuing transactions for a low throughput but high-importance topic?

Yes, for low throughput but high-importance topics, it is advisable to use transactions. Transactions ensure that operations are tied together and can be managed atomically, reducing the risk of data inconsistency. Even though the finalization of a transaction is synchronous, it provides an additional layer of reliability for critical data flows.

## Does the WaterDrop producer retry to deliver messages after errors such as `librdkafka.error` and `librdkafka.dispatch_error`, or are the messages lost?

It depends on the type of error. librdkafka retries intermediate errors, such as network issues, until `message.timeout.ms` passes (150 seconds by default in WaterDrop) or the `retries` limit is reached. The delivery then fails with a final `librdkafka.dispatch_error` notification. For final errors like `unknown_partition`, the message is not retried. If a message is purged, a non-transactional producer reports it on `error.occurred`; a transactional producer reports it on `message.purged`.

## In a Rails request, can I produce a message asynchronously, continue the request, and block at the end to wait for the produce to finish?

Yes, you can produce a message asynchronously using WaterDrop. You can get the handler for the async produce and wait on it before the response is returned. This approach ensures that the request continues while the produce happens in parallel. It blocks only at the end to ensure the produce is complete.

## Why do I see WaterDrop error events but no raised exceptions in sync producer?

This behavior is by design and relates to WaterDrop's sophisticated error handling model. Here is why this happens:

1. Retryable vs. Fatal Errors

    - WaterDrop distinguishes between intermediate retryable errors and fatal errors
    - Many errors (like network glitches) are considered retryable
    - These errors are logged but do not necessarily cause the operation to fail

1. Recovery Process

    - As long as a message is not purged from dispatch, WaterDrop will attempt to deliver it
    - If WaterDrop can recover before the message purge time, the produce_sync operation will still succeed
    - Background errors are emitted to inform you about these recovery attempts

1. Why This Matters

    - You want to know about intermediate issues (like socket disconnects) as they might indicate underlying cluster problems
    - However, if WaterDrop successfully recovers and delivers the message, there is no need to raise an exception
    - The operation ultimately succeeded from the user's perspective

For example, if there is a temporary network disconnection:

1. The error event is emitted and logged
1. WaterDrop reestablishes the connection
1. The message is successfully delivered
1. No exception is raised because the operation ultimately succeeded

For more detailed information about WaterDrop's error handling model, refer to [this](WaterDrop-Error-Handling) documentation.

## What's the difference between `key` and `partition_key` in WaterDrop?

When producing messages with WaterDrop, you have the option to specify both a `key` and a `partition_key`:

```ruby
# Using both key and partition_key
producer.produce_async(
  topic: 'orders',
  payload: order.to_json,
  key: order.id.to_s,
  partition_key: order.customer_id.to_s
)
```

These two parameters serve different purposes:

### Key

The `key` parameter sets the actual Kafka message key stored with the message. This key:

- Is used by Kafka for log compaction (if enabled on the topic)
- Can be accessed by consumers when processing the message
- Is included in the message payload that gets stored in Kafka

### Partition Key

The `partition_key` parameter is only used to determine which partition the message should be sent to. It:

- Is used solely for the partitioning algorithm
- Is not stored with the message in Kafka
- Allows you to control message distribution across partitions without affecting the message key
- Needs the topic partition count, which WaterDrop reads inline from a process-wide cache (see [Partition Key](WaterDrop-Usage#partition-key))

When only `key` is provided, WaterDrop uses it for both purposes - as the stored message key and for partition determination. When both are specified, `partition_key` precedes partition selection, while `key` is still stored with the message.

This separation is particularly useful when:

- You need messages with different keys to end up in the same partition (for ordering)
- You want to use a different attribute for partition selection than what makes sense as a logical message key
- You need to change how messages are partitioned without affecting downstream consumers that rely on the message key

Messages with the same `partition_key` (or `key` if no `partition_key` is specified) are routed to the same partition. This holds as long as the topic's partition count does not change. With `enable.idempotence` set to `true`, they are processed in order within that data subset.

## How can I distinguish between sync and async producer errors in the `error.occurred` notification?

Both `produce_sync` and `produce_async` trigger the same `error.occurred` notification, making it difficult to distinguish between them. Since sync errors are typically already handled with backtraces, you can use WaterDrop's [labeling](WaterDrop-Labeling) feature to differentiate async errors that need special logging. Label your async messages and check for those labels in the error handler to process only async errors. See the [detailed guide](WaterDrop-Labeling#distinguishing-between-sync-and-async-producer-errors) on distinguishing between sync and async producer errors for implementation examples.

## Why am I seeing paired `disconnect (after ~600000ms in state UP)` and `msg_timed_out` errors on MSK or other managed Kafka?

This pattern appears when connections idle long enough to be closed by the broker or by network gear in the path (NLB, NAT gateway, firewall). The healthy `average rtt` in the disconnect entry confirms the network itself was fine while the connection was alive - the clustering at a fixed interval distinguishes this from general network instability.

On MSK, clients in the same VPC (or a peered VPC) connect directly to broker ENIs - no NLB is in the path, and the only idle timeout is the broker's `connections.max.idle.ms` (default: 600 seconds, a graceful TCP FIN). An NLB enters the picture when the cluster is exposed via PrivateLink for cross-account or cross-VPC access. When present, an NLB has its own idle timeout (default: 350 seconds) and also converts the broker's own TCP FIN into a silent close from the client's perspective - the NLB RSTs the server but sends nothing to the client.

There are two distinct failure paths with different log signatures:

- **Broker-side graceful close** (`Receive failed: Disconnected` log, does not pair with `msg_timed_out`): The broker's `connections.max.idle.ms` fires and it sends a TCP FIN. librdkafka detects this promptly on the next read and reconnects. Because the broker only reaps after genuine inactivity (produce activity resets the idle timer), there are no in-flight ProduceRequests at reap time - librdkafka reconnects clean, no drops.
- **Network gear silent drop** (`N request(s) timed out: disconnect` log, pairs with `msg_timed_out`): NLB, NAT gateway, firewall, or - on EC2 Nitro v6 instances - the instance's own ENI silently drops TCP state without sending a FIN or RST. librdkafka believes the socket is live and sends a ProduceRequest on the dead connection. The request stalls until its timeout fires, at which point the message budget may already be exhausted.

If you observe the `request(s) timed out` signature on a deployment where you believe no NLB is present, check for unreported PrivateLink configurations, NAT gateways, or firewalls in the network path - the silent-drop signature is definitive evidence that something in the path is dropping TCP state without a FIN.

**The `min()` rule and why the timeout ordering matters**

librdkafka computes the ProduceRequest timeout as `min(socket.timeout.ms, remaining message.timeout.ms)` for the oldest message in the batch.

With correct ordering (`message.timeout.ms` > `socket.timeout.ms`): `socket.timeout.ms` fires first, the connection is torn down, the message is re-queued with budget remaining, and librdkafka retries. The message survives as a latency spike.

With inverted ordering (`message.timeout.ms` < `socket.timeout.ms`): the message budget is the smaller value. The ProduceRequest consumes the entire budget in one shot with zero headroom for a retry. On a stale socket, drops are structural, not probabilistic.

!!! warning "Always Check the Ordering When Adjusting Either Timeout"

    Increasing `socket.timeout.ms` without raising `message.timeout.ms` proportionally can create or worsen this inversion. Decreasing `message.timeout.ms` without lowering `socket.timeout.ms` has the same effect. Any time you change one, verify that `message.timeout.ms` remains larger than `socket.timeout.ms`. Aim for `message.timeout.ms` to be at least 2-3x `socket.timeout.ms` to leave headroom for the reconnect and retry cycle.

!!! warning "WaterDrop < 2.9.0 Default Inversion"

    Before WaterDrop 2.9.0, `message.timeout.ms` defaulted to 50,000ms while librdkafka's `socket.timeout.ms` defaults to 60,000ms - the inverted case. Every ProduceRequest on a stale socket exhausts the message budget with no retry possible. Upgrade to WaterDrop >= 2.9.0, or explicitly set `message.timeout.ms` above `socket.timeout.ms` on older versions.

!!! note "`msg_timed_out` Means Unconfirmed, Not Necessarily Lost"

    When a ProduceRequest times out, the broker may have already committed the write before the client gave up. Delivery status is **POSSIBLY_PERSISTED** - unconfirmed, not guaranteed lost. Use idempotent or transactional producers if exactly-once semantics are required.

**Fixes**

Enable `socket.keepalive.enable: true` so the OS sends TCP keepalive probes on idle connections. Note that OS keepalive probe intervals default to very long values (Linux `tcp_keepalive_time` defaults to 7200 seconds), which exceeds NLB's 350-second idle timeout. For `socket.keepalive.enable` to detect silent drops before a network intermediary fires, you must also tune the host-level TCP keepalive timers (e.g., `net.ipv4.tcp_keepalive_time`) below that intermediary's idle timeout. `idle_disconnect_timeout` (below) is the more reliable mitigation because it does not depend on OS timer configuration:

```ruby
config.kafka = {
  'socket.keepalive.enable': true
}
```

Use `idle_disconnect_timeout` to proactively recycle the full producer - including the leader connection that librdkafka's `connections.max.idle.ms` never closes - before the broker or network gear reaches its idle timeout. Set it below the **shortest** idle timeout in the path:

```ruby
producer = WaterDrop::Producer.new do |config|
  config.kafka = {
    'bootstrap.servers': ENV['KAFKA_URL'],
    'socket.keepalive.enable': true,
    'connections.max.idle.ms': 240_000
  }

  # MSK broker: 600s. If PrivateLink/NLB is in the path, NLB default is 350s.
  # Set below the shortest idle timeout in your specific deployment.
  config.idle_disconnect_timeout = 300_000  # 5 min - safe for both direct-ENI and NLB paths
end
```

See the [AWS MSK Guide](Infrastructure-AWS-MSK-Guide#idle-connection-reaping) and [WaterDrop Connection Management](WaterDrop-Connection-Management) for further detail.

## Why did my producer start timing out right after upgrading EC2 instance types?

If producing was healthy for months and then suddenly started stalling - each stalled message blocking for as long as your configured `socket.timeout.ms` - with `Timed out N in-flight, 0 retry-queued, 0 out-queue, 0 partially-sent requests` warnings, immediately after switching to a newer EC2 instance type (for example the Graviton `*9g` families), and reverting the instance type makes it disappear, the cause is almost certainly the Nitro v6 idle connection timeout.

EC2 instances built on Nitro v6 reduced the default ENI TCP connection-tracking idle timeout from 432,000 seconds (5 days) to 350 seconds. On older instances, idle Kafka connections were effectively never reaped by the host; on Nitro v6 the ENI silently drops the connection after 350 seconds of inactivity - with no FIN or RST - even for direct, in-VPC traffic with no load balancer in the path. librdkafka keeps using the dead socket, and the next ProduceRequest stalls until `socket.timeout.ms` expires - so the stall lasts as long as that timeout is set (librdkafka's default is 60 seconds).

This bites low-traffic and bursty producers whose connections idle past 350 seconds, which is why it usually surfaces first in QA, staging, or other low-volume environments. Continuously active producers and consumers are typically unaffected.

The fix is the same as for any idle-reaping stall - make the client notice or pre-empt the drop before 350 seconds:

```ruby
producer = WaterDrop::Producer.new do |config|
  config.idle_disconnect_timeout = 300_000  # recycle the full producer before the 350s ENI timeout
  config.kafka = {
    'bootstrap.servers': ENV['KAFKA_URL'],
    'socket.keepalive.enable': true          # plus tune host keepalive timers below 350s (see below)
  }
end
```

Because the OS keepalive timers default to 7,200 seconds, `socket.keepalive.enable` alone is not enough - lower `net.ipv4.tcp_keepalive_time` (AWS recommends 240 seconds) on the host or through Kubernetes pod sysctls. The [AWS MSK Guide](Infrastructure-AWS-MSK-Guide#ec2-nitro-v6-idle-connection-reaping) has the full sysctl recipe, the Kubernetes spec, and the AWS-side `ModifyNetworkInterfaceAttribute` alternative.

## How do I produce messages to a secondary Kafka cluster?

When working with multiple Kafka clusters, `Karafka.producer` always targets the primary cluster. To produce messages to a secondary cluster, create a dedicated WaterDrop producer instance configured for that cluster and use it directly:

```ruby
# Create a producer for the secondary cluster (typically in an initializer)
SECONDARY_CLUSTER_PRODUCER = WaterDrop::Producer.new do |config|
  config.deliver = true
  config.kafka = {
    'bootstrap.servers': 'secondary-cluster.example.com:9092',
    'request.required.acks': 1
  }
end

# Use it to produce messages
SECONDARY_CLUSTER_PRODUCER.produce_async(
  topic: 'events',
  payload: { event: 'user_created' }.to_json
)

# Or synchronously
SECONDARY_CLUSTER_PRODUCER.produce_sync(
  topic: 'events',
  payload: { event: 'user_created' }.to_json
)
```

For detailed configuration and considerations when working with multiple clusters, see the [Multi-Cluster Setup](Infrastructure-Multi-Cluster-Setup) documentation.
