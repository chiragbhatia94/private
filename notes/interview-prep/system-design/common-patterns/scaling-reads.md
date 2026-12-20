# Scaling Reads

For most applications read-write ratio can be assumed 10:1, it may increase with systems like instagram or etc

The solution follows a natural progression: optimize read performance within your database through indexing and denormalization, scale horizontally with read replicas, then add external caching layers like Redis and CDNs.
Key considerations include managing cache invalidation, handling replication lag in read replicas, and dealing with hot keys where millions of users request the same popular content simultaneously.

![image.png](../assets/scaling-reads.png)