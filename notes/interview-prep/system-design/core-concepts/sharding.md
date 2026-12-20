# Sharding

Only when a single DB cant handle, typically 10+ TB data in postgres. Write throughput 10k+ and read throughput, that even read replica’s cant handle. Always start by checking the primary’s CPU, disk IOPS, replication lag, and write latency

“The primary is at 80 percent CPU, write latency is breaking our SLA, and vertical scaling has been exhausted, so I would shard by **user_id**.”

Choose shard key very very carefully, as cross shard trasactions are very very difficult and slow. 

Issues to take care when sharding:

- Hotspots or celebrity shard
- Cross shard transactions need SAGA or distributed transactions via 2 PC etc.