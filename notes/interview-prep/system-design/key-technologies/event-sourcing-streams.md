# Event Sourcing or Streams

For processing vast amount of data or supporting complex processing scenarios like event sourcing. Unlike message queues, streams can retain data for a configurable period of time.

Event sourcing is a technique where changes in application state are stored as a sequence of events. These events can be replayed to reconstruct the application's state at any point in time, making it an effective strategy for systems that require a detailed audit trail or the ability to reverse or replay transactions.

Streams are a good choice for:

1. **When you need to process large amounts of data in real-time.** 
Kafka streams or Apache Flink or Spark Streaming. Processing stream of data to update the system in realtime.
2. **When you need to support complex processing scenarios like event sourcing.** Events become audit trails of what happened to these items.
3. **When you need to support multiple consumers reading from the same stream.** In a real-time chat application, when a user sends a message, it's published to a stream associated with the chat room. This stream acts as a centralized channel where all chat participants are subscribers. As the message is distributed through the stream, each participant (consumer) receives the message simultaneously, allowing for real-time communication. **This is a great example of a publish-subscribe pattern, which is a common use case for streams.**

#### **Things to remember:**

1. **Scaling with Partitioning**
2. **Multiple Consumer Groups**
3. **Replication**
4. **Windowing**: Streams can support windowing, which is a way of grouping events together based on time or count. This is useful for scenarios where you need to process events in batches, such as calculating hourly or daily aggregates of data. Think about a real-time dashboard that shows mean delivery time per region over the last 24 hours.