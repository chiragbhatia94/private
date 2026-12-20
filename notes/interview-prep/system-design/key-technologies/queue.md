# Queue

Use queues to handle bursty traffic or separatly scale producers and consumers.

If latency requirements are very strict & strong, dont use Queue. It will definitely break the latency constraints.

Common use cases for queues:

1. **Buffer for Bursty Traffic**
2. **Distribute Work Across a System**

![image.png](../assets/queue.png)

Things to remember:

1. **Message Ordering**: Most queues are FIFO (first in, first out), meaning that messages are processed in the order they were received. However, some queues (like [**Kafka**](https://www.hellointerview.com/learn/system-design/deep-dives/kafka)) allow for more complex ordering guarantees, such as ordering based on a specified priority or time.
2. **Retry Mechanisms for configured retries**
3. **Dead Letter Queues for storing unprocesssable messages for later debugging**
4. **Scaling with Partitions**
5. **Backpressure**: Backpressure is a way of slowing down the production of messages when the queue is overwhelmed. This helps prevent the queue from becoming a bottleneck in your system. For example, if a queue is full, you might want to reject new messages or slow down the rate at which new messages are accepted, potentially returning an error to the user or producer.