The Enhanced Web UI, aside from all the features from the OSS version, also offers additional features and capabilities not available in the free version, making it a better option for those looking for more robust monitoring and management capabilities for their Karafka applications. Some of the key benefits of the Enhanced Web UI version include the following:

- Enhanced consumers utilization metrics providing much better insights into processes resources utilization.
- Consumer process inspection to quickly analyze the state of a given consuming process.
- Consumer jobs inspection to view currently running jobs on a per-process basis.
- Health dashboard containing general consumption overview information
- Data Explorer allowing for viewing and exploring the data produced to Kafka topics. It understands the routing table and can deserialize data before it is displayed.
- Enhanced error reporting allowing for backtrace inspection and providing multi-partition support.
- DLQ / Dead insights allowing to navigate through DLQ topics and messages that were dispatched to them.
- Consumer Processes Commanding from the Web interface.

## Getting Started

Karafka Web UI will automatically switch to the Pro mode when Karafka Pro is in use.

There are **no** extra steps needed unless you want to completely disable consumers processes management.

## Dashboard

The dashboard provides an all-encompassing insight into your Karafka operations. It is an indispensable tool for anyone looking to monitor, optimize, and troubleshoot their Karafka processes. With its user-friendly interface and detailed metrics, you have everything you need to ensure the smooth running of your Kafka operations.

<img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-dashboard.png" alt="karafka web pro dashboard view" />

## Consumers

Enhanced consumer view reports all of the metrics available in the OSS version but also reports:

- Machine memory usage
- Machine memory available
- Average CPU load from the last minute, 5 minutes, and 15 minutes
- Threads utilization from the last 60 seconds

Those metrics can allow you to identify bottlenecks (CPU vs. IO) in your Karafka consumers.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-consumers-performance.png" alt="Karafka Web UI consumers performance view"/>
</p>

### Consumer Process Inspection

Consumer process inspection view provides real-time visibility into the performance and behavior of a given consumer process and its Kafka subscriptions.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-consumer-subscriptions.png" alt="Karafka Web UI consumer process subscriptions view"/>
</p>

