# Distributed Cache

You'll want to use a cache to:

1. **Save Aggregated Metrics**
2. **Reduce Number of DB Queries**
3. **Speed Up Expensive Queries**

#### **Things to remember**

1. **Eviction Policy**: Distributed caches have different eviction policies that determine which items are removed from the cache when the cache is full. Some common eviction policies are:
    - Least Recently Used (LRU): Evicts the least recently accessed items first.
    - First In, First Out (FIFO): Evicts items in the order they were added.
    - Least Frequently Used (LFU): Removes items that are least frequently accessed.
2. **Cache Invalidation Strategy**: This is the strategy you'll use to ensure that the data in your cache is up to date. For example, if you are designing Ticketmaster and caching popular events, then you'll need to invalidate an event in the cache if the event in your Database was updated (like the venue changed).
3. **Cache Write Strategy**: This is the strategy you use to make sure that data is written to your cache in a consistent way. Some strategies are:
    - Write-Through Cache: Writes data to both the cache and the underlying datastore simultaneously. Ensures consistency but can be slower for write operations.
    - Write-Around Cache: Writes data directly to the datastore, bypassing the cache. This can minimize cache pollution but might increase data fetch times on subsequent reads.
    - Write-Back Cache: Writes data to the cache and then asynchronously writes the data to the datastore. This can be faster for write operations but can lead to data loss if the cache fails before the data is written to the datastore.