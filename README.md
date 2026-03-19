# PubSub - Rust

A simple Redis pub/sub implementation in Rust with two separate binaries:

- **Publisher** — connects to Redis and publishes messages to the `test` channel every second
- **Receiver** — connects to Redis and listens for messages on the `test` channel

## Run

Start Redis:
```bash
docker run -d -p 6379:6379 redis:8.0.6-alpine3.21
```

Start the receiver first, then the publisher:
```bash
cd receiver && cargo run
cd publisher && cargo run
```
## Credit
Based on [Implementing Redis Pub/Sub in Rust](https://medium.com/@aniketsuryawanshixz1/implementing-redis-pub-sub-in-rust-81d6c6dae1ec) by Aniket Suryawanshi.