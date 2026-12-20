# CAP Theorem

It states you can only have two of three properties at once. Consistency (all nodes see the same data), Availability (every request gets a response), and Partition tolerance (system works even when network connections fail between nodes). Since network partitions are unavoidable in distributed systems, you're really choosing between consistency and availability.

For most systems, availability is the right choice. Systems that need consistency are usually critical banking systems, or ecommerce order processing / inventory management. 

Note: each part of the system can have its own consistency level, like Catalog can be eventually consistent while order management has to be consistent.

PACELC: Incase of a partition choose Availability or Consistency; else choose Latency or Consistency. In practice this means that even when your network is healthy, choosing strong consistency adds latency because nodes need to coordinate before responding.