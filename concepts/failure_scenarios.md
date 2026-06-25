# Failure Scenarios

In a distributed system, failure is not an "if," it is a "when." Kafka is designed to be fault-tolerant, but specific failure modes require manual intervention or deep architectural understanding to resolve.

## Broker Failure

When a broker goes offline (due to hardware failure, OOM kill, or network loss):

- **Detection**: The Controller identifies the broker is no longer sending heartbeats or has lost its session.
- **Recovery**: For every partition where the failed broker was the Leader, the Controller elects a new leader from the In-Sync Replica (ISR) list.
- **Impact**: Producers and consumers experience a tiny "metadata refresh" pause (usually milliseconds) before redirecting their traffic to the new leader.

## Controller Failure

The Controller is the "brain" of the cluster. If the Controller broker dies:

- **Zookeeper Era**: A new Controller election is triggered in ZooKeeper. This can be slow if there were many partitions to re-scan.
- **KRaft Era**: The quorum of controllers elects a new leader using the Raft protocol. Because metadata is already replicated across all controllers, failover is nearly instantaneous.

## Network Partition (Split Brain)

This occurs when a broker is still running but cannot communicate with the rest of the cluster.

- **Zombie Leaders**: The isolated broker might still think it is the leader for its partitions.
- **Solution**: Kafka uses epochs. When the rest of the cluster elects a new leader, the leader epoch increments. When the isolated broker reconnects, it sees a higher epoch and reverts to a follower state.

## Disk Failure and Corruption

If a disk develops bad sectors or runs out of space:

- **Individual Disk Failure**: If a broker has multiple log directories (JBOD), only the partitions on the failed disk go offline.
- **Log Corruption**: Kafka performs a checksum on every message. If a segment file is corrupted, the broker may fail to start.
- **Recovery**: Delete corrupted index/segment files and allow Kafka to re-replicate data from the remaining ISRs.

## Application and Consumer “Failure” Patterns

Not all failures are hardware-related. Sometimes the failure is logic-based.

Example:
- A consumer takes too long to process a batch (`max.poll.interval.ms` exceeded).
- The broker kicks the consumer out, triggering a rebalance.
- Remaining consumers have more work, causing them to also time out.
- This creates a loop where no data is processed.

**Fix**: Increase `max.poll.interval.ms` or decrease the poll batch size so consumers can keep up with heartbeats.

## ISR Empty on Leader Failure

If the Leader dies and the ISR is empty (e.g., all followers are lagging):

- **Choice**: Stay offline (durability) or elect a non-sync follower (availability).
- **Warning**: Setting `unclean.leader.election.enable=true` may result in data loss, as the new leader may overwrite offsets it missed with new data.