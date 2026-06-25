# Disk and Network Internals

Kafka is often faster than the network it runs on. It achieves this not by complex Java code, but by avoiding the JVM and letting the Operating System do the heavy lifting.

## Sequential I/O

Hard drives (HDDs) and even SSDs have a massive performance gap between Random Access and Sequential Access.

- **Random Access**: The disk head must physically move to find data. This is how traditional databases (RDBMS) work with B-Trees.
- **Sequential Access**: Writing data one block after another, like a tape recorder.

**The Result**: Sequential disk access can be as fast as memory (RAM) in some configurations. By using an append-only log, Kafka treats the disk like a giant streaming device.

## Page Cache (RAM as a Buffer)

Kafka does not manage its own in-memory cache. Instead, it relies on the Linux Page Cache.

- When Kafka writes to the "disk," it actually writes to the OS Page Cache (unused RAM). The OS then flushes this to the physical disk in the background.
- If a consumer reads a message immediately after it was produced, Kafka serves it directly from the Page Cache. The data never even touches the physical disk for that read.
- By using the OS cache instead of the JVM Heap, Kafka avoids massive Garbage Collection (GC) pauses and survives application crashes (the data stays in the OS RAM).

## Zero-Copy (The sendfile syscall)

In a traditional web server, moving data from a file to a socket looks like this:

1. Disk to Kernel Buffer
2. Kernel Buffer to User-Space App Buffer (Context Switch 1)
3. App Buffer to Kernel Socket Buffer (Context Switch 2)
4. Socket Buffer to NIC (Network Interface Card)

Kafka uses the Zero-Copy optimization: It uses the Linux `sendfile` system call. This tells the kernel to move data directly from the Page Cache to the Network Card, bypassing the Application (JVM) entirely.

**Impact**: 60% reduction in CPU cycles and a massive decrease in memory bandwidth usage.

## Batching

Kafka groups messages into batches. This isn't just for the producer; it's for the OS.

- **I/O Operations**: Sending 1000 messages in one "clump" is much cheaper than 1000 individual network packets.
- **Compression Efficiency**: Larger batches result in much better compression ratios (Snappy/Zstd), as there is more recurring data to "shrink."

## Log Segmentation

Kafka doesn't store a topic in one giant file. It breaks it into Segments (default 1GB).

- **Active Segment**: The only file currently being written to.
- **Closed Segments**: Older files. These are the only files that can be deleted (Retention) or Compacted.
- **Sparse Index**: Kafka maintains a small index file that maps offsets to physical byte positions in the segment, allowing it to find any message in $O(1)$ or $O(\log N)$ time without a full scan.