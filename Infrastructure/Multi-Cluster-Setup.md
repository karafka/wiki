# Multi-Cluster Setup

Karafka is a framework that allows applications to interact with multiple Kafka clusters simultaneously. This provides enhanced scalability, redundancy, and flexibility, enabling developers to optimize data processing and manage message streams across various clusters with ease.

## Overview

1. **Karafka and Multiple Clusters**: Karafka can be used both to consume from and produce to multiple Kafka clusters.

2. **Default Configuration**: By default, Karafka is set up to operate with a single Kafka cluster, which is the most common case.

3. **Primary Cluster Reference**:

    - The `Karafka.producer` will always refer to the primary cluster defined unless overwritten.

    - Active Job jobs enqueued with the `:karafka` adapter go to the cluster of the producer that produces them. By default that is `Karafka.producer` (`config.producer`), so they go to the primary cluster unless `config.producer` is set to a producer for another cluster. With Karafka Pro, a job class can set the `:producer` option in `karafka_options` to use a different producer ([Enhanced Active Job](Pro-Consumer-Groups-Enhanced-Active-Job#custom-producervariant-usage)). In Karafka Pro, jobs scheduled for the future go to the cluster of `config.scheduled_messages.producer`, which defaults to `Karafka.producer`.

4. Admin Operations and Web UI:

    - By default, admin operations are performed on the primary cluster. However, you can create an Admin instance with custom `kafka` configuration to target a different cluster: `Karafka::Admin.new(kafka: { 'bootstrap.servers': 'other:9092' })`.

    - While the Web UI can work with multiple clusters, both reporting and processing of the Web UI data will take place on the primary cluster unless `Karafka::Web.producer` is redefined.

## Configuration

Configuring Karafka for multiple clusters requires attention to two primary areas: consumer settings and producer settings.

### Consumer Settings

To consume data from multiple clusters, the configuration within the `kafka` scope needs to be updated per topic. Specifically, for topics that originate from a secondary cluster, you need to ensure that they are correctly pointed to the appropriate cluster. By doing this, you enable Karafka to know from which cluster to fetch the messages for a particular topic:

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    # Primary cluster
    config.kafka = {
      'bootstrap.servers': '127.0.0.1:9092'
    }

    # Other settings...
  end

  routes.draw do
    # This topic will be consumed from the primary cluster
    topic :example do
      consumer ExampleConsumer
    end

    topic :example2 do
      consumer Example2Consumer
      # This topic will be consumed from a secondary cluster
      kafka('bootstrap.servers': 'example.org:9092')
    end
  end
end
```

!!! note "Topics Are Grouped by Target Cluster"

    Karafka intelligently groups topics targeting different clusters into distinct subscription groups. This approach optimizes and conserves connections to Kafka, ensuring efficient resource utilization and streamlined data consumption across clusters.

### Producer Settings

While the consumption settings ensure Karafka knows where to pull messages from, the production settings dictate where Karafka sends the outbound messages. An extra setup is essential when producing messages to multiple clusters to ensure that the messages are directed to the correct location.

Remember, a correct configuration is crucial for the efficient and error-free operation of Karafka when working with multiple Kafka clusters.

If you want to configure the primary `Karafka.producer` to write messages to a cluster other than the primary one, refer to [this](WaterDrop-Reconfiguration) documentation section.

To produce data across multiple clusters, set up individual producers for each targeted cluster. The Web UI tracks errors from `Karafka.producer`, the Web UI producer, and every producer created after `Karafka::Web.enable!` has run. Only other producers created before that need a manual subscription. See [Monitoring Non-Default Producer Instances](Web-UI-Configuration#monitoring-non-default-producer-instances). Any instrumentation of your own, such as custom listeners, still needs to be subscribed per producer.

```ruby
# Just create producers targeting other clusters
SECONDARY_CLUSTER_PRODUCER = WaterDrop::Producer.new do |config|
  config.deliver = true
  config.kafka = {
    'bootstrap.servers': 'example.com:9092',
    'request.required.acks': 1
  }
end
```

Once configured, use the secondary producer directly to send messages to that cluster:

```ruby
# Produce asynchronously to the secondary cluster
SECONDARY_CLUSTER_PRODUCER.produce_async(
  topic: 'events',
  payload: { event: 'user_created' }.to_json
)

# Or produce synchronously
SECONDARY_CLUSTER_PRODUCER.produce_sync(
  topic: 'events',
  payload: { event: 'user_created' }.to_json
)
```

## Common Mistakes

- **Ignoring Primary Default**: Forgetting that `Karafka.producer` and Active Job jobs default to the primary cluster can lead to unexpected routing of messages.

- **Mismatched Cluster Configuration**: Ensure that all specified clusters in the configuration have the correct broker addresses.

- **Web UI Assumption**: Assuming that the Web UI processes data on the cluster it shows. Remember, data processing is done on the primary cluster unless overridden.

- **Overcomplicating Setup**: Using multiple clusters can add complexity to your setup. Ensure there is a clear need for this before diving in.

- **Monitoring Challenges**: Monitoring and alerting can become challenging with multiple clusters. Ensure you have a solid monitoring strategy.

## Example Use Cases

- **Geographical Distribution**: For businesses operating in different regions, separate clusters can help localize data processing closer to where data is produced or consumed.

- **Disaster Recovery**: A secondary cluster can be crucial for backup and recovery, ensuring business continuity even if the primary cluster fails.

- **Data Segregation**: For businesses handling data with different security or compliance requirements, other clusters can segregate data based on these requirements.

- **Load Distribution**: High-traffic applications can distribute their load across multiple clusters to ensure no single cluster becomes a bottleneck.

- **Multi-Tenancy**: For businesses offering multi-tenant solutions, different clusters can cater to various tenants, ensuring isolation and independent scalability.

## Conclusion

While Karafka's ability to operate with multiple clusters offers flexibility and scalability, it is essential to understand the nuances and potential pitfalls of such a setup. Plan your configuration carefully, and ensure you are using the multi-cluster configuration for valid business reasons.

## See Also

- [Admin API](Infrastructure-Admin-API#multi-cluster-setup) - Perform admin operations on multiple clusters
- [Configuration](Basics-Configuration) - Configure Karafka for multiple clusters
- [Routing](Consumer-Groups-Routing) - Set up routing for different clusters
- [Producing Messages](Basics-Producing-Messages) - Produce to multiple clusters with WaterDrop
