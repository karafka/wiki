# Admin Replication API

The Karafka Admin Replication API provides tools for planning topic replication factor changes. This API helps you generate partition reassignment plans that can be executed using Kafka's native CLI tools.

!!! warning "External Tools Required"

    Due to limitations in librdkafka, Karafka cannot directly execute replication factor changes. The `AlterPartitionReassignments` Kafka API is not supported by librdkafka. This feature generates reassignment plans that must be executed using Kafka's native `kafka-reassign-partitions.sh` tool.

!!! tip "When to Use This API"

    Use this API when you need to increase the replication factor of existing topics to improve fault tolerance, or when you need to rebalance replica placement after adding new brokers to your cluster.

## Prerequisites

Before using the Replication API, ensure you have:

- **Kafka CLI tools**: The `kafka-reassign-partitions.sh` script from your Kafka installation
- **Enough broker capacity**: Target replication factor cannot exceed the number of available brokers
- **Adequate resources**: Replication changes require disk space and network bandwidth on target brokers
- **Cluster access**: Network access to execute Kafka CLI commands against your cluster

## Planning a Replication Factor Increase

The `.plan_topic_replication` method generates a detailed plan for increasing a topic's replication factor. The plan includes everything needed to execute the change using Kafka's native tools.

### Basic Usage with Automatic Broker Distribution

When you do not specify broker assignments, Karafka automatically distributes replicas across available brokers:

```ruby
# Generate a plan to increase replication factor to 3
plan = Karafka::Admin.plan_topic_replication(
  topic: 'events',
  replication_factor: 3
)

# View the human-readable summary
puts plan.summary

# Export the JSON file for kafka-reassign-partitions.sh
plan.export_to_file('reassignment.json')

# Get the execution commands
puts plan.execution_commands[:execute]
```

### Manual Broker Assignment

For precise control over replica placement, you can specify exact broker assignments per partition:

```ruby
# Manually specify which brokers should host each partition's replicas
plan = Karafka::Admin.plan_topic_replication(
  topic: 'events',
  replication_factor: 3,
  brokers: {
    0 => [1, 2, 3],  # Partition 0 replicas on brokers 1, 2, 3
    1 => [2, 3, 1],  # Partition 1 replicas on brokers 2, 3, 1
    2 => [3, 1, 2]   # Partition 2 replicas on brokers 3, 1, 2
  }
)
```

Manual assignment is useful when you need to:

- Control rack awareness or availability zone placement
- Ensure specific partitions are hosted on specific hardware
- Implement custom load balancing strategies

## Rebalancing Replicas

After adding new brokers to your cluster, existing topics will not automatically use them. The `rebalance` method helps redistribute replicas across all available brokers while maintaining the current replication factor:

```ruby
# Rebalance replicas across all brokers without changing replication factor
plan = Karafka::Admin::Replication.rebalance(topic: 'events')

# Export and execute as usual
plan.export_to_file('reassignment.json')
```

This is particularly useful after cluster expansion to ensure even load distribution.

## Working with the Replication Plan

The `plan_topic_replication` and `rebalance` methods return a `Replication` object containing all the information needed to understand and execute the plan.

### Plan Attributes

<table>
  <thead>
    <tr>
      <th>Attribute</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>topic</code></td>
      <td>The target topic name</td>
    </tr>
    <tr>
      <td><code>current_replication_factor</code></td>
      <td>The topic's current replication factor</td>
    </tr>
    <tr>
      <td><code>target_replication_factor</code></td>
      <td>The desired replication factor</td>
    </tr>
    <tr>
      <td><code>partitions_assignment</code></td>
      <td>Hash mapping partition IDs to arrays of broker IDs</td>
    </tr>
    <tr>
      <td><code>reassignment_json</code></td>
      <td>Kafka-compatible JSON string (version 1 format)</td>
    </tr>
    <tr>
      <td><code>topics_to_move_json</code></td>
      <td>Kafka-compatible topics-to-move JSON, for <code>--generate</code> comparison</td>
    </tr>
    <tr>
      <td><code>execution_commands</code></td>
      <td>Hash with <code>:generate</code>, <code>:execute</code>, and <code>:verify</code> CLI commands</td>
    </tr>
    <tr>
      <td><code>steps</code></td>
      <td>Array of human-readable step-by-step instructions</td>
    </tr>
  </tbody>
</table>

### Plan Methods

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>export_to_file(path)</code></td>
      <td>Writes the reassignment JSON to the specified file path</td>
    </tr>
    <tr>
      <td><code>export_topics_to_move_file(path)</code></td>
      <td>Writes the topics-to-move JSON to the specified file path</td>
    </tr>
    <tr>
      <td><code>summary</code></td>
      <td>Returns a human-readable description of the plan</td>
    </tr>
  </tbody>
</table>

### Example: Inspecting a Plan

```ruby
plan = Karafka::Admin.plan_topic_replication(
  topic: 'events',
  replication_factor: 3
)

# Check current vs target replication
puts "Current RF: #{plan.current_replication_factor}"
puts "Target RF: #{plan.target_replication_factor}"

# View partition assignments
plan.partitions_assignment.each do |partition, brokers|
  puts "Partition #{partition}: #{brokers.join(', ')}"
end

# Get the raw JSON for inspection
puts plan.reassignment_json
```

