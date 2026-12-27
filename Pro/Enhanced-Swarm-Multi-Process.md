# Enhanced Swarm / Multi-Process Mode

Karafka's Enhanced Swarm / Multi-Process mode introduces Pro enhancements that extend the capabilities of the standard Swarm Mode, offering advanced features for greater control, efficiency, and reliability in processing Kafka messages. These enhancements cater to enterprise-level needs, where complex and high-volume message processing requires sophisticated management strategies.

This documentation only covers extra functionalities enhancing the Swarm feature.

Refer to the [Swarm](Infrastructure-Swarm-Multi-Process) documentation for more details on its core principles.

## Enhanced Liveness Listener

The Pro Liveness Listener is a significant enhancement in Karafka Pro, designed to ensure the highest system health and efficiency level. This feature goes beyond traditional liveness checks by allowing developers to specify the maximum memory allowed for each node and the criteria for processing and polling liveness. The supervisor will gracefully restart the misbehaving swarm node if a node exceeds memory limits or fails to meet processing or polling criteria.

This listener provides following benefits:

- **System Stability**: Memory leaks or prolonged processing times can lead to system instability or degradation. The Pro Liveness Listener proactively addresses these issues, ensuring nodes operate within defined parameters.

- **Efficient Resource Utilization**: By monitoring and restarting nodes that exceed memory usage or fail to process or poll efficiently, the system conserves resources and maintains optimal performance.

- **Fault Tolerance**: The ability to automatically identify and restart problematic nodes minimizes the impact of individual node failures on the overall system, enhancing the fault tolerance of the swarm.

This enhancement is crucial for maintaining a high-performance Kafka processing environment, especially in scenarios with stringent resource constraints or high throughput requirements.

To use the Enhanced Liveness Listener in your Karafka application, you need to subscribe to the listener within your `karafka.rb` configuration file:

### Usage

```ruby
# Put this at the end of karafka.rb
Karafka.monitor.subscribe(
  Karafka::Pro::Swarm::LivenessListener.new(
    memory_limit: 2048, # Memory limit in MB (2048 MB = 2 GB)
    consuming_ttl: 5 * 60 * 1_000, # 5 minutes in ms
    polling_ttl: 5 * 60 * 1_000, # 5 minutes in ms
    stability_ttl: 5 * 60 * 1_000 # 5 minutes in ms
  )
)
```

Once the listener subscribes, it will actively report any abnormalities to the supervisor.

### Configuration Parameters

The Enhanced Liveness Listener accepts several parameters to customize its behavior. Here is a table outlining the arguments, their expected types, default values, and descriptions:

<table>
  <thead>
    <tr>
      <th>Argument</th>
      <th>Expected Type</th>
      <th>Default</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>memory_limit</code></td>
      <td>Integer</td>
      <td><code>Float::INFINITY</code></td>
      <td>Max memory in MB for a process to be considered healthy. Cannot be set to <code>nil</code> to disable monitoring: doing so raises an error during the health comparison. Leave at the default (effectively unlimited) to disable memory-based monitoring.</td>
    </tr>
    <tr>
      <td><code>consuming_ttl</code></td>
      <td>Integer</td>
      <td>5 minutes (fixed)</td>
      <td>Time in ms to consider consumption hanging. Defines the max consumption time after which the supervisor should consider a process as hanging. This is a fixed 5-minute default, not derived from <code>max.poll.interval.ms</code>. If you configure a non-default <code>max.poll.interval.ms</code>, set this explicitly too.</td>
    </tr>
    <tr>
      <td><code>polling_ttl</code></td>
      <td>Integer</td>
      <td>5 minutes (fixed)</td>
      <td>Max time in ms for polling. If polling does not happen often enough, the process will be considered dead. This is a fixed 5-minute default, not derived from <code>max.poll.interval.ms</code>. If you configure a non-default <code>max.poll.interval.ms</code>, set this explicitly too.</td>
    </tr>
    <tr>
      <td><code>stability_ttl</code></td>
      <td>Integer</td>
      <td>Twice the max <code>max.poll.interval.ms</code></td>
      <td>Max time in ms a consumer group may stay frozen in a single non-<code>"steady"</code> librdkafka join state (e.g. stuck in <code>wait-join</code>, <code>wait-assign-call</code> or <code>wait-sync</code>). The listener does not track <code>init</code> and <code>wait-metadata</code>: like <code>"steady"</code>, both clear the flag. The timer resets on every join state transition, so only a continuously frozen group is flagged. <strong>Relies on librdkafka statistics</strong> - Karafka emits them every 5 seconds by default. Setting <code>statistics.interval.ms</code> to <code>0</code> disables statistics and with them this check.</td>
    </tr>
  </tbody>
