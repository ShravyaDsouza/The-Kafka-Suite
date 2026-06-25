# Cluster

A Kafka cluster is a distributed community. To move from a "Side Project" to an "Enterprise Suite," the cluster must be aware of its physical environment and handle multiple teams (tenants) without them interfering with each other.

## Rack Awareness

In a cloud or data center environment, hardware is grouped into "Racks" or "Availability Zones" (AZs). If a single rack loses power, all servers on that rack go dark.

- **The Strategy**: You provide Kafka with a `broker.rack` ID (e.g., `us-east-1a`).
- **The Intelligence**: Kafka's replica assignment algorithm ensures that it never puts all replicas of a partition on the same rack.
- **The Result**: If Rack A fails, Rack B and Rack C still have the data and can elect a new leader instantly.

## Multi-Tenancy and Quotas

In a large organization, the "Marketing Team" and the "Billing Team" might share the same cluster. Without protection, one team's buggy script could saturate the network and crash the other team's app.

- **Bandwidth Quotas**: Limits the MB/sec a specific User or Client-ID can produce or consume.
- **Request Quotas**: Limits the percentage of CPU time the broker spends processing a client's requests.

**The Effect**: If a client exceeds their quota, Kafka doesn't disconnect them; it slows down the response (throttling), forcing the client to back off naturally.

## Metadata Management

Every broker in the cluster is aware of every other broker.

- **The Metadata Cache**: When a metadata change occurs (e.g., a new topic is created), the Controller sends an `UpdateMetadataRequest` to all brokers.
- **Client Connectivity**: This is why a client only needs one broker address (Bootstrap Server) to find the whole cluster. That one broker hands the client a "Map" of the entire cluster.

## Partition Rebalancing

A common "Performance Killer" is a Hot Broker—one server that ends up holding the leaders for all high-traffic topics while other servers sit idle.

- **Tooling**: Kafka does not automatically rebalance partitions if you add a new broker. You must use tools like `kafka-reassign-partitions.sh` or Cruise Control to move data to the new, empty broker.

## Cross-Cluster Replication

How do you sync data between a cluster in New York and a cluster in London?

- **MirrorMaker 2**: A specialized Kafka Connect source that consumes from one cluster and produces to another, maintaining offsets and topic configurations.
- **Cluster Linking (Confluent)**: A more modern approach where brokers communicate directly to mirror topics across geographical regions with less overhead than MirrorMaker.

## Monitoring Metrics

Crucial Metrics for Cluster Health:

- **Under-Replicated Partitions (URP)**: The #1 metric. It tells you if any data is at risk because it hasn't been copied to enough followers.
- **Active Controller Count**: Should always be exactly 1 for the whole cluster.
- **Request Handler Idle Ratio**: If this drops to 0, your brokers are overwhelmed and will start dropping connections.