# Pushing Realtime Updates

For client side updates, following are the possible approaches:

- HTTP Polling (with Long Polling)
- SSE (Server Sent Events, unidirectional, works on both l4 & l7 load balancer)
- WebSocket (bidirectional, needs L4 loadbalancer)
- WebRTC (Advanced pattern, only beneficial if we have a extremely realtime system like Google Doc or something)

![image.png](../assets/pushing-realtime-updates.png)

For server based realtime updates can be achieved by Pub Sub systems like Kafka.