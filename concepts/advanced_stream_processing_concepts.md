# Advanced Stream Processing Concepts

Stream processing is the ability to act on data at the moment it arrives, rather than waiting for a batch job to run at midnight. In the Kafka ecosystem, this is handled by the Kafka Streams API and ksqlDB.

## Stateless vs Stateful Processing

Understanding the "memory" of your application is crucial for scaling.

- **Stateless Processing**: Each message is handled in isolation. Examples include filtering (dropping sensor readings > 100°C) or mapping (converting a JSON string to upper case). If the app crashes, it just restarts and continues.
- **Stateful Processing**: The output depends on previous messages. Examples include counting logins per user or joining a clickstream topic with a user-profile topic. This requires a State Store (RocksDB) to remember information across events.

## The KStream-KTable Duality

This is the "Unified Field Theory" of Kafka. Every stream can be viewed as a table, and every table can be viewed as a stream.

- **KStream (The Log)**: Represents a stream of facts. It is an insert-only log of every event (e.g., "User A bought bread", then "User A bought milk").
- **KTable (The Snapshot)**: Represents the current state of the world. It is a collection of the latest values for each key (e.g., "User A's total spent: $15").

**The Relationship**: A KTable is a "reduced" KStream, and a KStream is the "changelog" of a KTable.

## Windowing

In a stream that never ends, you can't calculate a "total average." You must define a time window.

- **Tumbling Windows**: Fixed-size, non-overlapping intervals (e.g., "Total sales every 5 minutes").
- **Hopping Windows**: Fixed-size but overlapping (e.g., "Total sales in the last 5 minutes, updated every 1 minute").
- **Sliding Windows**: Triggered by events (e.g., "Join these two events if they occur within 30 seconds of each other").
- **Session Windows**: Defined by periods of activity followed by a "gap" of inactivity (e.g., a user's browsing session).

This is where 99% of streaming bugs happen.

## Time Semantics and Late Data

- **Event Time**: When the event actually happened in the real world (embedded in the message record).
- **Processing Time**: When the Kafka broker or your application actually sees the message.

**The Challenge**: Network delays can cause messages to arrive out of order. Use grace periods and watermarks to handle late-arriving data.

## GlobalKTables & Co-Partitioning

When joining two streams (e.g., Orders joined with Products), Kafka usually requires co-partitioning: both topics must have the same number of partitions and use the same partitioning strategy so that "Order 1" and "Product 1" end up on the same worker node.

- **GlobalKTable**: A special table that is fully replicated on every single worker node. This allows you to join a stream (Orders) against a reference table (Products) even if they aren't co-partitioned.