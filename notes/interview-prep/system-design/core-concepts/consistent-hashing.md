# Consistent Hashing

Keep both keys and server ids on a virtual ring of numbers say 100. Now place your servers on the ring & then each time a new key is expected to be added, calculate the hash, go to the position on the ring and find the first server as we move clockwise, store there.

![image.png](../assets/consistent-hashing.png)

It can be used for Caches to distribute keys, databases for sharding, loadbalancers to assign requests to backend servers, and CDNs to route request to edge servers.