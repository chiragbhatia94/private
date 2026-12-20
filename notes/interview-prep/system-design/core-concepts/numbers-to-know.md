# Numbers to Know

Do capacity estimations only when needed, like when calculating if u need to shard or not or how many servers you want.

| **Component** | **Key Metrics** | **Scale Triggers** |
| --- | --- | --- |
| **Caching** | - ~1 millisecond latency
- 100k+ operations/second
- Memory-bound (up to 1TB) | - Hit rate < 80%
- Latency > 1ms
- Memory usage > 80%
- Cache churn/thrashing |
| **Databases** | - Up to 50k transactions/second
- Sub-5ms read latency (cached)
- 64 TiB+ storage capacity | - Write throughput > 10k TPS
- Read latency > 5ms uncached
- Geographic distribution needs |
| **App Servers** | - 100k+ concurrent connections
- 8-64 cores @ 2-4 GHz
- 64-512GB RAM standard, up to 2TB | - CPU > 70% utilization
- Response latency > SLA
- Connections near 100k/instance
- Memory > 80% |
| **Message Queues** | - Up to 1 million msgs/sec per broker
- Sub-5ms end-to-end latency
- Up to 50TB storage | - Throughput near 800k msgs/sec
- Partition count ~200k per cluster
- Growing consumer lag |