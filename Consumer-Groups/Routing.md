The routing engine provides an interface to describe how messages from all the topics should be received and consumed.

Due to the dynamic nature of Kafka, you can use multiple configuration options; however, only a few are required.

## Routing DSL Organization

Karafka uses consumer groups to subscribe to topics. Each consumer group needs to be subscribed to at least one topic (but you can subscribe with it to as many topics as you want). To replicate this concept in our routing DSL, Karafka allows you to configure settings on two levels:

- settings level - root settings that apply to all topics
- topic level - options that need to be set on a per topic level or overrides to options set on a root level

!!! note "Most Settings Are Optional With Defaults"

    Most of the settings (apart from the `consumer`) are optional. Settings you do not configure take the defaults from the app [configuration](Basics-Configuration).

Karafka provides two ways of defining topics on which you want to listen:

### Single Consumer Group with Multiple Topics Mode

In this mode, Karafka creates a single consumer group to which all the topics belong.

It is recommended for most of the use-cases and can be changed later.

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    # ...
  end

  routes.draw do
    topic :example do
      consumer ExampleConsumer
    end

    topic :example2 do
      consumer Example2Consumer
    end
  end
end
```

### Multiple Consumer Groups Mode

In this mode, each `#consumer_group` block defines a consumer group with the given name, and all topics defined in that block belong to it. Blocks with the same name share one consumer group.

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    # ...
  end

  routes.draw do
    consumer_group :group_name do
      topic :example do
        consumer ExampleConsumer
      end

      topic :example2 do
        consumer ExampleConsumer2
      end
    end

    consumer_group :group_name2 do
      topic :example3 do
        consumer Example2Consumer3
      end
    end
  end
end
```

### Multiple Subscription Groups Mode

Karafka uses a concept called `subscription groups` to organize topics into groups that can be subscribed to Kafka together. This aims to preserve resources to achieve as few connections to Kafka as possible.

Each subscription group connection operates independently in a separate background thread. They do, however, share the workers pool for processing.

By default, all subscription groups defined within one consumer group share its `group.id` and operate within that consumer group.

!!! note "Pro Subscription Group Multiplexing"

    Karafka's Open Source version supports one connection per subscription group without ability to subscribe to the same topic multiple times from the same process. If you want to establish many connections to the same topic from a single process, upgrade to Karafka Pro. [Multiplexing](Pro-Consumer-Groups-Multiplexing) allows multiple connections to the same topic within a single subscription group, enhancing performance and parallel processing.

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    # ...
  end

  routes.draw do
    subscription_group 'a' do
      topic :A do
        consumer ConsumerA
      end

      topic :B do
        consumer ConsumerB
      end

      topic :D do
        consumer ConsumerD
      end
    end

    subscription_group 'b' do
      topic :C do
        consumer ConsumerC
      end
    end
  end
end
```

