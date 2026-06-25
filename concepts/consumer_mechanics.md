# Consumer Mechanics

In Kafka, consumers are responsible for the "Pull" model of data retrieval. Unlike traditional message queues, the Consumer is responsible for tracking its own state, allowing Kafka to scale to massive throughput.

## Consumer Groups

A Consumer Group is a collection of consumers that work together to ingest data from one or more topics.

- Each partition in a topic is assigned to exactly one consumer in a group.
- If you have more partitions than consumers, some consumers will handle multiple partitions.
- If you have more consumers than partitions, the extra consumers will remain idle.

### Rebalancing

A Rebalance occurs when the partition assignment changes (e.g., a consumer joins/leaves or partitions are added).

#### Eager Rebalance (Stop-the-World)

**How it works**: All consumers stop reading, give up their partition ownership, and wait for the Group Coordinator to reassign them.

**The Problem**: This causes a "gap" in data processing where no work is being done.

#### Cooperative Sticky Rebalance (Incremental)

**How it works**: Only the partitions that need to move from one consumer to another are affected.

**The Benefit**: Most consumers keep processing data during the rebalance, significantly reducing latency spikes.

**Tip**: In modern Kafka (2.4+), always aim for the `CooperativeStickyAssignor` to keep your "Suite" performing smoothly under load.

## Offset Management

Consumers track their progress by committing offsets to the internal `__consumer_offsets` topic.

### Delivery Semantics

- **At Most Once**: Offsets are committed before the message is processed. If the consumer crashes, that message is never processed again (Data Loss).

- **At Least Once**: Offsets are committed after the message is processed. If the consumer crashes, the message is re-read upon restart (Data Duplication).

- **Exactly Once (EOS)**: Requires the use of Kafka Transactions to ensure that the message processing and offset commit happen as a single atomic unit.

## Avoiding Rebalance Storms

To avoid rebalance storms, configure your consumers to be resilient to network blips and slow processing:

- **session.timeout.ms**: How long the broker waits for a heartbeat before declaring a consumer "dead".

- **max.poll.interval.ms**: The maximum time allowed between polls. If your code takes too long to process a batch, the consumer will leave the group.

- **Static Membership (group.instance.id)**: By assigning a unique ID to a consumer instance, it can restart and reclaim its partitions without triggering a full rebalance.

## Deserialization and Schema Management

Consumers must know the data format to transform bytes back into objects. If a producer sends data in a format the consumer doesn't expect (e.g., String instead of JSON), the consumer will throw an exception and stop.

**Solution**: Use Schema Registry to ensure producers and consumers stay in sync.