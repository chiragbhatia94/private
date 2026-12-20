# Multi-Step Processes

Key is to try to keep state in a single location, avoid manual error handling and arrive at declarative workflow definitions where system guarantees exactly-once execution & audit trails. Solutions might range from:

- Single System Orchestration
- Distributed event sourcing

Event sourcing helps keep audit trails