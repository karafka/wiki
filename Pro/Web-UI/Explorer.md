Karafka Data Explorer is an essential tool for users seeking to navigate and comprehend the data produced to Kafka. Offering an intuitive interface and a deep understanding of the routing table, the explorer ensures that users can access deserialized data effortlessly for viewing.

Below you can find the primary features of the Karafka Data Explorer.

!!! warning "Large Payloads and Performance Considerations"

    Explorer is **not** suited for viewing and managing messages with large payloads (e.g., tens of MB in size). This is because it downloads all payloads for each page load, leading to significant network and memory usage. While it does not deserialize the data, the sheer volume of data transferred can cause performance bottlenecks.

### Topics List View

Before diving deep into the data, having a bird's eye view of all available topics is essential. This feature offers a list of all the topics, allowing users to select and focus on specific ones. It serves as a starting point for data exploration, giving a clear overview of the topics landscape.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-explorer1.png" alt="Karafka Web UI topics list view"/>
</p>

### Per Topic View

This feature provides an overview of the most recent data across all partitions for a specific topic, ensuring you do not miss out on the latest insights.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-explorer-topic.png" alt="Karafka Web UI per topic view"/>
</p>

#### Limitations

1. **Data Merging from Multiple Partitions**: When using the Per Topic View, the system merges data from several partitions. However, there is a limitation. If the number of partitions exceeds the number of elements allowed to be displayed on a single page, not all data might be visible immediately. For example, if there are 30 partitions but the page only shows data from 25, you would only see the combined data from those 25 partitions on the first page. The remaining data from the other partitions would be visible on the subsequent pages (Page 2, Page 3, and so on).

1. **Displaying Sparse Data from Many Partitions**: Another limitation might arise in situations where topics have a small number of messages. If a topic has many partitions (say more than 25) but only a few messages, not all may be visible in the Per Topic View. This is due to the merging process, where data from many partitions might overshadow those few messages.

1. **Low Watermark Offset Viewing**: The limitations mentioned mainly apply when observing data close to the low watermark offset, typically when there is not much data present (less than 100 messages). In such cases, the view might provide a partial picture due to the abovementioned constraints.

However, in most other scenarios, where there is a substantial amount of data, the Per Topic View should function, providing a holistic and accurate representation of the most recent data across all partitions.

### Per Partition View with Offset-Based Pagination

Dive deeper into each partition and scroll through the data using offset-based pagination. This offers a granular view, ensuring detailed exploration of data within partitions.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-explorer-partition.png" alt="Karafka Web UI per partition view"/>
</p>

### Time-Based Offset Lookups

Ever wanted to see a message generated at a particular moment? This feature facilitates precisely that. You can navigate to messages produced at specific times by performing time-based offset lookups. This functionality is particularly advantageous for debugging, allowing for precise tracking and resolution.

### Timestamp-Based Offset Lookups

Need to investigate messages from a specific moment in time? Karafka Web UI provides Kafka messages timestamp-based offset lookups that enable you to jump directly to messages produced at exact Unix timestamps. This feature is invaluable for incident analysis, allowing you to correlate message production with system events or errors. Enter the timestamp, and the Explorer will navigate to the corresponding offset, making historical data exploration efficient and precise.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/explorer_timestamp_input.png" alt="Karafka Web UI timestamp-based offset lookup"/>
</p>

### Real-Time Display of the Recent Message

Stay updated with the latest information. The explorer can display the most recent message from a given topic partition in real time and even supports an auto-refresh feature, ensuring you always have the current data at your fingertips.

### Detailed Message View

Every message is more than just its content. With the Karafka Data Explorer, you can access the complete details of any message. This includes its payload, headers, and associated metadata, ensuring a comprehensive understanding of the data.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-explorer3.png" alt="Karafka Web UI detailed message view"/>
</p>

### Message Export

You can download the deserialized payload of a message as a JSON file with the "Export as JSON" action on the message view. A [messages policy](Pro-Web-UI-Policies#messages-policies) can deny this export with `#export?`. The default policy denies it when the message has the `encryption` header, because the Web UI hides encrypted payloads.

A custom deserializer can return values that JSON has no native form for. The export converts such values the same way with and without Rails:

- A `Time`, `DateTime`, or `ActiveSupport::TimeWithZone` value becomes an ISO 8601 string with milliseconds, for example `"1970-01-01T00:00:00.000Z"`.
- `NaN`, `Infinity`, and `-Infinity` become `null`.

A payload that cannot be converted to JSON gives a `404` page.

### Message Republishing

You can republish a message to a topic and partition you select, including a topic or partition different from the source, unless a custom [messages policy](Pro-Web-UI-Policies#messages-policies) denies it with `#republish?`. The copy carries the raw payload, key, and headers of the source message: the original bytes, not values decoded by a custom deserializer. The republish form has an "Add source tracking headers" checkbox, selected by default, that also adds the `source_topic`, `source_partition`, and `source_offset` headers to the copy.

The form also has a "Skip payload validation" checkbox, not selected by default. When the target topic is in the routing, the Web UI first runs the payload through the payload [deserializer](Consumer-Groups-Deserialization) of that topic, the default JSON one when the topic sets none. If the deserializer raises an error, the form shows a payload error and the Web UI does not produce the copy. Select the checkbox to republish the payload without this check. The Web UI does not run this check for a target topic outside the routing or for a tombstone (`nil` payload).

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-explorer-republish.png" alt="Karafka Web UI message republishing form"/>
</p>

### Message Publishing

The Explorer can produce a brand new message to any topic, which is useful for testing consumers, replaying a hand-crafted edge case, or deleting a key from a compacted topic. Open a topic in the Explorer and use the Publish message action.

The publish form lets you set:

- the target partition, or leave it empty to let the partitioner decide
- an optional message key
- headers, one `key: value` pair per line
- the payload, typed into the form or uploaded as a file (an uploaded file takes precedence over the typed payload)
- a tombstone instead of a payload, producing a message with a `nil` payload

When the topic is in your routing, the payload is checked against the topic's deserializer before it is produced, so a message your consumers cannot read is rejected with a form error instead of landing in Kafka. You can skip this check for a single message. Topics outside the routing and tombstones are not checked.

After a successful publish, the Web UI returns to the topic view and shows the partition and offset assigned to the new message.

Publishing is controlled by the `#publish?` method of the messages policy and is enabled by default. See [Policies](Pro-Web-UI-Policies) to restrict or disable it.

### Surroundings Lookup

"Surroundings Lookup" enhances Karafka Web UI's debugging capabilities by allowing users to navigate directly to a specific message and instantly view its preceding and subsequent messages. This is essential for understanding the context, especially during batch processing.

### Summary

The Karafka Data Explorer is your go-to solution for an in-depth exploration of data produced to Kafka. It is not just about viewing the data; it is about understanding it.

## See Also

- [Search](Pro-Web-UI-Search) - For advanced search capabilities within topics
- [Pro Iterator API](Pro-Iterator-API) - For programmatic topic data exploration
- [Features](Web-UI-Features) - For an overview of Web UI capabilities
