# Web UI Features

Karafka Web UI contains several features allowing you to understand your system's karafka consumption process.

Below you can find a description of the most important features you can use.

!!! info "Web UI Enhancements in Karafka Pro"

    [Karafka Pro](https://karafka.io/#become-pro) adds many additional Web UI metrics and functionalities.

!!! tip "Web UI Scope and Simplifications"

    Karafka Web UI does not aim to be a full analytical platform for tracking and measuring all data from Kafka with extreme accuracy. Due to technical reasons, some simplifications have been made. Karafka offers [instrumentation API](Infrastructure-Monitoring-and-Logging), allowing you to craft instrumentation matching your use cases. While certain graphs and metrics may not always be fully accurate, they should provide an overall understanding of the system state.

## Dashboard

!!! info "More Dashboard Graphs in Karafka Pro"

    [Karafka Pro](https://karafka.io/#become-pro) adds more graphs to the dashboard.

The dashboard provides an all-encompassing insight into your Karafka operations. It is an indispensable tool for anyone looking to monitor, optimize, and troubleshoot their Karafka processes. With its user-friendly interface and detailed metrics, you have everything you need to ensure the smooth running of your Kafka operations.

!!! note "Dashboard Totals Count Consume Attempts"

    The `Messages` and `Batches` totals count each consume attempt, not each produced message. Karafka counts a batch before it is processed, so a batch that fails and is retried counts again. The totals also include the batches and messages of the Web UI's own consumer of the `karafka_consumers_reports` topic. See [this FAQ entry](Basics-FAQ-Web-UI#why-are-message-and-batch-numbers-increasing-even-though-i-havent-sent-any-messages) for why the totals grow when your application does not produce messages.

<img src="https://karafka.io/assets/misc/printscreens/web-ui/dashboard.png" alt="karafka web dashboard view" />

## Consumers

!!! info "More Consumer Metrics in Karafka Pro"

    [Karafka Pro](https://karafka.io/#become-pro) adds more consumer metrics and detailed consumer inspection.

The consumers status view allows users to view and monitor the performance of Kafka-running consumers. The page displays real-time data and aggregated metrics about the status of the consumers, such as their current offset, lag, the current state of consumers, and others.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/consumers.png" alt="karafka web consumers view" />
</p>

The following metrics are available for each consumer:

- `Started` - The moment when the given consumer process was started.
- `Memory` - RSS (Resident Set Size) measures memory usage in an operating system. It represents the portion of a process's memory held in RAM and is "resident" in the system.
- `Utilization` - Compares the number of threads actively processing data at a given moment against the total number of threads in a given process.
- `Total lag` - Sumed lag from all the partitions actively consumed by a given process.

### Consumer Group Join States

!!! info "Join State Is a Karafka Pro Feature"

    The `join_state` field is only rendered in [Karafka Pro](https://karafka.io/#become-pro).

The `join_state` field reflects the internal state of the librdkafka consumer group handler. It indicates where in the Kafka group coordination protocol the consumer currently sits. Understanding these states is useful when diagnosing rebalance delays, stalled consumers, or unexpected group membership behavior.

<table>
  <thead>
    <tr>
      <th>State</th>
      <th>Meaning</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>init</code></td>
      <td>Consumer has just started. No group join has been attempted yet.</td>
    </tr>
    <tr>
      <td><code>wait-join</code></td>
      <td>JoinGroup request sent to the broker; awaiting the broker's response.</td>
    </tr>
    <tr>
      <td><code>wait-metadata</code></td>
      <td>Waiting for a cluster metadata refresh before (re)joining the group. This state is only entered during a proper join or rejoin, not routine metadata updates.</td>
    </tr>
    <tr>
      <td><code>wait-sync</code></td>
      <td>SyncGroup request sent to the broker (follower path); awaiting the group leader's partition assignment.</td>
    </tr>
    <tr>
      <td><code>wait-assign-call</code></td>
      <td>Assignment received from the broker; waiting for the application's assign callback to complete before consumption can begin.</td>
    </tr>
    <tr>
      <td><code>wait-unassign-call</code></td>
      <td>Waiting for the application's revoke callback to complete before partitions are surrendered.</td>
    </tr>
    <tr>
      <td><code>wait-unassign-to-complete</code></td>
      <td>Revoke callback finished; waiting for the full partition unassignment to be processed internally. Occurs during eager (non-cooperative) rebalances.</td>
    </tr>
    <tr>
      <td><code>wait-incr-unassign-to-complete</code></td>
      <td>Waiting for a partial (incremental) partition unassignment to finish. Occurs during cooperative rebalances where only a subset of partitions is being revoked.</td>
    </tr>
    <tr>
      <td><code>steady</code></td>
      <td>Consumer is synchronized and fully assigned. This is the normal healthy operating state. The assignment may be empty if no partitions were allocated to this consumer instance.</td>
    </tr>
  </tbody>
</table>

## Jobs

!!! info "More Job Metrics in Karafka Pro"

    [Karafka Pro](https://karafka.io/#become-pro) adds more metrics to the jobs view.

This page provides a real-time view of the jobs that are currently being processed, including information such as:

- `Process` - Process name where the job is running.
- `Topic` - Topic and partition which the job is processing.
- `Consumer` - Class of the consumer that is running.
- `Type` - Type of work: `#consume`, `#revoked`, `#shutdown`, `#tick`, or `#eofed`
- `Started at` - Since when the job is running.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/jobs.png" alt="karafka web jobs view" />
</p>

## Health

!!! info "Health Is a Karafka Pro Feature"

    The Health dashboard is part of [Karafka Pro](https://karafka.io/#become-pro).

This dashboard shows the health and lags of consumer groups, as Karafka processes report them and as Kafka stores them.

[Here](Pro-Web-UI-Health) you can learn more about the information available in this dashboard view.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/health.png" alt="karafka web health view" />
</p>

## Routing

The Routing UI view allows users to inspect Karafka's routing configuration, including details about particular topics. It recognizes the routing patterns, though it is worth remembering that it can take Karafka Web UI up to 5 minutes to identify and map newly detected topics due to the internal caching layer (this delay is at most 5 seconds outside `production`).

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/routing1.png" alt="karafka web routing view" />
</p>

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/routing2.png" alt="karafka web routing view" />
</p>

## Explorer

!!! info "Data Explorer Is a Pro Feature"

    The Data Explorer is part of [Karafka Pro](https://karafka.io/#become-pro).

Karafka Data Explorer is an essential tool for users seeking to navigate and comprehend the data produced to Kafka. Offering an intuitive interface and a deep understanding of the routing table, the Explorer ensures that users can access deserialized data effortlessly for viewing. You can read more about it [here](Pro-Web-UI#explorer).

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/explorer3.png" alt="karafka web explorer view" />
</p>

## Search

!!! info "Search Is a Pro Feature"

    The Search feature is part of [Karafka Pro](https://karafka.io/#become-pro).

The Search feature is a tool that enables users to search and filter messages efficiently. This feature allows users to search within one or multiple partitions and start from a specific time or offset. Users can also apply custom matchers to payloads, keys, or headers and use custom deserializers for data.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-search1.png" alt="karafka web search view" />
</p>

!!! info "Filtering Listings Is a Separate Pro Feature"

    A keyword filter box that narrows down listings (consumers, jobs, cluster, and more) is a separate Pro feature from Explorer Search above. See [Filtering](Pro-Web-UI-Filtering).

## Errors

A Karafka errors page UI view allows users to inspect errors occurring during messages consumption and production, including all the asynchronous errors coming from `librdkafka`. It includes the following information:

!!! note "Tracking Errors From Your Own Producers"

    Production errors are tracked automatically for `Karafka.producer`, the Web UI producer, and any additional producer you create after `Karafka::Web.enable!` has run. Only producers created **before** the Web UI is enabled need to be subscribed manually. See [Monitoring Non-Default Producer Instances](Web-UI-Configuration#monitoring-non-default-producer-instances) for details.

- `Origin` - Topic and partition from which the error comes or code location for non-consumption related errors.
- `Process name` - Name of the process on which the error occurred.
- `Error` - Error type.
- `Occurred at` - Moment in time when the error occurred.
- `Backtrace` - Full backtrace that shows the sequence of methods and calls that lead up to an exception (an error). Gem and Ruby frames are muted, so the application frames stand out. The directory prefix that the application paths share is collapsed behind an ellipsis, with a toggle to show the full paths.

The Errors page lists only partition 0 of the errors topic. When the errors topic has more than one partition, the page shows a notice with the partition count and the partitions it does not list. [Karafka Pro](Pro-Web-UI#errors) lists the errors from all partitions.

For `ForcefulShutdownError` entries specifically, the details table also includes `active_listeners`, `alive_workers`, and `in_processing` (per-job blocking/non-blocking status), giving you visibility into what was still running when the forceful shutdown happened.

For failed message deliveries (`librdkafka.dispatch_error` entries), the details table includes the `topic`, `partition`, and `offset` of the message and its delivery outcome:

- `delivery_status` - Persistence status of the message, shown as a badge: `persisted`, `possibly persisted`, or `not persisted`.
- `latency_ms` - Time from producing the message until the delivery report, in milliseconds.
- `broker_id` - ID of the broker the message was produced to, when known.

See [Persistence Status, Latency, and Broker ID](WaterDrop-Usage#persistence-status-latency-and-broker-id) for what each status means.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/errors1.png" alt="karafka web errors view" />
</p>

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/errors2.png" alt="karafka web error view" />
</p>

## DLQ / Dead

!!! info "DLQ Dashboard Is a Pro Feature"

    The DLQ dashboard is part of [Karafka Pro](https://karafka.io/#become-pro).

The Dead Letter Queue (DLQ) dashboard allows users to view messages that have failed to be processed. These messages were skipped and moved to the Dead Letter Queue topic with their original details.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/dlq1.png" alt="karafka web dlq view" />
</p>

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/dlq2.png" alt="karafka web dlq view" />
</p>

## Cluster

The Cluster dashboard view displays information about the status of the Kafka cluster and the topics list. For each partition, the replication view shows the actual leader, replica, and in-sync (ISR) broker ids as badges, rather than just replica/ISR counts. The leader is emphasized and out-of-sync replicas are highlighted.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/cluster1.png" alt="karafka web cluster view" />
</p>

!!! info "Broker Details in Karafka Pro"

    [Karafka Pro](https://karafka.io/#become-pro) adds a details page for each broker that lists its configuration.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-cluster-broker.png" alt="karafka web broker details view" />
</p>

!!! info "Cluster ACLs in Karafka Pro"

    [Karafka Pro](https://karafka.io/#become-pro) adds an ACLs tab to the Cluster view that lists the ACL rules of the cluster.

The ACLs tab is read-only. It lists each rule with its `Resource`, `Name`, `Pattern`, `Principal`, `Host`, `Operation`, and `Permission`, and supports filtering, sorting, and pagination. To create or delete ACL rules, use the [Admin ACLs API](Infrastructure-Admin-Acls-API).

An empty listing shows `No ACLs to show: the cluster has none, does not enforce authorization, or the Web UI user cannot describe ACLs.` The Web UI cannot tell these three cases apart.

Some rules use a resource type or operation that cannot be decoded, such as a delegation-token rule or a token-related operation. When such a rule is present, the Web UI cannot list the rules. It shows `The ACL rules of this cluster cannot be listed.` with the reason instead of the table.

In Pro, the Distribution view shows how partitions are spread across brokers: a chart of leader partitions per broker, plus each broker's leader, follower and replica counts, their shares, and out-of-sync replicas. Brokers that carry noticeably more or less than their share are flagged, which helps you spot an unbalanced cluster before it becomes a hot spot. You can open the view for a single broker to see its partitions.

## Status

The Karafka Web UI status page allows you to check and troubleshoot the state of your Karafka Web UI integration with your application.

It can help you identify and mitigate problems that would cause the Web UI to malfunction or misbehave. If you see the `404` page or have issues with Karafka Web UI, this page is worth visiting.

It is accessible regardless of connection permissions to Kafka and can be found under the `/status` path of your Karafka Web installation.

Each check may display one of the following statuses:

<table>
    <thead>
        <tr>
          <th>Check Status</th>
          <th>Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
          <td>Success</td>
          <td>All is good, and the given check has passed.</td>
      </tr>
      <tr>
          <td>Failure</td>
          <td>Check has failed. Additional information should be provided to explain the nature of the issue.</td>
      </tr>
      <tr>
          <td>Halted</td>
          <td>The Web UI did not run the check because an earlier check failed. The box of the halted check shows the name of the failed check that must pass first.</td>
      </tr>
      <tr>
          <td>Warning</td>
          <td>Check passed but flagged a potential issue worth reviewing (e.g. low replication factor, incompatible schema, missing Pro subscription). Does not halt subsequent checks.</td>
      </tr>
    </tbody>
</table>

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/status.png" alt="karafka web status view" />
</p>

## See Also

- [Web UI Getting Started](Web-UI-Getting-Started) - Quick start guide for setting up Karafka Web UI
- [Pro Web UI](Pro-Web-UI) - Advanced Pro features for Web UI
- [Monitoring and Logging](Infrastructure-Monitoring-and-Logging) - Monitoring and logging strategies
- [Web UI About](Web-UI-About) - Introduction and overview of Karafka Web UI
