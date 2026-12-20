# Dealing with Contention

Following are the ways

- Pessimistic Locking
- Optimistic Concurrency Control
- Distributed Coordination System
    - 2 Phase Locking
    - Queue based serialization
    - Distributed locks

Important don’t go for distributed coordination by splitting the data into multiple DBs if its not needed, prematurely / unnecessarily complicating is never a good idea.