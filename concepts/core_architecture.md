# Kafka Core Architecture

## Kafka Topics

Kafka Topics are a particular stream of data within the Kafka cluster. They are identified by their name and are similar to tables in a database but with no constraints, no data verification, and no query capabilities. They support any kind of message formats.

Key characteristics of Kafka Topics:
- They are split into partitions; messages within the partition are ordered and get an incremental ID called offset.
- Once data is written to a partition, it cannot be changed.
- Data is kept for a limited amount of time (default: a week; configurable).
- Offsets only have meaning for a specific partition.

The sequence of messages in a topic is called a data stream, which is why Kafka is also called a data streaming platform.

## Producers

Producers write data to topics. They know which partition to write to and which Kafka broker has it. In case of Kafka broker failure, the producer will automatically recover. Producers can choose to send a key with the message.

### Message Format
- **Key**: Binary format and can be null.
- **Value**: Binary and can be null.
- **Compression Type**: none, gzip, snappy, lz4, zstd.

Kafka only accepts bytes as input from producers and sends bytes as output to consumers. Message serialization means transforming data or objects into bytes.

**Example**: If we have a key containing object `123` (int) and value containing object `"hello world"`, we apply correct serialization methods to produce bytes.

### Key Partitioner
The key partitioner is the code logic that takes a record and determines which partition to send it to. Key hashing determines the mapping of the key to a partition. By default, the Kafka partitioner hashes keys using the Murmur2 algorithm with the formula:

```
targetPartition = Math.abs(Utils.murmur2(keyBytes)) % (numPartitions)
```

## Consumers

Consumers read data from topics (identified by name) using a pull model. They know which partition to read from, and if the broker fails, consumers know how to recover.

### Consumer Deserializer
The consumer deserializer transforms bytes into objects/data by applying deserialization on value and key. The consumer must know the expected type, and the serialization/deserialization type must not change during a topic lifecycle.

### Consumer Offsets
Kafka stores the offsets at which a consumer group has been reading. The offsets committed are in the Kafka topic named `__consumer_offsets`.

By default, Java consumers automatically commit offsets at least once. There are 3 delivery semantics if chosen to commit manually:

- **At least once**: Commit happens after the message is processed. If processing goes wrong, the message will be read again. This may result in duplicate processing of messages and is crucial to make processing idempotent.
- **At most once**: Offsets committed after the message is received; if processing goes wrong, the message will be lost.
- **Exactly once**: Use the transactional API for Kafka workflows.

## Kafka Brokers

A Kafka cluster is composed of multiple servers (brokers), identified by ID. After connecting to any broker (called bootstrap broker), you'll be connected to the entire cluster.

### Leader Election
Leader election in Kafka happens for partitions, not brokers. Each partition has one leader broker, and if that broker fails, a new leader is elected from the in-sync replicas (ISR) of that specific partition. While brokers can fail, the election mechanism aims to keep individual partition data available.

- Kafka Producers can only write to the leader broker for a partition.
- Consumers by default read from the leader for a partition.
- Kafka consumers can use replica fetching to read from the closest replica.

### Producer Acknowledgments
The acks (acknowledgments) parameter defines the number of replicas that must receive the record before the producer considers the write successful. This is a direct trade-off between latency and durability.

1. `acks = 0` (No Acknowledgment): The producer sends the record and immediately considers it successful without waiting for any response from the broker. This provides the highest throughput but carries the highest risk of data loss if the broker fails.

2. `acks = 1` (Leader Acknowledgment): The producer waits for the Partition Leader to write the record to its local log. While safer than 0, data can still be lost if the leader fails before the followers have replicated the data.

3. `acks = all or -1` (Full ISR Acknowledgment): The leader waits for all In-Sync Replicas (ISR) to acknowledge the record before responding to the producer. This is the strongest available guarantee and is used when data loss is unacceptable.

Pro Tip: *For acks=all to truly guarantee durability, you must also configure min.insync.replicas on the broker or topic level. If min.insync.replicas=2, the leader and at least one follower must acknowledge the write. If the ISR count falls below this number, the producer will receive an error.*

### Topic Durability
Kafka topic durability is achieved with a replication factor of n, allowing recovery even if n-1 brokers are lost.

## Zookeeper and KRaft

### Zookeeper
Zookeeper maintains a list of brokers and manages them. It helps in performing leader election for partitions and notifies Kafka when changes occur. By design, it operates with an odd number of servers. Zookeeper has a leader (for writes) and the rest are followers (for reads).

Reasons why Zookeeper is being phased out:
- Zookeeper is less secure than Kafka.
- It showed issues when scaling Kafka clusters > 100,000 partitions.
- Modern Kafka developers should never use Zookeeper as configuration in Kafka clients.

### KRaft (Kafka Raft)
By removing Zookeeper, Apache Kafka can scale to millions of partitions and becomes easier to maintain and set up. It improves stability, makes monitoring easier, provides a single security model, and offers faster controller shutdown and recovery time. KRaft is implemented as of Kafka 3.x versions.

### The Controller
One broker in the cluster is elected as the "Controller." It is responsible for managing partition leadership and administrative tasks.

### Metadata Management
- **Legacy (Zookeeper)**: Zookeeper stored all cluster metadata.
- **Modern (KRaft)**: Metadata is stored in a specialized internal Kafka topic, making the cluster self-managed and faster to recover.

### In-Sync Replicas (ISR)
A subset of followers that are "caught up" with the Leader. If the Leader dies, only a member of the ISR can become the new Leader.

## Performance Aspects

### Sequential I/O and Zero-Copy
Why is Kafka so fast despite writing to disk?

- **Sequential Writes**: Modern disks are slow at "searching" (random access) but very fast at "streaming" (sequential access). Kafka uses the latter.
- **Zero-Copy (sendfile)**: In a traditional app, data moves: Disk -> Kernel -> App -> Kernel -> Network. Kafka uses the OS `sendfile` system call to move data directly: Disk -> Kernel -> Network. This bypasses the application memory entirely.