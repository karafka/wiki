# Web UI Row States

Tables in the Karafka Web UI mark rows that need attention with a colored line at their left edge. This page defines when a row gets the line, so that all views use the colors in the same way.

## Severities

<table>
  <thead>
    <tr>
      <th>Severity</th>
      <th>Line</th>
      <th>Meaning</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>:error</code></td>
      <td>Red</td>
      <td>Something is broken, or the work is not getting done.</td>
    </tr>
    <tr>
      <td><code>:warning</code></td>
      <td>Amber</td>
      <td>Something is degraded, or it is not in its normal running state.</td>
    </tr>
    <tr>
      <td><code>nil</code></td>
      <td>None</td>
      <td>All is good, or there is nothing to act on.</td>
    </tr>
  </tbody>
</table>

## Rules

- Mark only rows that a user may need to act on. Do **not** use the line for information, success, or categories.
- Use the worst severity when more than one thing is wrong with a row.
- Show the reason in the same row, as a badge or a number. The color is never the only hint.
- Take the severity from the badge when the state has one. The line and the badge then always agree.
- Do **not** mark a state that a user chose on purpose and that needs no follow-up, such as a disabled recurring task. Mute the text instead.
- Do **not** mark rows in a table where every row is a problem, such as the list of errors.
- Do **not** use a row background to show a state.

A paused partition is an exception worth a warning. A user may pause it on purpose, but its lag grows until someone resumes it.

## Where Rows Are Marked

<table>
  <thead>
    <tr>
      <th>Table</th>
      <th>Error</th>
      <th>Warning</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Consumer processes</td>
      <td>Stopped</td>
      <td>Quieting, quiet, or stopping</td>
    </tr>
    <tr>
      <td>Partitions reported by consumers</td>
      <td>High lag, a stopped process, or a stopped LSO</td>
      <td>Raised lag, a paused partition, a process that shuts down, or an LSO at risk</td>
    </tr>
    <tr>
      <td>Partitions without data</td>
      <td>-</td>
      <td>Always, because no process may be consuming them</td>
    </tr>
    <tr>
      <td>Topics reported by consumers</td>
      <td>High average lag, or a stopped LSO</td>
      <td>Raised average lag, uneven lag, paused partitions, partitions without data, or an LSO at risk</td>
    </tr>
    <tr>
      <td>Topics and partitions with lags from Kafka</td>
      <td>High lag</td>
      <td>Raised lag, or uneven lag of a topic</td>
    </tr>
    <tr>
      <td>Consumer memberships</td>
      <td>-</td>
      <td>A state other than <code>up</code>, or a join state other than <code>steady</code></td>
    </tr>
    <tr>
      <td>Consumer groups</td>
      <td>Dead</td>
      <td>Any state other than stable, empty, or dead, such as a rebalance</td>
    </tr>
    <tr>
      <td>Replication</td>
      <td>No leader</td>
      <td>Replicas that are not in sync</td>
    </tr>
    <tr>
      <td>Partitions of a broker</td>
      <td>-</td>
      <td>Not in sync</td>
    </tr>
    <tr>
      <td>Distribution of partitions between brokers</td>
      <td>-</td>
      <td>An overloaded or underloaded broker</td>
    </tr>
    <tr>
      <td>Recurring tasks log</td>
      <td>A failed execution</td>
      <td>-</td>
    </tr>
  </tbody>
</table>

The `ui.health.lags` settings define the lag thresholds. By default, a lag of 10 000 messages or more is high, and a lag of 5 000 messages or more is raised. For a topic, the average lag of its partitions counts.

## Marking Rows in a View

The rules live in `Karafka::Web::Ui::Helpers::RowStatesHelper`. Use `#row_state` for every row that can have a line. It accepts any number of severities and returns the class of the worst one:

```erb
<tr class="<%= row_state(lag_severity(partition[:lag])) %>">
```

Use `#badge_severity` to get the severity from a badge:

```erb
<tr class="<%= row_state(badge_severity(kafka_state_badge(membership.state))) %>">
```

When a row combines many signals, or more than one view needs the same rules, add a helper with a name that ends with `_row_state`. For example, `#partition_row_state` covers the lag, the LSO, the process, and the pause of a partition.

Do **not** write the `status-row-error` and `status-row-warning` classes in views.

## Adding a New Table

1. Decide which states of a row need an action from a user.
1. Give each of these states a severity from this page.
1. Show each state in the row as a badge or a number.
1. Pass the severities to `#row_state`.
1. Test a healthy row, a row with each problem, and a row with two problems.
1. Add the table to this page.
