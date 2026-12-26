This page lists the current maintenance status of the various Karafka versions.

## Versioning Strategy

Karafka and its components use a versioning strategy that does not strictly adhere to semantic versioning. Instead, it employs an approach to better accommodate the nature and needs of our software's development and maintenance. Here is how we structure our versioning:

- **Major Version Upgrades**: The first digit in our version number represents significant rewrites or major changes in the architecture of Karafka gems. For example, transitioning from `0.x` to `1.0` or from `1.x` to `2.0` signifies transformative changes that introduce new concepts or substantially modify the system's design.

- **Minor Version Updates**: The second digit signifies significant yet not always backward-incompatible changes. Upgrading from `2.3` to `2.4`, for instance, may include changes that demand attention, such as adjusting default settings, aligning configuration, or introducing new features that enhance functionality without breaking existing implementations. Such updates always have an extensive upgrade guide.

- **Patch Releases**: The third digit is reserved for patch releases, focusing on bug fixes and minor, risk-free enhancements. These updates are intended to improve the stability and performance of the software without impacting the existing user base's operations.

This versioning system is designed to provide clarity and predictability, ensuring developers can understand the impact of upgrading Karafka and its components. By informing you about the nature of each release, we aim to help you make informed decisions regarding when and how to update your versions.

## Karafka Components Support

Karafka and its components versions or release series are categorized below into the following phases:

- **Active**: Branch receives general bug fixes, security fixes, and improvements.
- **Maintenance**: Only security and critical bug fixes are backported to this branch.
- **EOL** (end-of-life): Branch is no longer supported and receives no fixes. No further patch release will be released.
- **Preview**: Only previews or release candidates have been released for this branch so far.

The same EOL policy applies to all Karafka ecosystem components. Components that are not listed individually below, such as `karafka-core`, `karafka-rdkafka` and `karafka-testing`, follow it as well.

### Karafka Framework

<table>
  <thead>
    <tr>
      <th>Version</th>
      <th>Status</th>
      <th>EOL date</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>2.6</td>
      <td>Active</td>
      <td>N/A</td>
    </tr>
    <tr>
      <td>2.5</td>
      <td>Maintenance</td>
      <td>2026-12-31</td>
    </tr>
    <tr>
      <td>2.4</td>
      <td>EOL</td>
      <td>2025-10-31</td>
    </tr>
    <tr>
      <td>2.3</td>
      <td>EOL</td>
      <td>2025-03-01</td>
    </tr>
    <tr>
      <td>2.2</td>
      <td>EOL</td>
      <td>2024-09-30</td>
    </tr>
    <tr>
      <td>2.1</td>
      <td>EOL</td>
      <td>2024-05-01</td>
    </tr>
    <tr>
      <td>2.0</td>
      <td>EOL</td>
      <td>2024-02-01</td>
    </tr>
    <tr>
      <td>1.x</td>
      <td>EOL</td>
      <td>2023-02-01</td>
    </tr>
  </tbody>
</table>

### Karafka Web UI

<table>
  <thead>
    <tr>
      <th>Version</th>
      <th>Status</th>
      <th>EOL date</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1.0</td>
      <td>Active</td>
      <td>N/A</td>
    </tr>
    <tr>
      <td>0.11</td>
      <td>Maintenance</td>
      <td>2026-12-31</td>
    </tr>
    <tr>
      <td>0.10</td>
      <td>EOL</td>
      <td>2025-10-31</td>
    </tr>
    <tr>
      <td>0.9</td>
      <td>EOL</td>
      <td>2025-09-20</td>
    </tr>
    <tr>
      <td>0.8</td>
      <td>EOL</td>
      <td>2024-08-31</td>
    </tr>
    <tr>
      <td>0.7</td>
      <td>EOL</td>
      <td>2024-05-01</td>
    </tr>
    <tr>
      <td>0.6</td>
      <td>EOL</td>
      <td>2023-12-01</td>
    </tr>
    <tr>
      <td>0.5</td>
      <td>EOL</td>
      <td>2023-10-01</td>
    </tr>
    <tr>
      <td>0.4</td>
      <td>EOL</td>
      <td>2023-08-01</td>
    </tr>
    <tr>
      <td>0.3</td>
      <td>EOL</td>
      <td>2023-07-01</td>
    </tr>
    <tr>
      <td>0.2</td>
      <td>EOL</td>
      <td>2023-05-01</td>
    </tr>
    <tr>
      <td>0.1</td>
      <td>EOL</td>
      <td>2023-04-01</td>
    </tr>
  </tbody>
