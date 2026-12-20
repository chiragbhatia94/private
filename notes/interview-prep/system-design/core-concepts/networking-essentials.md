# Networking Essentials

Usually stick to HTTP over TCP and stateless, only go out of the way to for stateful connections like Websockets (bidrectional) or SSE (unidirectional) when you need genuine realtime updates where HTTP long polling doesnt suffice. 

![image.png](../assets/networking-essentials.png)

Stateful connections cannot be behind a standard loadbalancer, it needs connection persistence.

Load Balancers on Layer 4 which are dumber are useful for Websockets. Layer 7 can be used for routing based on actual HTTP content.