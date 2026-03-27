# Kafka Commands

The base command for all examples below is:

```bash
kafka-topics --bootstrap-server localhost:9092 [options]
```

## 1. Create a Topic

To create a new topic, you must specify the name, partitions, and replication factor.

```bash
kafka-topics --bootstrap-server localhost:9092 --create --topic my_topic --partitions 3 --replication-factor 1
```

## 2. List Topics

View all existing topics in the cluster.

```bash
kafka-topics --bootstrap-server localhost:9092 --list
```

## 3. Describe a Topic

Get detailed internal metadata, including partition count, replication factor, and ISR (In-Sync Replicas).

```bash
kafka-topics --bootstrap-server localhost:9092 --describe --topic my_topic
```

## 4. Modify a Topic (Alter)

You can increase the number of partitions (note: you cannot decrease them).

```bash
kafka-topics --bootstrap-server localhost:9092 --alter --topic my_topic --partitions 5
```

## 5. Delete a Topic

Remove a topic and all its associated data.

```bash
kafka-topics --bootstrap-server localhost:9092 --delete --topic my_topic
```

## Summary Table: Common Flags

| Flag              | Description                                      |
|-------------------|--------------------------------------------------|
| --create          | Creates a new topic.                             |
| --list            | Lists all available topics.                      |
| --describe        | Shows detailed info for a specific topic.        |
| --alter           | Changes the topic configuration (like partitions). |
| --delete          | Deletes the specified topic.                     |
| --topic [name]    | Specifies the target topic name.                 |
| --partitions [X]  | Sets the number of underlying log shards.        |

**Note**: If you are running Kafka via Docker, you may need to prefix these commands with `docker exec -it <container_name>`.`