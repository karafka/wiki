# Admin Configs API

The Admin Configs API manages the configuration settings of Kafka brokers, topics and consumer groups. It retrieves configuration details (`describe`) and applies incremental alterations (`alter`), for one resource or for many resources in one call.

!!! tip "Asynchronous Operation Propagation"

    Many Kafka administrative operations (ACLs, configs, topics) are asynchronous in nature. When an API call returns successfully, this means the controller has accepted the request, not that the change has been fully propagated across the cluster. Configuration changes, ACL updates, and topic modifications may take several seconds to be applied on all brokers, depending on cluster size and network conditions. Always allow time for propagation and verify changes are applied across your cluster before proceeding with dependent operations.

!!! tip "Declarative Topics Feature For Topics Management"

    The Admin Configs API provides low-level access for managing the configurations of Kafka topics, brokers and consumer groups. It requires detailed knowledge of individual settings. For topic configurations, we recommend the [declarative topics](Infrastructure-Declarative-Topics) feature instead.

## What are Kafka Configurations?

Kafka configurations are key-value pairs that define the behavior of brokers, topics and consumer groups.

## Types

The Karafka Admin Configs API involves several types that categorize the details of configuration management in Kafka. Understanding these types is crucial for effective configuration management.

### Resource Types

The resource type tells which Kafka entity you configure: a topic, a broker or a consumer group.

<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>:topic</code></td>
      <td>Represents a single Kafka topic.</td>
    </tr>
    <tr>
      <td><code>:broker</code></td>
      <td>Represents a specific Kafka broker.</td>
    </tr>
    <tr>
      <td><code>:group</code></td>
      <td>Represents a single Kafka group, such as a consumer group. Use the group id as the resource <code>name</code>.</td>
    </tr>
  </tbody>
</table>

### Operation Types

Operations types within this API are used to specify the configuration changes being applied, such as setting or deleting values.

<table>
  <thead>
    <tr>
      <th>Operation Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>:set</code></td>
      <td>Sets or updates a configuration value.</td>
    </tr>
    <tr>
      <td><code>:delete</code></td>
      <td>Removes a configuration entry.</td>
    </tr>
    <tr>
      <td><code>:append</code></td>
      <td>Adds a value to a list-based configuration.</td>
    </tr>
    <tr>
      <td><code>:subtract</code></td>
      <td>Removes a value from a list-based configuration.</td>
    </tr>
  </tbody>
</table>

### Configuration Sources

Each configuration entry in `Resource#configs`, from `describe` and `alter`, has a `#source` that tells where its value comes from. Use it to tell a value set on the topic from one inherited from the broker or a built-in default. `#synonyms` lists all values that can set this configuration, in order of precedence and starting with the current value, for example the broker setting behind a topic setting. Each synonym has its own `#source`.

<table>
  <thead>
    <tr>
      <th>Source</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>:dynamic_topic_config</code></td>
      <td>Value set for this topic.</td>
    </tr>
    <tr>
      <td><code>:dynamic_broker_config</code></td>
      <td>Value set for a specific broker.</td>
    </tr>
    <tr>
      <td><code>:dynamic_default_broker_config</code></td>
      <td>Value set as the default for all brokers in the cluster.</td>
    </tr>
    <tr>
      <td><code>:static_broker_config</code></td>
      <td>Value from the broker properties at startup, for example from <code>server.properties</code>.</td>
    </tr>
    <tr>
      <td><code>:default_config</code></td>
      <td>Built-in default value.</td>
    </tr>
    <tr>
      <td><code>:group_config</code></td>
      <td>Value set for this consumer group.</td>
    </tr>
    <tr>
      <td><code>:unknown_config</code></td>
      <td>librdkafka does not report the source, or Karafka does not recognize it.</td>
    </tr>
  </tbody>
</table>

### Methods

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Description</th>
      <th>Arguments</th>
      <th>Returns</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>describe(*resources)</code></td>
      <td>Retrieves configurations for specified Kafka resources.</td>
      <td><code>resources</code> - A single resource or an array of resources.</td>
      <td>An array of <code>Resource</code> objects with configuration details.</td>
      <td>Fetches configuration details in a single operation, even for multiple resources.</td>
    </tr>
    <tr>
      <td><code>alter(*resources)</code></td>
      <td>Applies configuration changes to specified Kafka resources using incremental updates.</td>
      <td><code>resources</code> - A single resource or an array of resources.</td>
      <td>An array of <code>Resource</code> objects with the resulting configuration details (the same shape <code>describe</code> returns, not a separate confirmation object).</td>
      <td>This method is non-transactional and may succeed partially; validate configurations before applying.</td>
    </tr>
  </tbody>
</table>

These methods provide an interface for detailed management of configurations in a Kafka environment, offering both retrieval and update functionalities.

A resource name with a null byte raises `Karafka::Errors::InvalidArgumentError`. `.describe` and `.alter` check every resource name before calling the broker.

Passing the same resource (same type and name) more than once raises `Karafka::Errors::InvalidArgumentError`, and the error names the repeated resource. The same name under two types is not a duplicate, for example a topic `"1"` and a broker `"1"`. For `.alter`, put all the operations for one resource on a single `Resource` object.

## Usage

Here is how you might typically use the API to manage Kafka configurations:

```ruby
# Describe topic configurations
resource = Karafka::Admin::Configs::Resource.new(type: :topic, name: 'example')
topics = Karafka::Admin::Configs.describe(resource)
topics.each do |topic|
  topic.configs.each do |config|
    puts "#{topic.name} #{config.name}: #{config.value}"
  end
end

# Show only the values set on the topic itself
topics.first.configs.select { |config| config.source == :dynamic_topic_config }.each do |config|
  puts "#{config.name}: #{config.value}"
end

# Alter topic configurations
resource = Karafka::Admin::Configs::Resource.new(type: :topic, name: 'example')
# Set retention to 2 hours
resource.set('retention.ms', '7200000')

# Apply the changes
Karafka::Admin::Configs.alter(resource)
```

Consumer group configurations work the same way. With the [next-generation consumer group protocol (KIP-848)](Kafka-New-Rebalance-Protocol), set the session and heartbeat timing for each consumer group with `consumer.session.timeout.ms` and `consumer.heartbeat.interval.ms`:

```ruby
# Describe consumer group configurations
resource = Karafka::Admin::Configs::Resource.new(type: :group, name: 'example_group')
groups = Karafka::Admin::Configs.describe(resource)
groups.each do |group|
  group.configs.each do |config|
    puts "#{group.name} #{config.name}: #{config.value}"
  end
end

# Alter consumer group configurations
resource = Karafka::Admin::Configs::Resource.new(type: :group, name: 'example_group')
# Set the session timeout to 50 seconds
resource.set('consumer.session.timeout.ms', '50000')

# Apply the changes
Karafka::Admin::Configs.alter(resource)
```

## Example Use Cases

- **Configuration Audits**: Retrieve configurations to review and ensure compliance with operational standards.

- **Dynamic Configuration Tuning**: Adjust topic, broker or consumer group configurations.

- **Batch Configuration Management**: Update configurations for multiple brokers, topics or consumer groups in one call.

## See Also

- [Admin API](Infrastructure-Admin-API) - General admin operations and topic management
- [librdkafka Configuration](Librdkafka-Configuration) - Available librdkafka configuration options
