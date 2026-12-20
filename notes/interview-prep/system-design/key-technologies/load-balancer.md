# Load Balancer

Balances load between instances of service that is horizontally scalable.

In an interview, it can be redundant to draw a load balancer in front of every service. Instead, either omit a load balancer from your design altogether (and just mention that the services are horizontally scaled) or add one only to the front of the design as an abstraction.

Types of Load Balancers:

- L4 (network layer): cant see internal details of the request but this has an extra advantage of persistent connection needed for Web Sockets
- L7 (application layer): can be used everywhere else