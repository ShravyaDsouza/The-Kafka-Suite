# Advanced Distributed Systems Theory

Kafka is a distributed system designed to survive the "unreliable" nature of hardware, networks, and software.

## Metadata Management: From ZooKeeper to KRaft

For years, Kafka relied on Apache ZooKeeper to manage cluster metadata (broker lists, partition locations, leader elections). However, this created a "split-brain" risk and slowed down scaling.

- **ZooKeeper (Legacy)**: Acted as an external "source of truth." If ZK went down, the cluster froze.
- **KRaft (Modern)**: Uses the Raft Consensus Protocol internally. Metadata is now just another Kafka topic (`__cluster_metadata`), allowing the cluster to self-manage and scale to millions of partitions.

## Controllers and Quorum

In a KRaft-based cluster, a subset of brokers are designated as Controllers.

- **Active Controller**: One broker is elected to make all administrative decisions (e.g., "Broker 3 is now the leader for Partition A").
- **The Quorum**: Controllers use a voting system. A decision is only "committed" if a majority (Quorum) of controllers agree.

**Formula**: $Quorum = \left\lfloor \frac{N}{2} \right\rfloor + 1$

This is why you should always have an odd number of controllers (3, 5, or 7).

## Replication and Data Durability

Kafka ensures data isn't lost when a broker dies by replicating it.

- **Leader**: Handles all reads/writes.
- **Follower**: Pulls data from the leader to stay "In-Sync".
- **High Watermark (HW)**: The last offset that has been successfully replicated to all In-Sync Replicas (ISR). Consumers can only read up to the HW. This prevents a consumer from reading data that might disappear if the leader crashes before replication finishes.

### Unclean Leader Election

What happens if the Leader dies and no followers are in the ISR?

- **Option A (Availability)**: You allow an out-of-sync follower to become leader (`unclean.leader.election.enable=true`). Result: You stay online, but you lose data (the messages the follower missed).

- **Option B (Durability)**: You wait for the original leader to come back online. Result: No data is lost, but the partition is offline until the leader returns.

## Cluster Metadata Distribution

Every broker in the suite maintains a local, read-only copy of the cluster metadata. When a producer or consumer connects to any broker (Bootstrap Broker), the broker sends back this metadata "map" so the client knows exactly which broker holds the leader for every partition.