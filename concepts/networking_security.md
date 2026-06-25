# Networking & Security

Kafka's networking is unique because it requires clients to connect to a "Bootstrap" broker first, which then redirects them to the actual "Leader" of a partition. If the networking isn't configured correctly, the client will fail after the first handshake.

## The "Advertised Listeners" Problem

This is the #1 cause of connection issues in Kafka.

### The Mechanism

When a client connects to a Bootstrap Broker, the broker sends back a metadata map containing the hostnames/IPs of all other brokers.

- **LISTENERS**: What the broker binds to on its local network interface (e.g., `0.0.0.0:9092`).
- **ADVERTISED_LISTENERS**: The address the broker tells the clients to use.

### The Failure

If you run Kafka in Docker and set the advertised listener to `localhost`, a client running on a different machine will try to connect to its own localhost and fail.

## Encryption (SSL/TLS)

By default, Kafka communicates in "Plaintext." Thus, all data in transit must be encrypted.

- **SSL Handshake**: Ensures that the data moving between Producer → Broker and Broker → Consumer cannot be intercepted (Man-in-the-Middle protection).
- **Performance Cost**: Encryption adds a small CPU overhead (usually 2–5%) due to the cryptographic sign/verify process.

## Authentication (SASL)

Authentication proves who the client is. Kafka supports several SASL (Simple Authentication and Security Layer) mechanisms:

- **SASL/PLAIN**: Simple username and password (only safe over TLS).
- **SASL/SCRAM**: Uses salted hashes; more secure than PLAIN.
- **SASL/GSSAPI (Kerberos)**: The enterprise standard for large-scale corporate networks.
- **SASL/OAUTHBEARER**: Uses modern OAuth2 tokens (standard for Cloud-native Kafka like Confluent Cloud).

## Authorization (ACLs)

Once a user is authenticated, ACLs (Access Control Lists) determine what they are allowed to do.

- **Principle of Least Privilege**: A "Weather-App" producer should only have WRITE access to the `weather-data` topic. It should NOT be able to READ the `user-billing` topic.
- **Resource Types**: ACLs can be applied to Topics, Consumer Groups, Clusters, and even Transaction IDs.

## Quotas

In a shared cluster, one "greedy" client can saturate the network card (NIC) and starve others.

- **Network Bandwidth Quotas**: Limit the bytes-per-second a specific Client-ID or User can produce/consume.
- **Request Quotas**: Limit the percentage of time a broker spends processing requests for a specific client to prevent CPU exhaustion.