</table>

### WaterDrop

<table>
  <thead>
    <tr>
      <th>Version</th>
      <th>Status</th>
      <th>EOL date</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>2.10</td>
      <td>Active</td>
      <td>N/A</td>
    </tr>
    <tr>
      <td>2.9</td>
      <td>EOL</td>
      <td>2026-10-01</td>
    </tr>
    <tr>
      <td>2.8</td>
      <td>EOL</td>
      <td>2026-04-01</td>
    </tr>
    <tr>
      <td>2.7</td>
      <td>EOL</td>
      <td>2025-02-01</td>
    </tr>
    <tr>
      <td>2.6</td>
      <td>EOL</td>
      <td>2024-09-30</td>
    </tr>
    <tr>
      <td>2.x</td>
      <td>EOL</td>
      <td>2024-05-01</td>
    </tr>
    <tr>
      <td>1.x</td>
      <td>EOL</td>
      <td>2023-02-01</td>
    </tr>
  </tbody>
</table>

## Ruby Versions Support

We officially provide support for all the versions of Ruby that are not EOL. Our EOL dates are set around six months after each version's official Ruby EOL date, so users have extra time to migrate at their own pace.

A Ruby version marked **Maintenance** keeps its support constraint: the minimum required Ruby version does not move while that version is listed. Around a month before its EOL date, the version is gradually rolled out of the CI matrices, so a Maintenance version can already be absent from CI before its EOL date arrives.

Dropping support for an EOL Ruby version does not require a major release. It may coincide with a major release (for example `2.x` to `3.0`) or a minor release with breaking changes (for example `2.5` to `2.6`), but it does not have to. Our EOL dates are already generous, and dropping an EOL Ruby is a normal part of the release lifecycle. The `2.x` gems and the Web UI drop it in a patch or minor release. `rdkafka-ruby` and `karafka-rdkafka`, still on `0.x`, drop it in a `0.x` minor release. Bundler does not resolve a release whose `required_ruby_version` excludes the running Ruby, so apps on a dropped Ruby stay on the previous release.

!!! note "Older Ruby May Work but Is Unsupported"

    If you are using an older Ruby version, Karafka may still work. The EOL table lists the versions Karafka officially supports. It is not a statement of which versions are in the CI matrices at any given moment.

<table>
  <thead>
    <tr>
      <th>Version</th>
      <th>Status</th>
      <th>EOL date</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>4.1</td>
      <td>Active</td>
      <td>2030-09-30</td>
    </tr>
    <tr>
      <td>4.0</td>
      <td>Active</td>
      <td>2029-09-30</td>
    </tr>
    <tr>
      <td>3.4</td>
      <td>Active</td>
      <td>2028-09-30</td>
    </tr>
    <tr>
      <td>3.3</td>
      <td>Active</td>
      <td>2027-09-30</td>
    </tr>
    <tr>
      <td>3.2</td>
      <td>EOL</td>
      <td>2026-09-30</td>
    </tr>
    <tr>
      <td>3.1</td>
      <td>EOL</td>
      <td>2025-09-30</td>
    </tr>
    <tr>
      <td>3.0</td>
      <td>EOL</td>
      <td>2024-09-30</td>
    </tr>
    <tr>
      <td>2.7</td>
      <td>EOL</td>
      <td>2024-05-30</td>
    </tr>
    <tr>
      <td>2.6</td>
      <td>EOL</td>
      <td>2022-04-12</td>
    </tr>
  </tbody>
</table>

## Ruby on Rails Versions Support

Karafka will support two major versions of Ruby on Rails. In a Rails application, Karafka requires Rails 7.2 or newer. Rails 7.0 and 7.1 no longer work.

Our EOL dates are set around six months after each version's official Rails EOL date, so users have extra time to migrate at their own pace.

The same applies to Rails: dropping support for a Rails version does not require a major release.

