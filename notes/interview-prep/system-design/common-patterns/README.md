# Commmon Patterns
[**Pushing Realtime Updates**](./pushing-realtime-updates.md)

[**Managing Long-Running Tasks**](./managing-long-running-tasks.md)

[**Dealing with Contention**](./dealing-with-contention.md)

[**Scaling Reads**](./scaling-reads.md)

[**Scaling Writes**](./scaling-writes.md)

[**Handling Large Blobs**](./handling-large-blobs.md)

[**Multi-Step Processes**](./multi-step-processes.md)

[**Proximity-Based Services**](./proximity-based-services.md)

## Pattern Selection

These patterns often work together to solve complex system design challenges. A video platform might use **Large Blobs** for video uploads, **Long-Running Tasks** for transcoding, **Realtime Updates** for progress notifications, and **Multi-Step Processes** to coordinate the entire workflow.

The key is recognizing which patterns apply to your specific problem and understanding their trade-offs. Start with simpler approaches (polling, single-server orchestration) and only add complexity when you have specific requirements that demand it.

In system design interviews, proactively identifying and applying these patterns demonstrates architectural maturity and helps you focus on the most important aspects of your design rather than getting bogged down in implementation details.