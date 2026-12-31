Karafka Data Explorer lets you view the data produced to Kafka. The Explorer understands the routing table and can deserialize data before display.

!!! warning "Large Payloads and Performance Considerations"

    Explorer is **not** suited for viewing and managing messages with large payloads (e.g., tens of MB in size). This is because it downloads all payloads for each page load, leading to significant network and memory usage. While it does not deserialize the data, the sheer volume of data transferred can cause performance bottlenecks.

### Topics List View

This view lists the available topics. You select one to explore.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-explorer1.png" alt="Karafka Web UI topics list view"/>
</p>

### Per Topic View

This feature provides an overview of the most recent data across all partitions for a specific topic.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-explorer-topic.png" alt="Karafka Web UI per topic view"/>
</p>

#### Limitations

1. **Data Merging from Multiple Partitions**: When using the Per Topic View, the system merges data from several partitions. However, there is a limitation. If the number of partitions exceeds the number of elements displayed on one page, not all data is visible immediately. The Web UI then splits the partitions into groups and shows one group per page. Later pages repeat those groups with older data.

1. **Displaying Sparse Data from Many Partitions**: Another limitation may arise when a topic has a small number of messages. A topic can have more partitions than one page covers (25 by default) but only a few messages. In that case, the Per Topic View may not show every message. This is due to the merging process, where data from many partitions might overshadow those few messages.

1. **Low Watermark Offset Viewing**: These limitations mainly apply when observing data close to the low watermark offset. This typically happens when there is not much data present (less than 100 messages). In such cases, the view might provide a partial picture due to these constraints.

However, in most other scenarios, there is a substantial amount of data. The Per Topic View should then provide a holistic and accurate representation of the most recent data across all partitions.

### Per Partition View with Offset-Based Pagination

Dive deeper into each partition and scroll through the data using offset-based pagination. This offers a granular view of data within partitions.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-explorer-partition.png" alt="Karafka Web UI per partition view"/>
</p>

### Time-Based Offset Lookups

In the Per Partition View, pick a date and time or enter a Unix timestamp in milliseconds. The Explorer reads a picked date and time in the time zone of the Web UI server process. It navigates to the first message produced at or after that time. If that time is after the last message, it shows the latest page.

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/explorer_timestamp_input.png" alt="Karafka Web UI timestamp-based offset lookup"/>
</p>

### Real-Time Display of the Recent Message

The Explorer can display the most recent message from a given topic partition in real time. It also supports auto-refresh.

### Detailed Message View

Every message is more than just its content. With the Karafka Data Explorer, you can access the complete details of any message. This includes its payload, headers, and associated metadata.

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

You can republish a message to a topic and partition you select. The target can be a topic or partition different from the source. A custom [messages policy](Pro-Web-UI-Policies#messages-policies) can deny this with `#republish?`. The copy carries the raw payload, key, and headers of the source message: the original bytes, not values decoded by a custom deserializer. The republish form has an "Add source tracking headers" checkbox, selected by default, that also adds the `source_topic`, `source_partition`, and `source_offset` headers to the copy.

The form also has a "Skip payload validation" checkbox, not selected by default. When the target topic is in the routing, the Web UI first runs the payload through the payload [deserializer](Consumer-Groups-Deserialization) of that topic. A topic that sets none uses the default JSON one. If the deserializer raises an error, the form shows a payload error and the Web UI does not produce the copy. Select the checkbox to republish the payload without this check. The Web UI does not run this check for a target topic outside the routing or for a tombstone (`nil` payload).

<p align="center">
  <img src="https://karafka.io/assets/misc/printscreens/web-ui/pro-explorer-republish.png" alt="Karafka Web UI message republishing form"/>
</p>

### Message Publishing

The Explorer can produce a new message to any topic. This is useful for testing consumers, replaying a hand-crafted edge case, or deleting a key from a compacted topic. Open a topic in the Explorer and use the Publish message action.

The publish form lets you set:

- the target partition, or leave it empty to let the partitioner decide
- an optional message key
- headers, one `key: value` pair per line
- the payload, typed into the form or uploaded as a file (an uploaded file takes precedence over the typed payload)
- a tombstone instead of a payload, producing a message with a `nil` payload

When the topic is in your routing, the Web UI checks the payload against the topic's deserializer before it produces the message. A message your consumers cannot read is then rejected with a form error instead of landing in Kafka. You can skip this check for a single message. Topics outside the routing and tombstones are not checked.

After a successful publish, the Web UI returns to the topic view and shows the partition and offset assigned to the new message.

Publishing is controlled by the `#publish?` method of the messages policy and is enabled by default. See [Policies](Pro-Web-UI-Policies) to restrict or disable it.

### Message Deletion

The message view has a "Delete messages up to this offset" action. It deletes all messages of that partition below the offset of the open message. The message at that offset and all newer ones stay. The deletion cannot be undone. Consumers that did not process the deleted messages yet never receive them. A confirmation page first shows the offset range and the number of messages as "up to N".

The action works on topics whose `cleanup.policy` includes `delete`. On a topic whose `cleanup.policy` is only `compact`, Kafka rejects the request and nothing is deleted.

Deletion is denied by default. The action shows as disabled until a [messages policy](Pro-Web-UI-Policies#messages-policies) allows it with `#delete_records?`.

### Surroundings Lookup

From a specific message, you can navigate directly to its position in the partition and see the messages before and after it. This is useful during batch processing.

## See Also

- [Search](Pro-Web-UI-Search) - For advanced search capabilities within topics
- [Pro Iterator API](Pro-Iterator-API) - For programmatic topic data exploration
- [Features](Web-UI-Features) - For an overview of Web UI capabilities