<table>
  <thead>
    <tr>
      <th>Version</th>
      <th>Status</th>
      <th>EOL date</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>8.1</td>
      <td>Active</td>
      <td>N/A</td>
    </tr>
    <tr>
      <td>8.0</td>
      <td>Maintenance</td>
      <td>2027-05-31</td>
    </tr>
    <tr>
      <td>7.2</td>
      <td>Maintenance</td>
      <td>2027-02-28</td>
    </tr>
    <tr>
      <td>7.1</td>
      <td>EOL</td>
      <td>2025-10-31</td>
    </tr>
    <tr>
      <td>7.0</td>
      <td>EOL</td>
      <td>2025-05-31</td>
    </tr>
    <tr>
      <td>6.1</td>
      <td>EOL</td>
      <td>2024-12-31</td>
    </tr>
    <tr>
      <td>5.2</td>
      <td>EOL</td>
      <td>2023-12-31</td>
    </tr>
    <tr>
      <td>4.2</td>
      <td>EOL</td>
      <td>2021-05-01</td>
    </tr>
  </tbody>
</table>

## glibc Versions Support

The precompiled `x86_64-linux-gnu` and `aarch64-linux-gnu` gems of `rdkafka` and `karafka-rdkafka` require glibc `2.34` or newer. This floor matches RHEL 9, and it stays in place until RHEL 9 reaches its EOL on 2032-05-31.

- **Planned raise**: The floor can move to glibc `2.39`, but not before 2032-05-31. Such a raise would come in a minor release with an **[EOL]** entry in the CHANGELOG.
- **Earlier raise**: The floor can move earlier only in one of these cases:
    - The built binary needs a newer glibc, and build settings cannot bring it back to `2.34`.
    - librdkafka raises its own glibc floor above `2.34`.
    - A bundled library needs a newer glibc API.

If your system has an older glibc, install the source platform of the gem. It compiles librdkafka during installation, so it needs build tools. See [Native Extensions](Development-Native-Extensions#fallback-to-source-compilation) for details.

```shell
gem install rdkafka --platform=ruby
gem install karafka-rdkafka --platform=ruby
```

```ruby
# Gemfile
gem 'rdkafka', force_ruby_platform: true
gem 'karafka-rdkafka', force_ruby_platform: true
```

## Kafka Versions Support

Karafka and its components are designed to maintain compatibility with all Kafka versions that meet the following conditions:

- **Kafka Versions**: Karafka supports all Kafka versions that have yet to reach their End of Life (EOL). This ensures that users can confidently use Karafka with Kafka versions that are actively maintained and receive necessary security and bug fixes.

- **librdkafka Compatibility**: The underlying broker support for Karafka is anchored by the librdkafka library. As of now, librdkafka supports Kafka brokers in versions `1.0` or higher.

- **Message Format**: Karafka mandates the use of Message Format v2 or later. This ensures efficient message handling and uses the capabilities introduced in this format.

By adhering to these compatibility conditions, Karafka ensures its users receive a stable, reliable, and up-to-date experience when integrating with Kafka ecosystems.

### Kafka Ecosystem Coverage

The following table outlines Kafka-compatible platforms that have been reported to work with Karafka:

<table>
  <thead>
    <tr>
      <th>Platform</th>
      <th>Compatibility</th>
      <th>Integration Tests</th>
      <th>Production Usage</th>
      <th>Verified</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Apache Kafka</td>
      <td>Complete</td>
      <td>Yes</td>
      <td>High</td>
      <td>Yes</td>
      <td>Primary development platform with comprehensive testing across all features including transactions.</td>
    </tr>
    <tr>
      <td>Redpanda</td>
      <td>High</td>
      <td>No</td>
      <td>Medium</td>
      <td>Yes</td>
      <td>Most features work as expected; verified through manual testing and users usage.</td>
    </tr>
    <tr>
      <td>WarpStream</td>
      <td>Basic</td>
      <td>No</td>
      <td>Low</td>
      <td>No</td>
      <td>Basic operations reported to work but not extensively tested</td>
    </tr>
  </tbody>
</table>

!!! info "Compatibility Status Explanation"
    This table reflects our current knowledge about compatibility with different Kafka-compatible platforms. "Verified" indicates whether the Karafka users have independently confirmed compatibility. "Production Usage" reflects reported usage by the community.

#### Compatibility Levels

- **Complete:** All features work as expected
- **High:** Most features work with minor limitations
- **Basic:** Core features work but advanced features may not be tested

#### Production Usage

- **High:** Widely reported usage in production environments
- **Medium:** Several known production deployments
- **Low:** Limited or no known production deployments

## See Also

- [Upgrading](Upgrades-Upgrading) - Upgrade strategies and best practices
- [Support](Basics-Support) - Get help with compatibility and version issues
