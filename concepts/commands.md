## Start Kafka (Mac - Homebrew)

For Kafka installed via Homebrew (Kafka 4.x), start the broker using:

```bash
kafka-server-start $(brew --prefix)/etc/kafka/server.properties
```

To view all available configuration files:

```bash
ls $(brew --prefix)/etc/kafka
```

Example output:

```
broker.properties
controller.properties
producer.properties
consumer.properties
server.properties
...
```

> **Note:** Depending on the Kafka version and installation method, configuration file locations may differ. Some installations use `kraft/server.properties`, while newer Homebrew installations expose `server.properties`, `broker.properties`, and `controller.properties` directly under the `etc/kafka` directory.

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

## 6. Produce messages
```bash
kafka-console-producer --bootstrap-server localhost:9092 --topic my_topic
```

## 7. Consume messages
```bash
kafka-console-consumer \
  --bootstrap-server localhost:9092 \
  --topic my_topic \
  --from-beginning
```

## 8. Check consumer groups
```bash
kafka-consumer-groups \
  --bootstrap-server localhost:9092 \
  --list
```

## 9. Describe a consumer group
```bash
kafka-consumer-groups \
  --bootstrap-server localhost:9092 \
  --describe \
  --group my-group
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