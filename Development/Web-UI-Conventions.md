# Web UI Conventions

This page describes the conventions of the Karafka Web UI. Follow them when you add or change a view, so that the same thing looks and works the same way everywhere.

The `/ux` page of the Web UI shows the shared elements, such as badges, buttons, tables, and tabs. Use them before you create new ones.

## Row States

Tables mark rows that need attention with a colored line at their left edge.

### Severities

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

### Marking Rules

- Mark only rows that a user may need to act on. Do **not** use the line for information, success, or categories.
- Use the worst severity when more than one thing is wrong with a row.
- Show the reason in the same row, as a badge or a number. The color is never the only hint.
- Take the severity from the badge when the state has one. The line and the badge then always agree.
- The lag trend badge is an exception. It shows the direction of the lag and not a problem: amber when the lag grows, green when it shrinks. It does not mark the row.
- Do **not** mark a state that a user chose on purpose and that needs no follow-up, such as a disabled recurring task. Mute the text instead.
- Do **not** mark rows in a table where every row is a problem, such as the list of errors.
- Do **not** use a row background to show a state.

A paused partition is an exception worth a warning. A user may pause it on purpose, but its lag grows until someone resumes it.

### Where Rows Are Marked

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

### Marking Rows in a View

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

### Adding a Table With Row States

1. Decide which states of a row need an action from a user.
1. Give each of these states a severity from this page.
1. Show each state in the row as a badge or a number.
1. Pass the severities to `#row_state`.
1. Test a healthy row, a row with each problem, and a row with two problems.
1. Add the table to the list above.

## Table Rows

- When a row leads to another page, add the details button to the **Options** column with `#details_button`.
- When the row has no page of its own, open the page that tells the most about it and name it in the `title`. For example, a job opens its process, and a partition opens in the Explorer.
- Use icons with a title for all buttons in the **Options** column. Do **not** use text there.
- Put the details button before the other buttons of the row, such as pausing or deleting.
- Do **not** rely on a link on a name or a number as the only way to open the page. Users do not expect that they can click it.
- Do **not** make whole rows clickable. Rows with many links or with actions cannot work this way, so the tables would not be consistent.
- Leave the **Options** column out when the rows lead nowhere and have no actions.

```erb
<td class="options">
  <%== details_button root_path('routing', topic.id) %>
</td>
```

## Search and Sorting

- Views that belong to the same group of tabs offer search and sorting in the same way.
- Render the search with `#filter_box` and the sortable headers with `#sort_link`. Search is a Pro feature.
- Keep the search box visible when nothing matches, and show the shared "no results" message.
- Leave both out for lists that are read page by page from a Kafka topic: errors, commands, messages in the Explorer, and scheduled messages. They would cover only the current page and not the whole list. The Explorer has a search of its own that reads the topic.

## Empty States

- Use `#empty_state` when there is nothing to show. Do **not** leave an empty table or a blank page.
- Say what is missing and, when a user can do something about it, how to fix it.

## Titles and Headings

- The page title names the thing on the page, not only its section. Use "Node 1 (host) partitions", not "Cluster".
- Tabs of one thing, such as a process or a consumer group, share its title. Tabs of a section have a title each, such as "Cluster Brokers" and "Cluster Replication".
- Title a list with the short name it has in the navigation or on its tab, in title case: "Consumer Groups", not "Consumer groups in the cluster".
- Title a page of one thing with its type and its name, such as "Topic orders Configuration".
- Start the title of a form with the action, like the button that opens it: "Delete Topic orders", not "Topic orders Removal Confirmation".
- Do **not** repeat the title in a heading. Use a heading only when a page has more than one section or group.
- Put controls that change what the page shows, such as the time range, and links to related pages next to the title with `content_for :title_actions`.
- Put buttons that do something, such as "Create Topic" or "Pause All", in a row above the table or the content, on the right.
- Put a button that deletes the thing on the page at the bottom, away from the other buttons.

## Charts

- Show no more than seven lines, because there are seven chart colors. With more, colors repeat and the legend does not fit.
- The dashboard without Pro is an exception. It shows all topics, because selecting the top ones is a Pro feature.
- When there is more data than lines, show what matters the most and say so below the chart. Link to the view with all the data.
- Do **not** let the selection change with each refresh. A line that stays on the chart keeps its color and its position in the legend.
- Prefer a few panels next to each other to one chart across the whole page. Put related charts behind tabs of one panel.
- Leave a gap where data is missing. Do **not** draw a value that was not reported.

## Numbers

- Separate the thousands of amounts, such as a lag, a number of messages, or memory, with a space: "213 731 273". Use `#number_with_delimiter`, `#lag_with_label`, or `#format_memory`.
- Show offsets and IDs without separators, so users can copy them.
- Show a value that is not known as "N/A" with the reason in its `title`, never as `-1` or an empty cell. Use `#lag_with_label` and `#offset_with_label`.

## Hints

- Use the `title` attribute for hints. Do **not** use styled tooltips, because tables cut off what sticks out of them.
- Give each icon button a `title` that names its action, and each disabled button a `title` with the reason.

## Colors and Themes

- Check each change in both the light and the dark theme.
- Check each visual change in Chrome, Firefox, and Safari. They draw borders and shadows differently, so a line can be visible in one and missing in another.
- Use the theme variables, such as `--color-warning` or `--chart-1`. Do **not** write color values in components.
- Do **not** use red or amber for decoration. They have one of the two meanings below.

Colors of row lines, state badges, and alerts tell how things are:

- **Green**: working as expected.
- **Amber**: degraded, or not in the normal running state.
- **Red**: broken, or the work is not getting done.

Colors of buttons and command badges tell what an action does:

- **Green**: starts or resumes work.
- **Amber**: pauses or limits work.
- **Red**: stops work, or deletes something.
- **Blue**: inspects or changes something without stopping work.

A command has the same color on its button and on its badge in the list of commands.

Columns with only true and false are an exception. Green means true and gray means false, so the value that differs is quick to find.

## Navigation

- Put each item in one of the groups: **Applications**, **Kafka**, or **Messages**. Render groups with `#nav_group`.
- Keep only **Dashboard**, **Status**, and **Support** outside the groups. They are about the whole system or the Web UI itself.
- Icons stay in the same place when the navigation collapses and expands.
