# Scaling Writes

Key techniques

- Horizontal Sharding: select a good partition key, that distribute evenly
- Handling burst events via Queue
- Load Shedding, selectively handling what type of request is okay to drop
- Batching writes together in a single call