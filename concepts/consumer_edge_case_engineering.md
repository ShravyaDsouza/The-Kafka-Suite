# Consumer Edge Case Engineering

A Kafka engineer knows that a consumer is a fragile guest in the cluster. It must constantly prove it is "alive" and "working." If it fails to do either, the cluster will trigger a rebalance, which is the most common cause of latency spikes.

## Heartbeat Mechanisms

There are two separate mechanisms to check if a consumer is healthy. Understanding the difference is critical.

- **`session.timeout.ms` (The "Are you alive?" check)**: The consumer sends a background "heartbeat" to the broker. If the broker doesn't hear a heartbeat for this long (default 45s), it assumes the consumer's process has crashed or the network is down.
- **`max.poll.interval.ms` (The "Are you working?" check)**: This is the maximum time allowed between calls to `.poll()`. If your code takes too long to process a batch of records (e.g., a slow database write), the consumer stops polling. The broker then assumes the consumer is "stuck" and kicks it out of the group.

## Lag and Scaling

Lag is the gap between the Last Produced Offset and the Last Committed Offset.

- You don't just increase the number of consumers. You first check if the bottleneck is CPU (parsing data), Network (fetching data), or I/O (writing to a database).
- If you have 10 partitions and 10 consumers, adding an 11th consumer does nothing. You must increase partitions first.

## Poison Pill Messages

A "Poison Pill" is a record that causes the consumer code to throw an exception every time it tries to process it (e.g., a malformed JSON string).

- The consumer reads the message → Crashes → Restarts → Reads the same message → Crashes again.

**Solution**: Implement a Dead Letter Queue (DLQ). Catch the exception, send the "bad" message to a separate `topic_failed_records`, and commit the offset so the consumer can move to the next valid message.

## Rebalance Strategies

- **Eager Rebalance**: The "Stop the World" approach. All consumers in the group stop working until the new assignment is finished.
- **Cooperative Sticky (Incremental)**: Only the specific partitions being moved are paused. The rest of the consumers keep working.

**Why it matters**: In a suite with 100+ consumers, an Eager rebalance can cause a 30-second total outage. Cooperative reduces this to milliseconds.

## Offset Management

Normally, Kafka stores offsets in the `__consumer_offsets` topic. However, "Pro" systems sometimes require Atomic State.

- **Scenario**: You write data to a database and then commit the offset to Kafka. If the crash happens between those two steps, you get duplicate data.
- **Solution**: Store the Kafka Offset inside the same transaction as your database write. This ensures the data and the "progress marker" are always perfectly in sync.

## Static Membership

In environments like Kubernetes, pods restart frequently.

- **The Problem**: Every restart triggers a rebalance.
- **The Fix**: Use `group.instance.id`. This tells the broker, "I am Consumer-A. If I disappear for 30 seconds and come back, give me my partitions back without moving anyone else's data."