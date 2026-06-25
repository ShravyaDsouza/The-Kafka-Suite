# The Tiered Storage Revolution

Traditionally, Kafka was a "short-term" buffer. If you wanted to keep data for years, you had to buy thousands of expensive NVMe/SSD disks. Tiered Storage changes the game by separating Compute from Storage.

## Two-Tier Architecture

Kafka now allows you to split your data storage into two distinct layers:

- **Local Tier (Performance)**: Uses local SSDs on the broker to store the most recent data (e.g., the last 2–24 hours). This ensures that "tailing" consumers (those reading real-time data) still get ultra-low latency.
- **Remote Tier (Retention)**: Once a log segment is closed and reaches a certain age, it is automatically moved to object storage (Amazon S3, Google Cloud Storage, or Azure Blob). This tier is incredibly cheap and virtually infinite.

## Cost and Scale Challenges (Before Tiered Storage)

Before Tiered Storage, if you needed to store more data, you had to add more brokers.

- **The Problem**: Adding a broker adds both Storage and CPU. If you only needed more disk space, you were paying for CPU you didn't use.
- **The Solution**: With Tiered Storage, you can keep 10 years of data on S3 while keeping your broker count small. You scale your brokers based on traffic (MB/s), not retention (GBs).

## Faster Rebalancing

In a standard cluster, moving a 1TB partition from Broker A to Broker B takes hours because 1TB of data must travel over the network.

- **The Revolution**: With Tiered Storage, 99% of that data is already in S3. To "move" the partition, Broker B only needs to download the tiny metadata index and the small Local Tier segment.
- **The Result**: Rebalancing a massive cluster goes from hours to minutes.

## S3 as a System of Record

Because data is now in S3 in a standard format, other systems (like Spark, Trino, or Snowflake) can sometimes read the remote segments directly without putting any load on the Kafka brokers. This makes Kafka the "System of Record" for the entire enterprise.

## Consumer Transparency

How does the consumer know where the data is?

Kafka maintains a Shadow Index. When a consumer asks for an offset from three years ago, the broker sees it isn't on local disk, fetches the specific block from S3, and streams it to the consumer.

- **The Consumer's Perspective**: The consumer has no idea the data came from S3. The API remains exactly the same.

## Cost Efficiency

- **Local SSD Cost**: ~ $0.10 per GB/month.
- **S3/Object Storage Cost**: ~ $0.02 per GB/month.

**Impact**: Tiered Storage reduces the Total Cost of Ownership (TCO) of a Kafka cluster by up to 70% for long-term retention use cases.