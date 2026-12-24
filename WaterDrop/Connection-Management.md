WaterDrop provides advanced connection management features that complement the process of handling the native connection in librdkafka, helping to optimize resource usage and maintain efficient connections to Kafka brokers. These features are particularly valuable in the environments with varying message production patterns.

## Connection Management Background

Understanding how connections are managed across the stack is essential for effective resource optimization.

### librdkafka Native Connection Management

librdkafka features built-in connection management through configuration options, such as `connections.max.idle.ms`, which automatically closes unused broker connections after a specified idle period. However, librdkafka has an important limitation: **the leader connection (bootstrap connection) is never closed** because it must remain open to receive cluster metadata updates, partition leadership changes, and other administrative information.

### Kafka Broker Connection Reaping

Kafka brokers themselves also manage connections through their own connection reaper mechanisms, closing idle client connections based on the server-side configuration.

### WaterDrop Enhancement

 Automatic idle producer disconnection feature of WaterDrop fills a critical gap by providing a **complete producer-level disconnection**, including the leader connection that librdkafka keeps open. When WaterDrop disconnects an idle producer, it performs a full shutdown and establishes fresh connections (including a new leader connection), when the producer becomes active again.

#### Key Advantages

- **Addressing the leader connection limitation**: Unlike native idle connection handling in librdkafka, WaterDrop can close all connections, including the persistent leader connection.
- **Producer-level control**: WaterDrop operates at the producer instance level rather than individual broker connections.
- **Complete resource cleanup**: When idle disconnection is enabled, WaterDrop closes all the connections of an idle producer.

## Automatic Idle Producer Disconnection

The automatic idle producer disconnection feature allows WaterDrop to automatically disconnect entire producers, along with all their connections, when they have been inactive for a specified period. This feature offers more effective resource management compared to the native idle connection handling provided by librdkafka.

### Configuring automatic idle producer disconnection

To enable automatic idle producer disconnection, create a new WaterDrop producer instance and set the timeout with a configuration block:

```ruby
producer = WaterDrop::Producer.new do |config|
  config.idle_disconnect_timeout = 60_000 # Disconnect after 60 seconds of inactivity
  config.kafka = {
    'bootstrap.servers': 'localhost:9092'
  }
end
```

**Result:** The producer automatically disconnects after 60 seconds of inactivity and establishes fresh connections when it becomes active again.

### Configuration Options

<table>
  <thead>
    <tr>
      <th>Value</th>
      <th>Behavior</th>
      <th>Use Case</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>0</code></td>
      <td>Disables automatic disconnection</td>
      <td>High-frequency producers or when connection persistence is critical</td>
    </tr>
    <tr>
      <td><code>&gt;= 30,000</code></td>
      <td>Disconnects after specified milliseconds of inactivity</td>
      <td>Low-frequency producers or resource-constrained environments</td>
    </tr>
  </tbody>
</table>

!!! note "Minimum Timeout"

    The minimum timeout allowed is 30 000 milliseconds. Values below 30 000 result in a configuration error.

### Idle Disconnection Mechanism

The idle disconnection feature monitors producer activity and automatically disconnects the producers that have not transmitted messages within the configured timeout period. The following process is applied.

1. **Activity Monitoring**: WaterDrop tracks the last message transmission time for each producer.
2. **Timeout Check**: WaterDrop periodically checks if producers have exceeded the idle timeout.
3. **Safe Disconnection**: WaterDrop disconnects only the producers that are in a safe state (no pending operations).
4. **Automatic Reconnection**: The producers automatically reconnect when new messages need to be sent.

### Usage Scenarios

#### Low-Frequency Background Jobs

For applications that send messages sporadically such as background job notifications, configure your producer with the following settings:

```ruby
# Configure for background job producer
job_producer = WaterDrop::Producer.new do |config|
  config.id = 'background_jobs'
  config.idle_disconnect_timeout = 300_000 # 5 minutes
  config.kafka = {
    'bootstrap.servers': 'localhost:9092'
  }
end

# Producer will disconnect after 5 minutes of no activity
# and reconnect automatically when needed
job_producer.produce_async(topic: 'job_notifications', payload: job_data)
```

#### Resource-Constrained Environments

In environments where connection limits or memory usage are concern, configure your producer with the following settings:

```ruby
# Configure for efficient resource usage
efficient_producer = WaterDrop::Producer.new do |config|
  config.idle_disconnect_timeout = 60_000 # Disconnect quickly when idle
  config.kafka = {
    'bootstrap.servers': 'localhost:9092',
    'socket.keepalive.enable': true
  }
end
```

#### High-Frequency Producers

For producers that send messages continuously, disable the feature:

```ruby
# Disable for high-frequency producers
stream_producer = WaterDrop::Producer.new do |config|
  config.idle_disconnect_timeout = 0 # Keep connections persistent
  config.kafka = {
    'bootstrap.servers': 'localhost:9092'
  }
end
```

### Monitoring and Observability

When you use idle disconnection, track the producer connection lifecycle with the following event subscriptions to the WaterDrop instrumentation system:

```ruby
# Subscribe to connection events on the producer's own instance monitor
# (producer.connected / producer.disconnected are instance-level events,
# not available on the class-level WaterDrop.monitor)
producer.monitor.subscribe('producer.disconnected') do |event|
  puts "Producer #{event[:producer_id]} disconnected due to inactivity"
end

producer.monitor.subscribe('producer.connected') do |event|
  puts "Producer #{event[:producer_id]} connected"
end
```

