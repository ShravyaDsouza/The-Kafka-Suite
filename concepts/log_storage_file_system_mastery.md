# Log Storage & File System Mastery

Kafka's performance comes from its ability to treat the disk as a sequential storage device. However, managing 1TB of data requires more than just appending to a file; it requires sophisticated indexing and cleanup.

## Log Segments

A Kafka partition is not one giant file. It is a directory containing multiple Segments.

- **Active Segment**: The only file currently receiving writes.
- **Closed Segments**: Older files that are immutable (read-only).
- **Segment Rolling**: When a segment reaches a certain size (default 1GB) or age (default 7 days), it is "rolled" (closed), and a new active segment is created.

## Segment Files

Each segment consists of three main files:

- **.log (The Data)**: The actual message bytes.
- **.index (Offset Index)**: Maps a Kafka Offset to a physical byte position in the .log file.
- **.timeindex (Timestamp Index)**: Maps a Timestamp to a Kafka Offset. This is how Kafka allows you to "seek" to a specific point in time (e.g., "Give me all messages from 9:00 AM").

## Sparse Indexing

Kafka doesn't index every single message (that would make the index files too large). It uses Sparse Indexing, creating an entry every 4KB of data. This keeps the indexes small enough to fit entirely in the OS Page Cache.

## Log Cleanup

How does Kafka make room for new data?

- **`cleanup.policy=delete`**: The standard behavior. Segments are deleted once they exceed the `retention.ms` (time) or `retention.bytes` (size).

## Log Compaction

- **`cleanup.policy=compact`**: Instead of deleting the whole file, Kafka looks for messages with the same key. It keeps only the latest value for each key and deletes the old ones. This is essential for storing "state" (like a user's current address).

### Tombstones

In a Compacted Topic, how do you actually delete a key?

You send a message with the Key you want to delete and a Null Value. This is called a Tombstone.

The Log Cleaner will eventually remove both the Tombstone and all previous versions of that key during the next compaction cycle.

## Disk Setup

How should you set up your server's disks for the Suite?

- **JBOD (Just a Bunch of Disks)**: Kafka is designed for this. You can list multiple directories in `log.dirs`. If one disk fails, only those partitions go offline.
- **RAID 10**: Provides better redundancy at the hardware level but is more expensive.

**The Choice**: Most modern high-scale deployments use JBOD and rely on Kafka's internal Replication Factor for redundancy, as it is more cost-effective and faster.

## Zero-Copy

Because the .log files on disk are in the exact same format as the bytes sent over the network, Kafka can use the `sendfile()` system call. It tells the Linux Kernel: "Take these bytes from the Log Segment and shove them directly into the Network Interface Card (NIC)." The CPU never has to look at the data.