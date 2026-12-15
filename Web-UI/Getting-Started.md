# Getting Started with the Web UI

Karafka Web UI is shipped as a separate [gem](https://rubygems.org/gems/karafka-web) with minimal dependencies.

To use it:

1. Make sure Apache Kafka is running. You can start it by following instructions from [here](Kafka-Setup).

1. Make sure you have the [listed OS commands](#external-shellos-required-commands) available; if not, install them. Not all Docker images and OSes have them out-of-the-box.

1. Add Karafka Web UI to your `Gemfile`:

    ```shell
    bundle add karafka-web
    ```

1. Run the following command to install the karafka-web in your project:

    ```shell
    # For production you should add --replication-factor N
    # Where N is the replication factor you want to use in your cluster
    bundle exec karafka-web install
    ```

    !!! warning "Karafka Web UI Installation Guidance"

        Ensure that `karafka server` is **not** running during the Web UI installation process and that you only start `karafka server` instances **after** running the `karafka-web install` command. Otherwise, if you use `auto.create.topics.enable` set to `true`, Kafka may accidentally create Web UI topics with incorrect settings, which may cause extensive memory usage and various performance issues.

    !!! warning "Essential Environment Migration Step"

        After Web UI is installed, `bundle exec karafka-web migrate` has to be executed on **each** of the environments to create all the needed topics with appropriate configurations.

1. Mount the Web interface in your Ruby on Rails application routing:

    ```ruby
    require 'karafka/web'

    Rails.application.routes.draw do
      # other routes...

      mount Karafka::Web::App, at: '/karafka'
    end
    ```

    Or use it as a standalone Rack application by creating `karafka_web.ru` rackup file with the following content:

    ```ruby
    # Require your application code here and then...

    require_relative 'karafka.rb'

    run Karafka::Web::App
    ```

    !!! tip "`config.ui.sessions.secret` Usage"

        The `config.ui.sessions.secret` setting is used exclusively within the context of the Web UI server, such as Puma or Unicorn, and is not used outside of the Web UI HTTP application. While this configuration is always required, it does not affect the `karafka server` or any other components except the Web UI.

        This secret is critical for cookie management, ensuring secure sessions. It must be consistent across all web server processes in a given environment, meaning there should be one unique secret per environment. CSRF protection is handled separately via the `Sec-Fetch-Site` header and does not depend on this secret.

1. Enjoy Karafka Web UI.

    If you do everything right, you should see this in your browser:

    <p align="center">
      <img src="https://karafka.io/assets/misc/printscreens/web-ui.png" alt="Karafka Web UI"/>
    </p>

## Karafka Web CLI commands

The Karafka Web UI has CLI (Command-Line Interface) commands to facilitate its setup, management, and customization. Below is a detailed breakdown of these commands and their specific functionalities.

<table border="1">
    <thead>
        <tr>
            <th>Command</th>
            <th>Description</th>
            <th>Usage</th>
            <th>Parameters</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>install</td>
            <td>Installs the Karafka Web UI, creates necessary topics, populates initial zero state, and updates the <code>karafka.rb</code> file. Ensures the empty UI is displayed even if no <code>karafka server</code> processes are running.</td>
            <td><code>karafka-web install [--replication-factor=<value>]</code></td>
            <td><code>replication_factor</code>: Optional. Replication factor to use. Defaults to 1 if the cluster has a single broker, otherwise 2.</td>
        </tr>
        <tr>
            <td>migrate</td>
            <td>Creates missing topics and missing zero states. Necessary for each environment where you want to use the Web UI.</td>
            <td><code>karafka-web migrate [--replication-factor=<value>]</code></td>
            <td><code>replication_factor</code>: Optional. Replication factor to use. Defaults to 1 if the cluster has a single broker, otherwise 2.</td>
        </tr>
        <tr>
            <td>reset</td>
            <td>Removes all the Karafka topics and recreates them with the given (or default) replication factor. It does not preserve the previous factor. Use it to fix a wrong replication factor by passing the correct value.</td>
            <td><code>karafka-web reset [--replication-factor=<value>]</code></td>
            <td><code>replication_factor</code>: Optional. Replication factor to use. Defaults to 1 if the cluster has a single broker, otherwise 2.</td>
        </tr>
        <tr>
            <td>uninstall</td>
            <td>Removes all the Karafka Web topics and cleans up all related configurations and setups.</td>
            <td><code>karafka-web uninstall</code></td>
            <td>N/A</td>
        </tr>
    </tbody>
</table>

## Manual Web UI Topics Management

By default, Karafka uses five topics with the following names:

- `karafka_consumers_states`
- `karafka_consumers_reports`
- `karafka_consumers_metrics`
- `karafka_consumers_commands`
- `karafka_errors`

If you have the `auto.create.topics.enable` set to `false` or problems running the install command, create them manually. The recommended settings are as followed:

<table>
<thead>
  <tr>
    <th>Topic name</th>
    <th>Settings</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>karafka_consumers_states</td>
    <td>
      <ul>
        <li>
          partitions: <code>1</code>
        </li>
        <li>
          replication factor: aligned with your company policy
        </li>
        <li>
          <code>'cleanup.policy': 'compact'</code>
        </li>
        <li>
          <code>'retention.ms': 60 * 60 * 1_000 # 1h</code>
        </li>
        <li>
          <code>'segment.ms': 24 * 60 * 60 * 1_000 # 1 day</code>
        </li>
        <li>
          <code>'segment.bytes': 104_857_600 # 100MB</code>
        </li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>karafka_consumers_reports</td>
    <td>
      <ul>
        <li>
          partitions: <code>1</code>
        </li>
        <li>
          replication factor: aligned with your company policy
        </li>
        <li>
          <code>'cleanup.policy': 'delete'</code>
        </li>
        <li>
          <code>'retention.ms': 24 * 60 * 60 * 1_000 # 1 day</code>
        </li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>karafka_consumers_metrics</td>
    <td>
      <ul>
        <li>
          partitions: <code>1</code>
        </li>
        <li>
          replication factor: aligned with your company policy
        </li>
        <li>
          <code>'cleanup.policy': 'compact'</code>
        </li>
        <li>
          <code>'retention.ms': 24 * 60 * 60 * 1_000 # 1 day</code>
        </li>
        <li>
          <code>'segment.ms': 24 * 60 * 60 * 1_000 # 1 day</code>
        </li>
        <li>
          <code>'segment.bytes': 104_857_600 # 100MB</code>
        </li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>karafka_consumers_commands</td>
    <td>
      <ul>
        <li>
          partitions: <code>1</code>
        </li>
        <li>
          replication factor: aligned with your company policy
        </li>
        <li>
          <code>'cleanup.policy': 'delete'</code>
        </li>
        <li>
          <code>'retention.ms': 7 * 24 * 60 * 60 * 1_000 # 7 days</code>
        </li>
        <li>
          <code>'segment.ms': 24 * 60 * 60 * 1_000 # 1 day</code>
        </li>
        <li>
          <code>'segment.bytes': 104_857_600 # 100MB</code>
        </li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>karafka_errors</td>
    <td>
      <ul>
        <li>
          partitions:
          <ul>
            <li>OSS: <code>1</code></li>
            <li>Pro: As many as needed</li>
          </ul>
        </li>
        <li>
          replication factor: aligned with your company policy
        </li>
        <li>
          <code>'cleanup.policy': 'delete'</code>
        </li>
        <li>
          <code>'retention.ms': 3 * 31 * 24 * 60 * 60 * 1_000 # 3 months</code>
        </li>
      </ul>
    </td>
  </tr>
</tbody>
</table>

!!! note "Web UI Topics Are Not Declaratively Managed by Default"

    Karafka Web UI topics are **not** managed via the [Declarative topics API](Infrastructure-Declarative-Topics). It is done that way, so your destructive infrastructure changes do not break the Web UI. If you want to include their management in your declarative topic's code, you can do so by defining their configuration manually in your routing setup. Injected routing can be found [here](https://github.com/karafka/karafka-web/blob/df679e742aa2988577b084abc3e3a83dd8cff055/lib/karafka/web/installer.rb#L42).

## External Shell/OS Required Commands

Karafka Web UI has reduced dependencies on external operating system commands. Only macOS (Darwin) environments require specific shell commands, while Linux systems no longer have these dependencies.

### macOS-Only Required Commands

- `ps` - For process statistics collection
- `sysctl` - For system statistics and CPU information
- `w` - For load average statistics
- `head` - For file content reading

### Linux Systems

On Linux systems (Debian, Alpine, Wolfi), external shell commands are not required, as the code now uses native Ruby methods or alternative approaches to gathering the same information.

This makes deployments on Linux systems (especially in containers) simpler and more reliable by eliminating dependencies on external tools.

## Zero-Downtime Deployment

For those who consider `karafka server` indispensable to their production infrastructure, there is a way to integrate the Karafka Web UI without inducing downtime. Follow the steps to introduce it:

1. **Integration**: Begin by installing the Karafka Web UI. Ensure it is appropriately configured in your `karafka.rb` and works for you locally.

1. **Topic Creation**: Manually set up all the topics listed above using the specific configuration mentioned in the table provided above.

1. **Deployment**: Update and launch your `karafka server` versions incorporating the Web UI. When Karafka identifies the missing initial states, it will yield errors and execute a backoff - this behavior is expected. Meanwhile, the Karafka Web UI will be on standby, awaiting the availability of the initial states and data.

1. **Migration**: Use the `bundle exec karafka-web migrate` command. It will bootstrap the missing initial states.

1. **Activation**: About five minutes after the previous action, Karafka will adjust to operate, and catch up on the reporting.

The procedure ensures the uninterrupted operation of your Karafka servers while integrating the enhanced capabilities of the Web UI. The intermediate errors from the Karafka Web UI consumer **are** expected.

## Multi-App / Multi-Tenant configuration

Karafka Web UI can be configured to monitor and report data about many applications to a single dashboard.

Visit the [Web UI Multi-App](Web-UI-Multi-App) documentation page to learn more about it.

## Authentication

Karafka Web UI is "just" a Rack application, and it can be protected the same way as any other. For Ruby on Rails, in case you use Devise, you can just:

```ruby
authenticate :user, lambda { |user| user.admin? } do
  mount Karafka::Web::App, at: '/karafka'
end
```

or in case you want the HTTP Basic Auth, you can wrap the Web UI with the Basic Auth callable:

```ruby
Rails.application.routes.draw do
  with_dev_auth = lambda do |app|
      Rack::Builder.new do
        use Rack::Auth::Basic do |username, password|
          username == 'username' && password == 'password'
        end

        run app
      end
    end

  mount with_dev_auth.call(Karafka::Web::App), at: 'karafka'
end
```

You can find an explanation of how that works [here](https://blog.arkency.com/common-authentication-for-mounted-rack-apps-in-rails/).

### Preventing Timing Attacks

When setting up authentication for the Karafka Web UI, if you plan to use Basic Auth that is exposed to the world, it is crucial to implement secure authentication that is resilient to timing attacks. Timing attacks are a type of side-channel attack where an attacker can infer information based on the time it takes to perform certain operations, such as password verification.

Below is an enhanced version of the authentication setup that uses `ActiveSupport::SecurityUtils.secure_compare` to mitigate the risk of timing attacks:

```ruby
Rails.application.routes.draw do
  with_dev_auth = lambda do |app|
    Rack::Builder.new do
      use Rack::Auth::Basic do |username, password|
        # Secure comparison to prevent timing attacks
        username_secure = ActiveSupport::SecurityUtils.secure_compare(
          ::Digest::SHA256.hexdigest(username),
          ::Digest::SHA256.hexdigest('expected_username')
        )

        password_secure = ActiveSupport::SecurityUtils.secure_compare(
          ::Digest::SHA256.hexdigest(password),
          ::Digest::SHA256.hexdigest('expected_password')
        )

        username_secure && password_secure
      end

      run app
    end
  end

  mount with_dev_auth.call(Karafka::Web::App), at: 'karafka'
end
```

By implementing these practices, you ensure that the authentication process for the Karafka Web UI does not expose any sensitive information through timing analysis, thereby maintaining security standards.

## Kafka ACL Requirements

When deploying Karafka Web UI in a Kafka cluster with explicit ACLs (Access Control Lists), you need to grant permissions for both the required **topics** and **consumer groups**.

The ACLs tab in the Cluster view (Pro) lists ACL rules only when the Web UI user has permission to describe ACLs. In Kafka, this permission is the `Describe` operation on the `Cluster` resource. Without it, the tab shows an empty list, not an error.

### Required Topics

The following topics need appropriate ACL permissions (typically `Allow: ALL` or at minimum `Read`, `Write`, and `Describe`):

| Topic Name                   | Required For                                      |
| ---------------------------- | ------------------------------------------------- |
| `karafka_consumers_reports`  | Core Web UI functionality                         |
| `karafka_consumers_states`   | Core Web UI functionality                         |
| `karafka_consumers_metrics`  | Core Web UI functionality                         |
| `karafka_consumers_commands` | [Commanding](Pro-Web-UI-Commanding) feature (Pro) |
| `karafka_errors`             | Error tracking                                    |

### Required Consumer Groups

The Web UI uses two consumer groups that need ACL permissions:

| Consumer Group   | Purpose                                                                                                                 |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `karafka_admin`  | Used by the [Admin API](Infrastructure-Admin-API) for administrative operations. The Web UI uses this internally.       |
| `karafka_web`    | The dedicated consumer group for the Web UI consumer that materializes and processes reporting data.                    |

!!! tip "Prefixed ACLs"

    If your Kafka ACLs use prefixed wildcard permissions (e.g., `karafka_*`), both the topics and consumer groups will be covered by a single prefix rule, simplifying ACL management.

## Troubleshooting

As mentioned above, the initial setup **requires** you to run `bundle exec karafka-web install` once so Karafka can build the initial data structures needed. Until this happens, upon accessing the Web UI, you may see a 404 error.

Before reporting an issue, make sure that:

- You have visited the Karafka Web [status](Web-UI-Features#status) page
- All the topics required by Karafka Web exist
- Use `bundle exec karafka-web migrate` to create missing topics
- You have a working connection with your Kafka cluster
- The resource you requested exists
- You have granted correct ACL permissions for all required topics and consumer groups. See [Kafka ACL Requirements](#kafka-acl-requirements) for details. A `Rdkafka::RdkafkaError: Broker: Group authorization failed (group_authorization_failed)` error typically indicates missing consumer group ACLs.

If you were looking for a given process or other real-time information, the state might have changed, and the information you were looking for may no longer exist.

### Web UI Topics Not Receiving Data Despite Processes Running

Suppose your Web UI topics are not displaying data despite active Karafka processes, and you encounter errors like `Rdkafka::AbstractHandle::WaitTimeoutError`. In that case, the topics might have been inadvertently auto-created while a Karafka process was running rather than being correctly initialized using the CLI commands.

To address this:

1. **Stop All Karafka Processes**: First, halt **all** running instances of `karafka server`. This step ensures no interference or further accidental topic creation during your troubleshooting.

1. **Re-create Web UI Topics**: With all Karafka processes stopped, use the appropriate CLI commands to recreate the Web UI topics. This action guarantees that the topics are configured properly to receive and present data in the Web UI.

1. **Start Karafka Processes**: After the topics have been recreated, restart the `karafka server` processes. Keep an eye on the Web UI to ensure that the topics are now displaying data.

You should carefully follow these steps to resolve the data display issue in the Web UI topics. Always use the prescribed methods for creating topics to sidestep such issues in the future.

### Web UI status page

The Karafka Web UI status page allows you to check and troubleshoot the state of your Karafka Web UI integration with your application.

It can help you identify and mitigate problems that would cause the Web UI to malfunction or misbehave. If you see the `404` page or have issues with Karafka Web UI, this page is worth visiting.

You can read more about it [here](Web-UI-Features#status).

### Resetting the Web UI state

If you want to reset the overall counters without removing the errors collection, you can run the `bundle exec karafka-web reset` again.

If you want to fully reset the Web UI state, you can run the `bundle exec karafka-web reset` command. This command **will** remove all the Web UI topics and re-create them with an empty state.

### Uninstalling the Web UI

If you want to remove Karafka Web UI, you need to:

1. Remove all the Web app routes from your routing.
2. Run `bundle exec karafka-web uninstall`.
3. Remove `karafka-web` from your `Gemfile`.

And that is all.

### `statistics.interval.ms` alignment

Karafka uses its internal state knowledge and `librdkafka` metrics to report the states. This means that the `statistics.interval.ms` needs to be enabled and should match the reporting interval.

!!! note "Both Enabled by Default, Reporting Every 5 Seconds"

    Both are enabled by default, and both report every 5 seconds, so unless you altered the defaults, you should be good.

### Message-producing permissions for consumers

Karafka Web UI uses `Karafka.producer` to produce state reports out of processes. This means that you need to make sure that the default `Karafka.producer` can deliver messages to the following topics:

- `karafka_consumers_states`
- `karafka_consumers_reports`
- `karafka_consumers_metrics`
- `karafka_consumers_commands`
- `karafka_errors`

Without that, Karafka will **not** be able to report anything.

### `Broker: Not enough in-sync replicas` error occurrences

If you encounter the `Broker: Not enough in-sync replicas` error, it typically means there are insufficient in-sync replicas to handle message persistence. Here are the steps to resolve this issue:

- Ensure that the `min.insync.replicas` setting in your Kafka cluster is not higher than the replication factor of your topics. If `min.insync.replicas` is set to a value higher than the replication factor of a topic, this error will persist.

  In such cases, manually adjust the affected topics' replication factor to match the required `min.insync.replicas` or recreate the topics with the correct replication factor.

- If you previously executed `bundle exec karafka-web migrate` without specifying the `--replication-factor` value, Karafka may have picked an incorrect default replication factor. This can cause issues if the replication factor does not match the `min.insync.replicas` setting.

  To fix this, it is recommended to run:

```shell
bundle exec karafka-web reset --replication-factor=CORRECT_FACTOR
```

This command will recreate the topics with the correct configuration.

- Alternatively, you can manually create the topics using Kafka's topic management tools with the proper replication factor.
- Delete the `karafka_*` topics from your cluster. This can be done manually, through the Karafka Web UI, or using the Admin API.
- Migrate Karafka Web UI with the correct replication factor using the following command after Karafka Web UI topics were removed:

```shell
bundle exec karafka-web migrate --replication-factor=CORRECT_FACTOR
```

## Limitations

Karafka Web UI materializes the aggregated state into Kafka. Aggregated metrics and statistics use 32 kilobytes of data. Additionally, each process monitored by Karafka adds around 120 bytes of data to this. This means that the overall amount of space needed is proportional to the number of processes it is monitoring.

By default, Kafka has a payload limit of 1 megabyte. Considering the size of a fully bootstrapped Karafka state and the additional bytes for each monitored process, you should be able to handle up to around 1000 Karafka instances within the default Kafka payload limit.

However, it is important to note that as the number of instances increases, the space demand likewise increases. Therefore, if the number of Karafka instances exceeds 1000, it is recommended to increase the `karafka_consumers_states` topic max message size to 10MB. This accommodates the additional memory requirement, ensuring that Karafka Web UI continues to function optimally and efficiently.

## Web UI Schema Compatibility Notice

When upgrading Karafka Web UI, particularly to versions with breaking changes, as noted in the changelogs, it is crucial to understand the implications for the rolling upgrades. Specifically, performing rolling upgrades under such circumstances can lead to schematic mismatches, which might introduce unintended behaviors.

Starting from version `0.7.0`, the Karafka Web UI introduces enhanced schema detection capabilities. If an older consumer responsible for materializing the Web UI results encounters an unsupported newer schema, it will detect this incompatibility. Upon detection, the consumer will emit an error and start a backoff procedure, ensuring the system's stability and predictability.

Furthermore, if Karafka Web UI detects older schema reports during its operation, it will migrate them in-place to the current schema and keep their state tracked, so the status page can still show basic upgrade reporting details. However, this behavior is exclusive to short-lived per-process reports and only occurs in the context of upgrades introducing breaking changes to the schema. Importantly, error reports will **always** be processed and are **never** skipped, regardless of their schema version.

Skipping detailed statistics aggregation for these older schema reports might introduce slight discrepancies in the metrics, since their old structure cannot be reasoned about reliably. However, this approach is deliberate and is designed to safeguard the system. By not aggregating detailed statistics from such reports, we ensure that any potential incompatibilities in the reporting do not adversely affect the system's functionality. This serves as a safety mechanism, especially when it was impossible or overlooked to shut down all consumers during an upgrade.

It is therefore highly recommended to refrain from rolling upgrades when updating versions with breaking changes. If such upgrades are inevitable, users can rely on the Karafka Web UI's built-in mechanisms to mitigate risks associated with schema incompatibilities.

## See Also

- [Getting Started](Basics-Getting-Started) - Quick start guide for Karafka framework
- [Web UI About](Web-UI-About) - Introduction and overview of Karafka Web UI
- [Web UI Features](Web-UI-Features) - Comprehensive list of Web UI features and capabilities
- [Web UI Configuration](Web-UI-Configuration) - Detailed configuration options for Web UI