## Executing the Plan

After generating a plan, you need to execute it using Kafka's native `kafka-reassign-partitions.sh` tool. The `execution_commands` hash provides `:generate`, `:execute`, and `:verify` commands. `:generate` is optional: it asks Kafka to propose its own plan so you can compare it with the Karafka plan.

### Step-by-Step Execution

```ruby
plan = Karafka::Admin.plan_topic_replication(
  topic: 'events',
  replication_factor: 3
)

# 1. Export the reassignment JSON
plan.export_to_file('reassignment.json')

# 2. View the recommended commands
plan.steps.each { |step| puts step }
```

Each command is a template. Replace `<KAFKA_BROKERS>` with your broker addresses. Each command reads a JSON file from the current directory: `reassignment.json` for `:execute` and `:verify`, and `topics-to-move.json` for `:generate`. Export to those names before you run the commands:

```ruby
# (Optional) Export the topics-to-move file, then ask Kafka to propose its own plan
plan.export_topics_to_move_file('topics-to-move.json')
puts plan.execution_commands[:generate]

# Execute the reassignment
puts plan.execution_commands[:execute]

# Monitor progress until complete
puts plan.execution_commands[:verify]
```

### Typical CLI Workflow

```shell
# Execute the reassignment
kafka-reassign-partitions.sh \
  --bootstrap-server localhost:9092 \
  --reassignment-json-file reassignment.json \
  --execute

# Monitor progress (run periodically until complete)
kafka-reassign-partitions.sh \
  --bootstrap-server localhost:9092 \
  --reassignment-json-file reassignment.json \
  --verify
```

The verify command will show progress for each partition. The reassignment is complete when each partition reports `Reassignment of partition <partition> is completed`.

## Validation and Error Handling

The Replication API validates your request before generating a plan. Common validation errors include:

<table>
  <thead>
    <tr>
      <th>Error</th>
      <th>Cause</th>
      <th>Solution</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Target RF must exceed current</td>
      <td>Attempting to decrease or maintain current RF</td>
      <td>Use a higher replication factor value</td>
    </tr>
    <tr>
      <td>Target RF exceeds broker count</td>
      <td>Not enough brokers available</td>
      <td>Add more brokers or use a lower RF</td>
    </tr>
    <tr>
      <td>Missing partition assignments</td>
      <td>Manual assignment does not cover all partitions</td>
      <td>Include all partition IDs in the brokers hash</td>
    </tr>
    <tr>
      <td>Duplicate brokers in assignment</td>
      <td>Same broker listed twice for a partition</td>
      <td>Each broker ID must appear only once per partition</td>
    </tr>
    <tr>
      <td>Invalid broker ID</td>
      <td>Referenced broker does not exist</td>
      <td>Use only broker IDs present in the cluster</td>
    </tr>
    <tr>
      <td>Invalid partition</td>
      <td>Manual assignment references a partition not in the topic</td>
      <td>Only reference partitions that exist in the topic</td>
    </tr>
    <tr>
      <td>Wrong broker count</td>
      <td>Broker array size does not match target RF</td>
      <td>Match broker array size to the target RF</td>
    </tr>
  </tbody>
</table>

### Example: Handling Validation Errors

```ruby
begin
  plan = Karafka::Admin.plan_topic_replication(
    topic: 'events',
    replication_factor: 5
  )
rescue Karafka::Errors::InvalidArgumentError => e
  puts "Validation failed: #{e.message}"
  # Handle the error appropriately
end
```

## Best Practices

### Before Execution

- **Test on non-critical topics first**: Verify the process works in your environment before applying to production topics
- **Check cluster health**: Ensure all brokers are healthy and have enough resources
- **Review the plan**: Use `summary` and inspect `partitions_assignment` to verify the plan looks correct
- **Plan for maintenance windows**: Execute during low-traffic periods to minimize impact

### During Execution

- **Monitor broker resources**: Watch disk I/O, network bandwidth, and CPU usage during reassignment
- **Use throttling if needed**: Kafka supports throttling reassignment traffic to limit impact
- **Run verify periodically**: Check progress regularly until all partitions complete

### After Execution

- **Verify ISR status**: Ensure all replicas are in-sync before considering the operation complete
- **Monitor for under-replicated partitions**: Watch for any issues in the hours following the change
- **Update monitoring thresholds**: Adjust alerts if your replication factor expectations have changed

## Limitations

- **Increase only**: This API only supports increasing replication factor, not decreasing it
- **External execution required**: Due to librdkafka limitations, plans must be executed via Kafka CLI tools
- **No atomic operations**: Partition reassignments happen independently and may complete at different times

## See Also

- [Admin API](Infrastructure-Admin-API) - General admin operations and topic management
- [Declarative Topics](Infrastructure-Declarative-Topics) - Code-based topic configuration management
- [Kafka Topic Configuration](Kafka-Topic-Configuration) - Available topic configuration options
