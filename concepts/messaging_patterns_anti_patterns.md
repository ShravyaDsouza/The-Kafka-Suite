# Messaging Patterns & Anti-Patterns

## 1. The Fan-Out Pattern

This is the most common Kafka pattern. A single producer sends an event to a topic, and multiple independent consumer groups process it for different purposes.

**Example**: A `New_Order` event is produced.

- Group A (Shipping): Starts a delivery workflow.
- Group B (Billing): Generates an invoice.
- Group C (Inventory): Decrements the stock count.

**Benefit**: The Producer doesn't need to know about the Shipping, Billing, or Inventory systems. They are completely decoupled.

## 2. Event Sourcing

Instead of storing the "Current State" of an object (like a Database row), you store the History of Changes as a sequence of events.

- **The Log is the Truth**: To find a user's current balance, you "replay" all their transaction events from the beginning of time.
- **Benefit**: Total auditability. You can travel back in time to see what the state was at any specific second.

## 3. Request-Response over Kafka

Sometimes Service A needs a specific answer from Service B.

- **The Pattern**: Service A produces a message to a `Request_Topic` with a `Reply_To` header. Service B processes it and produces the answer to a `Response_Topic`.
- **Pro Tip**: This is often an Anti-Pattern. If you need an immediate, synchronous response, a REST API or gRPC call is usually better. Kafka is built for asynchronous throughput, not low-latency request-response.

## 4. The "Database-as-a-Queue" Anti-Pattern

Many teams start by using a SQL table as a queue (using a status column like `PENDING`/`PROCESSED`).

- **Why it fails**: As volume grows, the constant `UPDATE` and `SELECT` queries cause massive lock contention and destroy database performance.
- **The Pro Fix**: Move the "Work Queue" logic to Kafka. Kafka is designed for high-concurrency reads and writes; SQL databases are not.

## 5. The "Big Message" Anti-Pattern (Claim Check)

If you need to send a 500MB video file, do not put it in Kafka.

**The Claim Check Pattern**:

1. Store the 500MB file in S3/Cloud Storage.
2. Produce a Kafka message containing only the URL/Link to that file.
3. The consumer reads the link and downloads the file from S3.

**Benefit**: Keeps the Kafka cluster fast and lean while still triggering the downstream work.

## 6. Smart Endpoints, Dumb Pipes

In the "Pro" world, Kafka is a "Dumb Pipe"—it just moves bytes. All the "Intelligence" (filtering, transformation, routing) should live in the Producers and Consumers.

- **Avoid**: Putting complex logic inside the broker (like custom scripts). This makes the cluster hard to upgrade and debug.