You can read more about the concurrency implications of using subscription groups [here](Consumer-Groups-Concurrency-and-Multithreading#parallel-kafka-connections-within-a-single-consumer-group-subscription-groups).

### Subscription Group Membership Rules

Topics land in the same subscription group only when a specific set of settings match exactly:

- the `kafka` scope configuration
- `max_messages`
- `max_wait_time`
- `initial_offset`
- the subscription group name, explicit or the shared default assigned when none is given

If any of these differ between two topics in the same consumer group, Karafka places them in separate subscription groups, even when you did not ask for the split.

This matters most for the `kafka` scope. A per-topic override, for example a custom `bootstrap.servers` value applied to a single topic, silently moves that topic into its own subscription group and its own connection, even when every topic is wrapped in a single `subscription_group` block.

Topics that do not declare a `subscription_group` explicitly all share the same default subscription group name within their consumer group, so as long as their other settings match, they stay together in one subscription group.

!!! tip "Verify the Actual Grouping at Boot"

    Instead of predicting how topics were grouped, ask Karafka directly once your routing is loaded:

    ```ruby
    Karafka::App.subscription_groups.each do |consumer_group, subscription_groups|
      subscription_groups.each do |subscription_group|
        puts "#{subscription_group.name}: #{subscription_group.topics.map(&:name)}"
      end
    end
    ```

### New Partitions and Subscription Groups With Different Topics

With the classic protocol, partitions added to a topic can stay unassigned when the subscription groups of one consumer group subscribe to different topics. This includes subscription groups that Karafka creates by itself, as described in [Subscription Group Membership Rules](#subscription-group-membership-rules). It affects eager assignors (`range` and `roundrobin`, including the default `range,roundrobin`), with or without static group membership.

In the classic protocol, one member of the consumer group, the group leader, computes the partition assignment. Each subscription group joins as its own member, or as several members with [Multiplexing](Pro-Consumer-Groups-Multiplexing), and subscribes only to its own topics. Partitions added to a topic that the group leader does not subscribe to stay unassigned until the next membership change. Examples are a restart, a scale event, or any member that joins or leaves the group. This is librdkafka issue [#4533](https://github.com/confluentinc/librdkafka/issues/4533).

Once the partitions are assigned, Karafka consumes them from the `initial_offset` of their topic. With `earliest`, the default, messages in these partitions are delayed, not lost, while they stay within the topic retention. With `latest`, Karafka skips the messages produced to these partitions before the assignment.

The `cooperative-sticky` assignor and the [next-generation consumer group protocol (KIP-848)](Kafka-New-Rebalance-Protocol) with `group.protocol` set to `consumer` are not affected. To avoid unassigned new partitions, set `partition.assignment.strategy` to `cooperative-sticky`. Stop all consumers of the group before the change (see [Avoid Rolling Upgrades for Rebalance Protocol Changes](Infrastructure-Application-Development-vs-Production#avoid-rolling-upgrades-for-rebalance-protocol-changes)).

!!! note "Cooperative-Sticky Can Delay a Rebalance"

    A `cooperative-sticky` consumer that closes with no assigned partitions does not send a LeaveGroup request. The coordinator keeps it as a member until `session.timeout.ms` expires (45 seconds by default), so a rebalance of that group can stall for that long. A lower `session.timeout.ms` shortens the stall.

Other options:

- put all topics of the consumer group in one subscription group, with matching settings (see [Subscription Group Membership Rules](#subscription-group-membership-rules))
- move the topics of each subscription group to their own consumer group
- set `group.protocol` to `consumer`

### Partition Colocation Across Topics

All topics within the same subscription group share one connection to Kafka and, in the Open Source version, one consumer group member id. When you configure `partition.assignment.strategy` as `range`, the broker assigns partitions per topic in partition-number order to consumer group members. Because every topic in a subscription group is fetched through the same member id, the same partition number from each of those topics lands on the same member, colocating related partitions across topics on a single process.

This colocation depends on conditions outside subscription groups themselves:

- the topics need the same partition count, otherwise the numbering does not line up across all partitions
- every member of the consumer group needs to subscribe to all the colocated topics, a partial subscription breaks the alignment
- [Multiplexing](Pro-Consumer-Groups-Multiplexing) deliberately opens multiple independent connections, each with its own member id, within a single subscription group. This is a Pro feature and breaks colocation by design, since a subscription group no longer maps to a single member

For example, take two topics, `orders` and `orders_dlq`, each with 3 partitions, placed in the same subscription group:

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    # ...
  end

  routes.draw do
    subscription_group 'orders' do
      topic :orders do
        consumer OrdersConsumer
      end

      topic :orders_dlq do
        consumer OrdersDlqConsumer
      end
    end
  end
end
```

With two processes consuming this consumer group and `partition.assignment.strategy` set to `range`, the broker assigns matching partition numbers from both topics to the same member, because both topics are fetched through that member's single subscription group connection:

| Member | `orders` partitions | `orders_dlq` partitions |
| --- | --- | --- |
| Process 1 | 0, 1 | 0, 1 |
| Process 2 | 2 | 2 |

Partition 0 of `orders` and partition 0 of `orders_dlq` always end up on the same process, and the same holds for every other partition number. If `orders_dlq` had a different partition count, or a process subscribed to only one of the two topics, this alignment would no longer hold.

### Subscription Group Multiplexing

For those using the advanced options in Karafka Pro, we have a special page dedicated to the Multiplexing feature. Multiplexing allows you to establish multiple independent connections to Kafka to subscribe to one topic from a single process. This detailed resource covers everything you need to know about how Multiplexing works, how to set it up, and tips for using it effectively. To learn all about this feature and make the most of it, check out the [Multiplexing](Pro-Consumer-Groups-Multiplexing) documentation.

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    # ...
  end

  routes.draw do
    # Always establish two independent connections to this topic from every
    # single process. They will be able to poll and process data independently
    subscription_group 'a' do
      multiplexing(max: 2)

      topic :A do
        consumer ConsumerA
      end
    end
  end
end
```

### Routing Patterns

For users using the advanced capabilities of Karafka Pro, the Routing Patterns feature has its dedicated documentation page. This page delves deep into the behavior, configuration, and best practices surrounding Routing Patterns. Refer to the [Routing Patterns documentation](Pro-Routing-Patterns) to explore this feature in detail and gain insights.

## Overriding Defaults

A `topic` block can override root `setup` settings, such as `max_messages`, `max_wait_time` and `initial_offset`, for that topic only.

`max_wait_time` must be an integer of at least 10 (milliseconds), both in `setup` and in a `topic` block. A lower value raises `Karafka::Errors::InvalidConfigurationError`.

## Shared Defaults

The routing `defaults` block defines default settings for all consumer-group topics in your routing. A topic that sets an option itself uses its own value. Topics inside a `share_group` block do not get these defaults.

Here is how you can set up routing defaults and then define a topic that overrides one of those defaults:

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    # ...
  end

  routes.draw do
    defaults do
      config(
        # Ensure there are always 5 partitions by default
        partitions: 5,
        # Make sure that topic is replicated in production
        replication_factor: Rails.env.production? ? 2 : 1
      )
    end

    topic :A do
      consumer ConsumerA
      # When overwriting defaults, all settings need to be
      # redefined for a given method. Partial redefinition
      # is not allowed and will not work
      config(
        partitions: 2,
        replication_factor: Rails.env.production? ? 2 : 1
      )
    end

    topic :B do
      consumer ConsumerB
    end
  end
end
```

When you decide to override any default option for a topic within the `#topic` block, you must set **all** the arguments for that particular option. Partial updating of arguments is not supported.

Karafka does not use the user-specified defaults you have defined in the `defaults` block if you try to update the arguments for an option partially. Instead, it reverts to the framework's internal defaults for the missing arguments.

The standalone `declaratives.draw` DSL does not have this limitation. Values set in its `defaults` block apply to every topic, and a topic block overrides only the values it sets:

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    # ...
  end

  routes.draw do
    consumer_group :videos_consumer do
      topic :A do
        consumer ConsumerA
      end
    end
  end

  declaratives.draw do
    defaults do
      # Ensure there are always 5 partitions by default
      partitions 5
      # Make sure that topic is replicated in production
      replication_factor Rails.env.production? ? 2 : 1
    end

    # Declaring only `partitions` is safe here - unlike the routing `#config`
    # partial redefinition from the previous example, the remaining values
    # are still inherited from the defaults block
    topic :A do
      partitions 2
    end
  end
end
```

## Topic Level Options

There are several options you can set inside of the ```topic``` block. All of them except ```consumer``` are optional. Here are the most important ones:

| Option                                                                 | Value type | Description                                                                                                                 |
|------------------------------------------------------------------------|------------|-----------------------------------------------------------------------------------------------------------------------------|
| active                                                                 | Boolean    | Set to `false` if you want to have the given topic defined but not consumed. Helpful when working with topics via admin API |
| [consumer](Basics-Consuming-Messages)                                  | Class      | Name of a consumer class that we want to use to consume messages from a given topic                                         |
| [deserializers](Consumer-Groups-Deserialization)                       | Hash       | Names of deserializers that we want to use to deserializes the incoming data (payload, key and headers)                     |
| [manual_offset_management](Consumer-Groups-Offset-management)          | Boolean    | Should Karafka automatically mark messages as consumed or not                                                               |
| [long_running_job](Pro-Consumer-Groups-Long-Running-Jobs)              | Boolean    | Converts this topic consumer into a job that can run longer than `max.poll.interval.ms`                                     |
| [virtual_partitions](Pro-Consumer-Groups-Virtual-Partitions)           | Hash       | Allows you to parallelize the processing of data from a single partition.                                                   |
| [dead_letter_queue](Consumer-Groups-Dead-Letter-Queue)                 | Hash       | Provides a systematic way of dealing with persistent consumption errors.                                                    |
| [delay_by](Pro-Consumer-Groups-Delayed-Topics)                         | Integer    | Feature that enables delaying message processing from specific topics for a specified time.                                 |
| [expire_in](Pro-Consumer-Groups-Expiring-Messages)                     | Integer    | Feature that allows messages to be excluded from processing automatically in case they are too old.                         |
| [filter](Pro-Consumer-Groups-Filtering-API)                            | `#call`    | Feature that allows users to filter messages based on specific criteria.                                                    |
| [config](Infrastructure-Declarative-Topics)                            | Hash       | Allows for specifying each of the topic settings and their creation via the CLI commands                                    |
| [kafka](Infrastructure-Multi-Cluster-Setup)                            | Hash       | Allows you to configure alternative cluster on a per-topic basis for a multi-cluster setup                                  |

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    # ...
  end

  routes.draw do
    consumer_group :videos_consumer do
      topic :binary_video_details do
        consumer Videos::DetailsConsumer
        deserializers(
          payload: Serialization::Binary::Deserializer.new
        )
      end

      topic :new_videos do
        consumer Videos::NewVideosConsumer
      end
    end

    topic :events do
      # Set to false because not for consumption.
      # Only inspection via admin API.
      active false
      deserializers(
        payload: EventsDeserializer.new
      )
    end
  end

  declaratives.draw do
    topic :binary_video_details do
      partitions 2
    end

    topic :new_videos do
      partitions 5
      replication_factor 4
    end

    topic :events do
      partitions 1
      config('cleanup.policy': 'compact')
    end
  end
end
```

## Kafka Scope Configuration Reuse

Karafka uses the `inherit` flag to support partial Kafka routing reconfiguration at the topic level. When `inherit` is `true`, the topic's Kafka settings merge with the root-level defaults, so you do not redefine all settings.

This feature is handy in scenarios where most settings remain consistent across topics, but a few need to be customized. By using the inherit option, you can streamline your configurations, reduce redundancy, and ensure that only the necessary changes are applied on a per-topic basis.

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    config.kafka = {
      'bootstrap.servers': '127.0.0.1:9092',
      'auto.offset.reset': 'earliest'
    }
  end

  routes.draw do
    # Topic that inherits base kafka settings and adds a specific one
    topic :example1 do
      consumer ExampleConsumer1
      kafka(
        'enable.partition.eof': true,
        inherit: true
      )
    end

    # Topic with its own kafka settings without inheritance
    topic :example2 do
      consumer ExampleConsumer2
      kafka(
        'bootstrap.servers': '127.0.0.1:9092',
        'enable.partition.eof': true
      )
    end

    # Another topic that inherits base kafka settings and adds a specific one
    topic :example3 do
      consumer ExampleConsumer3
      kafka(
        'fetch.message.max.bytes': 10_000_000,
        inherit: true
      )
    end
  end
end
```

!!! warning "Kafka Scope Config Reuse Without `inherit`"

    When using Kafka scope configuration at the topic level, be aware that **without** the `inherit` setting, there is no automatic inheritance of Kafka settings from the root-level configuration. This means you must **duplicate** all Kafka scope configurations for each topic. Failure to do so can result in default settings being applied instead of the intended configuration, which might lead to unexpected behavior or inconsistent setup across your topics.

## Modular Monolith Approach

A Modular Monolith architecture focuses on separating a monolith application into well-defined, loosely coupled modules. These modules can evolve and scale independently but still operate as part of a single unit. With Karafka, embracing this architecture becomes efficient due to its flexible routing mechanism.

One of Karafka's routing beauties is the ability to call the #draw method multiple times. In a Modular Monolith architecture context, each of your application's modules can define its own set of topic routes.

- **Decoupling**: Each module can define and manage its message routing without interfering with others.

- **Scalability**: As modules grow, they can independently evolve their messaging strategies.

- **Maintainability**: Changes to routing in one module do not affect others, making it easier to manage and refactor.

Within each module, you can define a Karafka routing block using the #draw method:

```ruby
# app/modules/orders/karafka_routes.rb
Karafka::App.routes.draw do
  topic :order_created do
    consumer Orders::OrderCreatedConsumer
  end

  topic :order_updated do
    consumer Orders::OrderUpdatedConsumer
  end
end
```

```ruby
# app/modules/users/karafka_routes.rb
Karafka::App.routes.draw do
  topic :user_registered do
    consumer Users::UserRegisteredConsumer
  end
end
```

By using the ability to draw routes multiple times, Karafka fits into a Modular Monolith architecture. This allows for improved code organization, easier maintenance, and the flexibility to evolve each module independently.

## See Also

- [Configuration](Basics-Configuration) - Configure framework and librdkafka settings that affect routing
- [Routing Patterns](Pro-Routing-Patterns) - Advanced routing patterns for dynamic topic subscriptions
- [Deserialization](Consumer-Groups-Deserialization) - Configure per-topic deserialization in routing definitions
- [Multi Cluster Setup](Infrastructure-Multi-Cluster-Setup) - Route topics from multiple Kafka clusters
- [Declarative Topics](Infrastructure-Declarative-Topics) - Define topic configurations alongside routing definitions