### Performance Considerations

Understanding the performance implications of idle disconnection will help you make informed decisions about timeout configuration for your specific use case. While this feature provides significant resource and cost benefits, it is important to consider the potential impact on message delivery patterns and connection overhead in your application architecture.

#### Benefits

- **Reduced Resource Usage**: Fewer idle TCP connections consume less system resources.
- **Fewer Broker Connections**: Brokers hold fewer open connections, because a disconnected idle producer closes all of its connections, including the leader connection.
- **Cost Optimization**: Reduces network overhead in cloud environments.

#### Trade-offs

- **Reconnection Latency**: First message after disconnection incurs reconnection overhead.
- **Metadata Refresh**: Reconnecting producers need to refresh topic metadata.

## Interaction with librdkafka Connection Settings

WaterDrop's idle disconnection works alongside librdkafka's native connection management. Understanding their interaction helps optimize your connection strategy:

### Complementary Configuration

```ruby
producer = WaterDrop::Producer.new do |config|
  config.idle_disconnect_timeout = 300_000 # WaterDrop: disconnect entire producer after 5 minutes
  config.kafka = {
    'bootstrap.servers': 'localhost:9092',
    'connections.max.idle.ms': 60_000 # librdkafka: close individual broker connections after 1 minute
  }
end
```

In this configuration:

1. **librdkafka** closes unused individual broker connections after 1 minute, but keeps the leader connection open
2. **WaterDrop** performs complete producer disconnection (including leader connection) after 5 minutes of no activity
3. This provides two levels of resource optimization: broker-level and producer-level

### Timing Considerations

Set `idle_disconnect_timeout` higher than the client-side `connections.max.idle.ms` (the librdkafka setting in `config.kafka`) so that librdkafka's per-connection cleanup runs first and WaterDrop's full-producer disconnection is only needed as the second tier.

The most important external constraint is the idle timeout of anything between the client and the brokers. Kafka brokers have their own server-side `connections.max.idle.ms` that controls when they close idle client connections with a graceful TCP FIN (the broker-side default on MSK is 600,000ms). librdkafka detects a FIN promptly and retries in-flight messages, so a clean broker reap is typically handled transparently. More dangerous are silent-drop sources: network intermediaries such as AWS NLB, NAT gateways, and firewalls, and - on EC2 Nitro v6 instances - the instance's own ENI. These drop TCP state after their idle timeout (AWS NLB default and the Nitro v6 ENI default are both 350 seconds) without sending a FIN. librdkafka believes the socket is still live, and the next ProduceRequest stalls until the message's delivery budget expires.

Setting `idle_disconnect_timeout` below these thresholds ensures the producer recycles connections proactively, before either the broker or network gear can reach their idle timeouts:

```ruby
producer = WaterDrop::Producer.new do |config|
  config.idle_disconnect_timeout = 300_000          # WaterDrop: disconnect entire producer after 5 min
  config.kafka = {
    'bootstrap.servers': 'localhost:9092',
    'connections.max.idle.ms': 60_000               # librdkafka: close individual broker connections after 1 min
  }
end
```

For AWS MSK, the applicable idle timeout depends on your network architecture and EC2 instance generation. In-VPC clients connecting directly to broker ENIs on Nitro v5 or earlier face only the broker's 600-second graceful close. On Nitro v6 instances (the newest generation, including the Graviton `*9g` families), the instance ENI silently drops idle connection-tracking state at 350 seconds even for direct-ENI traffic. When using PrivateLink or an NLB for cross-account or cross-VPC access, the NLB's 350-second idle timeout (default) also applies and causes a silent drop. In all cases, set `idle_disconnect_timeout` below the **shortest** idle timeout in your specific deployment:

```ruby
producer = WaterDrop::Producer.new do |config|
  config.idle_disconnect_timeout = 300_000          # 5 min - below the 350s Nitro v6 ENI / NLB timeout
  config.kafka = {
    'bootstrap.servers': ENV['KAFKA_URL'],
    'socket.keepalive.enable': true,                # enable OS keepalives; also tune net.ipv4.tcp_keepalive_time below the shortest idle timeout
    'connections.max.idle.ms': 240_000              # recycle non-leader broker connections at 4 min
  }
end
```

This produces a natural ordering:

- `connections.max.idle.ms` (4 min) recycles unused non-leader broker connections
- `idle_disconnect_timeout` (5 min) performs full producer shutdown including the leader connection
- The broker reaper (600s), the Nitro v6 ENI idle timeout (350s), and any NLB idle timeout (default 350s) never fire on your client connections

Enabling `socket.keepalive.enable` only sets `SO_KEEPALIVE`; the OS keepalive timers still default to 7,200 seconds (2 hours), so you must also lower `net.ipv4.tcp_keepalive_time` below the shortest idle timeout for probes to fire in time. See the [AWS MSK Guide](Infrastructure-AWS-MSK-Guide#ec2-nitro-v6-idle-connection-reaping) for the recommended host-level keepalive sysctl values and the EC2 Nitro v6 details.

For high-frequency producers that are continuously active, set `idle_disconnect_timeout = 0` to disable the feature and keep connections persistent.
