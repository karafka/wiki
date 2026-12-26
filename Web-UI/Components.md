# Web UI Components

Karafka Web UI visually represents the metrics related to the operation status of Karafka processes.

## How Karafka Web UI Works

- **Tracking**: Every Karafka process is responsible for producing metrics that reflect its operational status. This is done automatically every 5 seconds by default. This periodic data production is termed `tracking`. It captures information granularly, offering insights into individual consumer operations.

- **Processing**: Once the tracking data is produced, it is not displayed directly on the Web UI. Instead, a specialized consumer dedicated to Karafka Web UI aggregates this raw data. The purpose is to transform this raw data into information that is easier to represent and interpret. For this purpose, Karafka employs a separate consumer group, which gets activated when the Web UI is in use. This stage of converting raw data into structured models for presentation is termed `processing`.

- **Presenting**: The Web UI displays the processed data, which shows the status and health of your Karafka processes.

## Active Consumption vs. Storage Topics

Understand how Karafka Web UI interacts with different topics:

- **Reports Topic (Active Consumption)**: The Web UI consumer group actively consumes only the reports topic (`karafka_consumers_reports` by default). You will see this consumer group subscription in your logs. This is the primary data source for tracking and processing consumer states.

- **Commands Topic (Pro Commanding)**: With Karafka Pro and commanding enabled (the Pro default), each consumer process also reads the commands topic (`karafka_consumers_commands` by default) continuously, outside the Web UI consumer group. [Commanding](Pro-Web-UI-Commanding) describes the traffic it generates and how to disable it.

- **Error and State Topics (Read On-Demand)**: The states topic (`karafka_consumers_states` by default) is a compacted key-value store where only the latest aggregated state matters. The errors topic (`karafka_errors` by default) keeps each error as a separate message. While consumer errors and state information are **sent** to these topics by your Karafka processes, the Web UI does **not actively consume** them. Instead, the Web UI reads from these topics on-demand when you access specific pages (e.g., viewing errors in the UI). This is expected behavior and not a misconfiguration.

This design ensures efficient resource usage: only the reports topic and, on Karafka Pro with commanding enabled, the commands topic require continuous processing, while other data is accessed as needed.

Below you can find the diagram of the whole data flow:

<p align="center">
  <img src="https://karafka.io/assets/misc/charts/web-ui-flow.svg" alt="karafka web ui data flow"/>
</p>

!!! note "Diagram Is an Abstract Flow"

    This is an **abstract** flow visualization. Karafka Web UI works well even when there is one `karafka server` process running.