The Memberships tab lists one row per subscription group of the process, with its consumer group, member ID, static membership ID, state and join state. The member ID is the one that the Members tab of the [Health Consumer Groups](Pro-Web-UI-Health#consumer-groups) view lists for the group.

### Consumer Jobs Inspection

The consumer jobs inspection view provides real-time visibility into the jobs running at the current moment on a given consumer instance.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-consumer-jobs.png" alt="Karafka Web UI consumer jobs view"/>
</p>

### Consumer Details Inspection

This feature offers users a detailed look into each process's current state report. It is a valuable tool for thorough debugging and precise per-process inspection.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-consumer-details.png" alt="Karafka Web UI consumer details view"/>
</p>

### Commanding

This feature has its own dedicated documentation that you can access [here](Pro-Web-UI-Commanding).

## Health

This dashboard shows the health and lags of consumer groups, as Karafka processes report them and as Kafka stores them.

[Here](Pro-Web-UI-Health) you can learn more about the health information available in this dashboard view.

## Topics Insights

The "Topics Insights" feature in Karafka Pro Web UI is a suite designed to provide users with detailed information and analytics about their Kafka topics. This feature is crucial for developers who must ensure optimal configuration and performance of their Kafka topics. You can learn more about this feature [here](Pro-Web-UI-Topics-Insights).

## Explorer

The "Web UI Explorer" in Karafka Pro Web UI provides detailed insights and analytics about Kafka messages. Essential for developers, it helps monitor, debug, and optimize Kafka applications. Learn more [here](Pro-Web-UI-Explorer)

## Search

The Search feature is part of the Karafka Web UI Explorer, but due to its complexity, it has its dedicated section that can be found [here](Pro-Web-UI-Search).

## Filtering

A keyword filter box is added to nearly every data-heavy listing (consumers, jobs, cluster, recurring tasks, health views, and more), letting you narrow down a listing without opening the Explorer. It is distinct from Search above. See [Filtering](Pro-Web-UI-Filtering) for details.

## Recurring Tasks

You can manage and monitor [recurring tasks](Pro-Recurring-Tasks):

- **Inspect Tasks**: View detailed information on each task, including status, next execution, and last execution result.
- **Control Tasks**: Enable, disable, or trigger tasks directly from the UI.
- **View Logs**: Access and explore execution logs to track task performance and troubleshoot issues.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/recurring-tasks.png" alt="Karafka Web UI recurring tasks view"/>
</p>

## Scheduled Messages

You can monitor and manage scheduled messages:

- **Daily Dispatch Estimates**: View estimates of messages scheduled for dispatch across partitions, aiding in operational planning.
- **Loading State Monitoring**: Monitor the loading state of partitions to ensure readiness, especially after nightly reloads.
- **Message Exploration**: Access detailed information about messages, queued for future dispatch, including scheduled times and payload details.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/scheduled_messages.png" alt="karafka web scheduled messages state" />
</p>

## Errors

Enhanced Web UI errors provide a few enhancements:

- Supports error tracking on a high-scale due to the support of multiple partitions for the error topic.
- Supports errors backtrace reporting in the dashboard.
- Links the `Origin` badge on the errors list to the Explorer: to the last offset of the failed batch when it is known, else to the partition, else to the topic.

It allows for easier debuggability and error exploration, enabling users to perform real-time data analysis and troubleshoot issues faster.

Errors list:

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-errors1.png" alt="Karafka Web UI errors list"/>
</p>

Error details:

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-errors2.png" alt="Karafka Web UI error details"/>
</p>

## DLQ / Dead

Dead insights allowing to navigate through DLQ topics and messages that were dispatched to them.

!!! tip "Automatic Qualification of DLQ Topics"

    Web UI will automatically classify any topics that contain `dlq` or `dead_letter` in their names - irrespective of case - as Dead Letter Queue (DLQ) topics. This means topics labeled with variations such as `DLQ`, `dlq`, `Dead_Letter`, or `DEAD_LETTER` will be viewed and managed under the DLQ view.

    The `config.ui.dead_letter_queue_patterns` setting controls this match and defaults to `[/(dlq)|(dead_letter)/i]`. Add patterns to this array to include topics with other names, for example in a multi-app setup where routing does not define them.

Dead Letter Queue Topics list:

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-dead1.png" alt="Karafka Web UI DLQ topics list"/>
</p>

DLQ dispatched per message view:

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/dlq2.png" alt="Karafka Web UI DLQ per message view"/>
</p>

## Branding

This feature allows you to set an environment-specific notice and a menu label to distinguish between different environments like production, development, and staging. This helps prevent confusion and mistakes when managing various environments.

This feature has its own dedicated documentation that you can access [here](Pro-Web-UI-Branding).

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/branding1.png" alt="Karafka Web UI with a production branding label and notice"/>
</p>

## Policies

Karafka's Web UI includes a policies engine that provides granular control over user actions across all UI components. This engine allows administrators to define and enforce policies on what specific users can view and do within the Web UI.

This feature has its own dedicated documentation that you can access [here](Pro-Web-UI-Policies).

## Custom Styling

Web UI supports the ability to customize the appearance and behavior of the interface through custom CSS and JavaScript. This feature allows you to adapt the Web UI to match your organization's branding, enhance usability for specific use cases, or add visual indicators for different environments.

Custom styling can be configured using two settings in the Web UI configuration:

```ruby
Karafka::Web.setup do |config|
  # Custom CSS configuration
  config.ui.custom.css = '/path/to/your/custom.css'
  # or inline CSS
  config.ui.custom.css = '.dashboard { background-color: #f5f5f5; }'

  # Custom JavaScript configuration
  config.ui.custom.js = '/path/to/your/custom.js'
  # or inline JavaScript
  config.ui.custom.js = 'document.addEventListener("DOMContentLoaded", () => { console.log("JS loaded"); });'
end
```

Both `custom.css` and `custom.js` settings accept either:

- A file path to a CSS or JavaScript file
- A string containing inline CSS or JavaScript code
- `false` to disable custom styling (default)

Example result of a custom stylesheet that adds an environment banner:

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-custom-styling.png" alt="Karafka Web UI with a custom stylesheet environment banner"/>
</p>

### CSS Targeting by Controller and Action

For more granular styling, the Web UI automatically adds special CSS classes to the `<body>` element, except on exception pages:

- `.controller-NAME` - Contains the current controller name (e.g., `controller-dashboard`)
- `.action-NAME` - Contains the current action name (e.g., `action-index`)

These classes allow you to target specific pages or views with your custom CSS:

```css
/* Style only the dashboard page */
body.controller-dashboard {
  background-color: #f8f9fa;
}

/* Style a specific action within a controller */
body.controller-consumers.action-show .stats-card {
  border-left: 4px solid #28a745;
}

/* Style error pages differently */
body.controller-errors {
  background-color: #fff8f8;
}
```

### Custom Navigation Links

You can add your own items to the Web UI sidebar navigation with the `config.ui.custom.nav_erb` setting. The Web UI renders them below the default menu items. This is useful for "Back to app" links or other quick access actions.

```ruby
Karafka::Web.setup do |config|
  # Path to an ERB template file
  config.ui.custom.nav_erb = '/path/to/your/custom_nav.erb'
  # or an inline ERB template
  config.ui.custom.nav_erb = <<~ERB
    <li>
      <a class="sidebar-nav-item" href="/">
        <span class="sidebar-nav-item-label">Back to app</span>
      </a>
    </li>
  ERB
end
```

The `custom.nav_erb` setting accepts either:

- A file path to an ERB template
- A string containing an inline ERB template
- `false` to disable custom navigation links (default)

If the value is not a path to an existing file, the Web UI renders it as an inline ERB template.

### Compatibility Notes

- Custom CSS and JavaScript are loaded after the default styles and scripts
- The custom styling feature respects the Web UI's dark mode settings
- Custom assets are properly cached by the browser for optimal performance
- Custom styling is applied to all pages, including error pages

When used in combination with the Branding feature, custom styling provides a way to tailor the Karafka Web UI to your organization's needs.

## Topics Management

The "Topics Management" feature in Karafka Web UI allows you to create, delete, configure, and manage Kafka topics directly from the web interface without command-line tools. You can create topics with custom settings, safely remove unused topics, adjust configurations, and scale throughput by increasing partition counts.

This feature has dedicated documentation that you can access [here](Pro-Web-UI-Topics-Management).

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-topics-management-configuration.png" alt="Karafka Web UI topic configuration view"/>
</p>

## See Also

- [Web UI Features](Web-UI-Features) - Overview of all Web UI features and capabilities
- [Pro Web UI Explorer](Pro-Web-UI-Explorer) - Deep dive into message exploration and data browsing
- [Pro Web UI Health](Pro-Web-UI-Health) - Monitor consumer health and system status
- [Pro Web UI Topics Management](Pro-Web-UI-Topics-Management) - Manage Kafka topics through the Web UI