</table>

### Failure Statuses

The listener reports to the supervisor the following failure statuses for monitored conditions:

<table>
  <tr>
    <th>Status Code</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Node reported insufficient polling from Kafka (Pro only).</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Consumer is consuming a batch longer than expected (Pro only).</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Node exceeded the allocated memory limit (Pro only).</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Node's consumer group stayed frozen in a non-steady join state longer than <code>stability_ttl</code> (Pro only).</td>
  </tr>
</table>

## Node Assignments

The Node Assignments feature in Karafka's Enhanced Swarm / Multi-Process Mode addresses the need for more granular control over topic processing across different nodes within the swarm. By default, Karafka Swarm assigns all topics to all nodes uniformly. This means each node attempts to connect to and subscribe to the same set of topics. This approach ensures that the processing load is distributed across all available nodes, providing a balanced workload under typical conditions. However, this can lead to inefficiencies in specific scenarios.

Granular control over node assignments becomes crucial when topics have varying loads, message volumes, or numbers of partitions.

Allocating specific topics to specific nodes allows for more efficient resource utilization and can significantly enhance performance by:

- **Aligning Resource Allocation**: Directing high-volume topics to nodes with more processing power or assigning them exclusively can prevent bottlenecks and ensure smoother processing across the swarm.

- **Optimizing for Partitions**: Topics with different numbers of partitions may benefit from being processed by a specific subset of nodes, enabling more effective load balancing and reducing cross-node communication overhead.

- **Improving Performance**: Tailoring node assignments can help optimize the processing time by ensuring that nodes are not overwhelmed by attempting to subscribe and process messages from topics that are too resource-intensive for their capacity.

In Karafka, configuring node assignments is straightforward within the routing setup, using the `#swarm` method to direct topic subscriptions to specified nodes. Nodes are indexed starting at `0`, allowing for individual or ranges of nodes to be targeted. Without explicit assignments, topics default to being accessible by all nodes. Below is a configuration example to demonstrate node assignment usage:

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    # ...
    # Run 8 processes
    config.swarm.nodes = 8
  end

  routes.draw do
    consumer_group :group_name do
      topic :example do
        swarm(nodes: [0, 1, 2])
        consumer ExampleConsumer
      end

      topic :example2 do
        swarm(nodes: 4..7)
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

## Direct Assignments

Direct Assignments allow you to specify which nodes should handle which topics and partitions.

Configuring Direct Assignments involves specifying the partitions and the nodes that should handle them within the Karafka routing setup. Here is how you can define direct assignments for your topics:

```ruby
class KarafkaApp < Karafka::App
  setup do |config|
    # ...
    # Run 3 processes. Each node needs at least one assignment, or the
    # routing validation fails
    config.swarm.nodes = 3
  end

  routes.draw do
    topic 'financial_data' do
      consumer FinancialDataConsumer
      # Directly assign partitions 0, 1, and 2
      assign(0, 1, 2)
      # Specify that only nodes 0 and 1 should handle these partitions
      # with the 0 node receiving partition 0 and node 1 receiving
      # partitions 1 and 2
      swarm(nodes: { 0 => [0], 1 => [1, 2] })
    end

    topic 'user_activity' do
      consumer UserActivityConsumer
      assign(0, 1)  # Directly assign partitions 0 and 1
      swarm(nodes: [2])  # Assign these partitions to node 2
    end
  end
end
```

When you map partitions to nodes with a hash, the routing validation also checks the following:

- Each partition goes to one node only. A partition listed on two nodes, as in `swarm(nodes: { 0 => 0..2, 1 => 2..4 })`, fails with `cannot assign the same partition more than once`.
- Only node ids from `0` to `config.swarm.nodes - 1` get partitions. Other node ids are never reached, so their partitions would not be consumed. With `config.swarm.nodes = 3`, `swarm(nodes: { 0 => [0, 1], 5 => [2, 3] })` fails with `includes unreachable nodes ids`, even though node `0` is valid.

## See Also

- [Swarm Multi-Process](Infrastructure-Swarm-Multi-Process) - Standard Swarm mode documentation
- [Resources Management](Infrastructure-Resources-Management) - Managing system resources
- [Deployment](Infrastructure-Deployment) - Deployment strategies and best practices
