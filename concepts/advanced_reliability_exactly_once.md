# Advanced Reliability: Exactly-Once Semantics (EOS)

Standard Kafka provides "At-Least-Once" delivery. However, in a distributed system, a producer might retry a send that actually succeeded (due to a lost ACK), leading to duplicates. Exactly-Once Semantics solves this.

## Idempotent Producer

Before you can have transactions, you must have idempotency.

- **Mechanism**: The broker assigns each producer a unique PID (Producer ID). The producer attaches a Sequence Number to every message.
- **Logic**: The broker tracks the largest sequence number per PID/Partition. If it receives a duplicate or an out-of-order sequence, it rejects it.
- **Configuration**: Set `enable.idempotence=true`.

## Transactions

Transactions allow a producer to send a batch of messages to multiple partitions such that either all messages are visible to consumers, or none are.

### The Transaction Coordinator

This is a specific module living inside a Kafka broker.

- It manages a dedicated internal topic: `__transaction_state`.
- It tracks the status of ongoing transactions (Ongoing, PrepareCommit, Committed).

### The 2-Phase Commit (Simplified)

- **Initialize**: Producer registers its `transactional.id` with the Coordinator.
- **Begin**: Producer starts a transaction and sends data to various partitions.
- **Commit/Abort**: The producer sends a command to the Coordinator. The Coordinator writes a "Control Marker" to all involved partitions.

## Consumer Isolation Levels

Even if a producer writes transactionally, the consumer must be configured to respect those boundaries.

- **`isolation.level = read_uncommitted` (Default)**: The consumer sees all messages, including those from transactions that were eventually aborted.
- **`isolation.level = read_committed`**: The consumer only sees messages from transactions that have been successfully committed. It will "block" at a Control Marker until the transaction status is known.

## Exactly-Once Processing

This is the most common use of EOS. You read from Topic A, process the data, and write to Topic B.

- **The Goal**: Ensure the "Offset Commit" (Topic A) and the "New Message" (Topic B) happen together.
- **How**: The producer sends the consumer's offsets to the Transaction Coordinator as part of the transaction. If the write to Topic B fails, the offset for Topic A is not committed, ensuring the whole process retries.

## Producer Fencing with Epochs

What if a producer hangs, the transaction coordinator times it out, and then the producer "wakes up" and tries to finish the commit?

- **Epochs**: Each `transactional.id` is associated with an Epoch.
- **Fencing**: When a new producer instance starts with the same ID, the Coordinator increments the Epoch. Any requests from the "old" producer (with the old epoch) are immediately rejected.