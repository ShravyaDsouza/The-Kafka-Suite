# The Performance Killers

A Kafka cluster can handle gigabytes per second, but only if you avoid these common pitfalls. Most performance issues in Kafka aren't caused by the broker's code, but by how it is used.

## Too Many Partitions

While partitions allow for parallelism, having too many (e.g., 100,000+ per broker) kills performance:

- **File Handle Exhaustion**: Each partition has multiple files (index, log, etc.). The OS can run out of file descriptors.
- **Controller Overload**: If a broker fails, the Controller must elect new leaders for thousands of partitions simultaneously, causing massive downtime.
- **Latency**: More partitions mean more metadata, which increases the time it takes for clients to refresh their metadata.

**Tip**: Aim for no more than 4,000 partitions per broker and 200,000 per cluster (unless using KRaft, which scales much higher).

## Oversized Messages

Kafka is optimized for small messages (kilobytes). Sending 10MB+ messages causes:

- **Memory Pressure**: Producers and consumers need larger buffers, leading to JVM Garbage Collection (GC) spikes.
- **Reduced Throughput**: One giant message blocks the "Sender" thread, preventing thousands of smaller messages from being sent.
- **Disk Fragmentation**: Large chunks of data make log cleaning and compaction less efficient.

## Uncompressed Payloads

Network bandwidth is often the most expensive and limited resource.

- **Killer**: Sending raw JSON or XML without compression.
- **Fix**: Use `lz4` or `zstd`. Compression happens on the producer, saving network bandwidth and disk space.

**Tip**: If the producer uses `gzip` but the broker is configured for `snappy`, the broker must decompress and recompress every message, causing massive CPU spikes. Ensure compression types match!

## Excessive Disk Flushes

Some developers set `log.flush.interval.messages=1` for safety.

- **Killer**: Forces a physical disk `fsync` for every message.
- **Reality**: This destroys performance, turning Kafka's sequential I/O into slow random I/O.
- **Fix**: Trust the OS Page Cache and replication. If one broker dies, the data exists on the other ISR nodes.

## Small Batching (Chatty I/O)

If you send every message as soon as it's ready, you are doing Chatty I/O.

- **Killer**: High CPU overhead for both client and broker because of too many network packets.
- **Fix**: Set `linger.ms=5` or `linger.ms=10` to group messages into batches, drastically increasing throughput with minimal latency impact.

## Metadata Storms

The "N+1" metadata request issue occurs when many clients refresh metadata too frequently.

- **Problem**: 1,000 microservices polling metadata every 30 seconds forces the Controller to answer "Who is the leader for Topic X?" repeatedly.
- **Solution**: Use a Bootstrap Server list and let clients cache metadata effectively.