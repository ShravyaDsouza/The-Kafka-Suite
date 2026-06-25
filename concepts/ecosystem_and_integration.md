# Kafka Ecosystem and Integration

Kafka is rarely an island. It sits between data sources (Databases, APIs) and data sinks (S3, Elasticsearch, Snowflake). The ecosystem provides standardized ways to handle these integrations.

## Kafka Connect

Kafka Connect is a tool for scalably and reliably streaming data between Apache Kafka and other systems. It eliminates the need to write "boilerplate" producer and consumer code for common data sources.

- **Source Connector**: Ingests data from an external system (e.g., PostgreSQL, MongoDB, Twitter API) into Kafka topics.
- **Sink Connector**: Delivers data from Kafka topics into an external system (e.g., Amazon S3, BigQuery, Splunk).
- **Connect Worker**: A dedicated process (can be a cluster) that executes the connectors.
- **Tasks**: The worker breaks a single connector job into multiple tasks to parallelize the data copy process across different partitions or tables.

### Change Data Capture (CDC)

Instead of a database "polling" for changes, a CDC connector (like Debezium) reads the database's transaction logs (Binlog for MySQL, WAL for Postgres).

- Zero impact on database performance.
- Every INSERT, UPDATE, and DELETE becomes an event in Kafka in near real-time.

## Confluent Schema Registry

A producer changes a field from an Integer to a String, and 50 downstream consumers crash.

### How it Works

- **Metadata Storage**: The registry stores a versioned history of your schemas (Avro, Protobuf, or JSON Schema).
- **ID Injection**: The producer sends the data to Kafka but first checks with the Registry. It sends a tiny Schema ID in the message header instead of the full schema.
- **Validation**: The consumer sees the ID, fetches the schema from the Registry, and ensures it can deserialize the message.

### Compatibility Modes

- **BACKWARD**: Consumers using the new schema can read data written with the old schema.
- **FORWARD**: Consumers using the old schema can read data written with the new schema.
- **FULL**: Both backward and forward compatible.

## REST Proxy

Sometimes you have legacy systems or languages (like COBOL or simple PHP) that can't run a full Kafka client.

The REST Proxy provides an HTTP interface to Kafka.

You can POST a message to a topic or GET messages from a consumer group using standard JSON over HTTP.

## Kafka Streams

Kafka Streams: A Java library for building highly scalable, fault-tolerant stream processing apps.

## ksqlDB

ksqlDB: An event streaming database that allows you to write SQL queries against live Kafka topics.