The health views of the Web UI display the status of your consumer groups: as the running Karafka processes report it, and as Kafka stores it for every consumer group in the cluster. Those views allow users to monitor the health of their messages consumption and troubleshoot any issues that may arise including issues related to hanging transactions (LSO issues). It also allows quick identification of performance bottlenecks and can help with capacity planning.

The Health section has three tabs:

- **Topics**: the consumer groups and topics that your Karafka processes report, with drill-down to partitions.
- **Cluster Lags**: lags as Kafka stores them, independent of the consumer processes. See [Cluster Lags](#cluster-lags).
- **Consumer Groups**: every consumer group in the cluster. See [Consumer Groups](#consumer-groups).

The **Trend** column of the Topics tab shows how much the **Total lag** of a topic changed. It compares the two latest statistics emissions of the consumer processes. The consumer processes emit statistics every `statistics.interval.ms` (5 seconds by default), so Trend does not cover a longer time window. A green badge means the lag decreased, yellow means it increased, and grey means the consumer processes reported no change. Partitions of [transactional consumers](Pro-Consumer-Groups-Transactions) report no change, so their lag counts in Total lag but not in Trend.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-health.png" alt="Karafka Web UI health view"/>
</p>

## Per-Topic Aggregation

The health views show one summary row per topic instead of one row per partition, so they stay readable on topics with many partitions. Each topic row shows the total lag, the maximum and average partition lag, a skew flag, LSO risk and the number of paused partitions. Open a topic to drill down into its per-partition overview, lags, offsets, changes and cluster lags.

A topic is flagged as skewed when its lag is concentrated on one or a few partitions instead of being spread evenly. This usually points to a hot or stuck partition, which needs a different response than a topic that lags evenly, even when the totals are the same.

Rows are highlighted by lag: a warning at half of the high-lag threshold, and an error at the threshold itself. For a topic row the average partition lag is compared against the thresholds; for a partition row, its own lag.

The thresholds are configurable under `config.ui.health.lags`:

<table>
  <thead>
    <tr>
      <th>Setting</th>
      <th>Default</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>skew_threshold</code></td>
      <td><code>3</code></td>
      <td>How many times bigger than the average of the topic's other partitions a single partition lag has to be for the topic to be flagged as skewed. Must be greater than <code>1</code>.</td>
    </tr>
    <tr>
      <td><code>skew_minimum</code></td>
      <td><code>1_000</code></td>
      <td>Biggest partition lag below which a topic is never flagged as skewed, so small imbalances do not create noise.</td>
    </tr>
    <tr>
      <td><code>high_threshold</code></td>
      <td><code>10_000</code></td>
      <td>Lag at which a row is highlighted as an error.</td>
    </tr>
    <tr>
      <td><code>warning_ratio</code></td>
      <td><code>0.5</code></td>
      <td>Fraction of <code>high_threshold</code> at which a row is highlighted as a warning.</td>
    </tr>
  </tbody>
</table>

```ruby
Karafka::Web.setup do |config|
  config.ui.health.lags.high_threshold = 50_000
  config.ui.health.lags.skew_threshold = 5
end
```

## Static Membership Identification

When using Kafka's static membership feature (`group.instance.id`), the Web UI displays the static membership ID for each subscription group in consumer reports. This identifier appears in the consumer Subscriptions and Memberships tabs and next to the process in the Overview tab of each topic under **Health → Topics**.

Static membership IDs are particularly useful for:

- **Identifying specific consumers**: Quickly locate a particular consumer instance across restarts
- **Debugging rebalance issues**: Understand which consumers are involved in rebalance events
- **Deployment tracking**: Correlate consumer instances with deployment identifiers
- **Operational monitoring**: Track consumer instances that maintain stable group membership

When a consumer is configured with a `group.instance.id`, this value is displayed alongside other subscription information. For consumers without static membership configured, this field will not appear.

## LSO Freezes Awareness

In the world of Kafka, the Last Stable Offset (LSO) is pivotal in ensuring message integrity and order, especially for idempotent producers. However, at times, the LSO may hang, affecting the consumption of messages and potentially bringing to a standstill any consumers operating at a `read_committed` isolation level. This documentation will shed light on the concept, the problems it may cause, and how the Karafka Web UI can be a lifesaver during such situations.

### Understanding the LSO - Last Stable Offset

The Last Stable Offset (LSO) is a checkpoint marking the last point at which records were successfully committed. It is a significant reference point because any records beyond this point are not considered stable and may not be safely consumed by clients requiring transactional consistency.

### The Risk of LSO Freezes

If the LSO hangs or is stuck, it signifies that new records have yet to be committed beyond this point. When such a scenario happens, all consumers with a `read_committed` isolation level will be unable to proceed. They will have to wait until the LSO issue is resolved, which can be a significant challenge for real-time data processing systems.

### A Beacon in LSO Freezes

The Karafka Web UI is equipped with health views that swiftly identify cases where consumers cannot progress due to a stuck LSO.

Karafka's Web UI has visual cues to indicate potential problems concerning the LSO:

1. **At Risk (Yellow Highlight)**

    - **Scenario**: Consumption is at risk but is still moving forward. This happens when there is still data before reaching the LSO, so the consumer is progressing.
    - **Web UI Indication**: The partition will be highlighted in yellow.
    - **LSO State**: "at_risk"

    <p align="center">
      <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-health-lso1.png" alt="Karafka Web UI LSO At Risk state"/>
    </p>

1. **Stopped (Red Highlight)**

    - **Scenario**: Consumption is halted and cannot move forward. This situation arises when more data is available on the topic, but it lies beyond the LSO, and the consumer has already reached it.
    - **Web UI Indication**: The partition will be highlighted in red, emphasizing that it is stopped.
    - **LSO State**: "stopped".

    <p align="center">
      <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-health-lso2.png" alt="Karafka Web UI LSO Stopped state"/>
    </p>

These visual indicators allow immediate awareness of potential problems, ensuring quick identification and action.

### Conclusion

Awareness of LSO freezes, and its implications is vital for any Kafka-based system. The Karafka Web UI provides a proactive approach to detect and visually indicate such issues, ensuring administrators and users can take quick corrective actions. Regularly monitoring the health view and being aware of the LSO states can be crucial for the functioning of your Kafka-based data processing system.

## Cluster Lags

Unlike many other Web UI features centered around insights from consumer processes and producers, the Cluster Lags functionality offers a direct view into Kafka's perception of lag. This is critical for comprehensive monitoring and management.

Cluster Lags computes lag as the difference between the last stable offset of a partition and the committed offset of the consumer group, because it reads with the default `read_committed` isolation level. These metrics become invaluable in scenarios where consumer processes are not active or experiencing issues. Karafka computes each value from two reads against Kafka, the committed offsets and the partition end offsets, providing an independent and accurate measure of message processing delays.

This feature is handy in environments where:

- Consumer processes are temporarily down or inactive.
- Consumers are misbehaving or not processing messages as expected.

Focusing on the lag data directly from Kafka lets you gain insights into system performance and potential bottlenecks without relying solely on consumer process metrics.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-health-cluster-lags.png" alt="Karafka Web UI cluster lags"/>
</p>

!!! warning "Lag Reporting Limitation for Paused Partitions"

    The Topics tab and other views built on consumer process reports show consumer-reported lag. By default, the lag of a paused partition in these views stays frozen until the partition resumes, even when your producers write new messages to it.

    **Important Notes:**

    - **Cluster Lags** continue to update correctly, as they reflect lag "as Kafka sees it" independent of consumer state
    - Karafka Pro refreshes the lag of long-paused partitions with [Lag Compensation](Pro-Consumer-Groups-Lag-Compensation). It is off by default: `config.internal.statistics.consumer_groups.lag_compensation.interval` is `0`. A value above `0` enables it and sets how often, in milliseconds, Karafka refreshes these lags at most
    - Remember that Web UI is designed for operational monitoring, not as an analytical platform like Datadog

## Consumer Groups

The Consumer Groups tab lists every consumer group in the cluster with its state, as Kafka reports it. This includes groups that the Web UI does not track: groups of other applications, groups of applications that are down, and leftover `empty` groups. The Cluster Lags view links each consumer group to its page.

A consumer group page has four tabs:

- **Overview**: state, protocol, partition assignor and coordinator.
- **Members**: member ID, client ID, host, static membership ID and assignment of each member. A member that runs in a Karafka process reporting to the Web UI links to that process. For `consumer` protocol ([KIP-848](Kafka-New-Rebalance-Protocol)) groups, the tab also has a Target assignment column with the partitions each member moves to during a rebalance.
- **Topics**: total, maximum and average lag of each topic for which the group has committed offsets, with the Delete Offsets action.
- **Committed Offsets**: committed offset and lag of each partition.

The Delete Offsets action deletes the committed offsets of the group for one topic, after a confirmation. The deletion cannot be undone, so the `#delete_offsets?` policy of `ui.policies.consumer_groups` denies it by default. See [Consumer Groups Policies](Pro-Web-UI-Policies#consumer-groups-policies) for how to allow it.

## See Also

- [Monitoring and Logging](Infrastructure-Monitoring-and-Logging) - For comprehensive monitoring best practices
- [Deployment](Infrastructure-Deployment) - For deployment strategies and operational considerations
- [Features](Web-UI-Features) - For an overview of Web UI capabilities
