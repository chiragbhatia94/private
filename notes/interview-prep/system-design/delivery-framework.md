# Delivery Framework & How to tackle the interview

Following are the things to take care about in a system design interview:

- Problem navigation: navigate the entire problem, dont get stuck on small parts
- Solution Design: Give elegant solution
- Technical Excellence: show expertise in Technical Components
- Communication & Collaboration: dont get defensive and be open to suggestions. Also work with the interviewer to get to a solution

As a staff:

1. Match your communication to the interviewer's level: dont over explain trivial stuff
2. Identify the crux of the problem
3. Ruthlessly cut complexity
4. Demonstrate your depth
5. Show off your instincts
    1. make the decision, dont just layout the options
    2. justify the decision, and dont be adament

## Delivery Framework

1. Requirements - 5 mins
    1. Functional requirements: 
    Take clear & concise requirements, mainly focus on top 3 requirements
    2. Non function requirements:
        1. **CAP Theorem**: Should your system prioritize consistency or availability? Note, partition tolerance is a given in distributed systems.
        2. **Environment Constraints**: Are there any constraints on the environment in which your system will run? For example, are you running on a mobile device with limited battery life? Running on devices with limited memory or limited bandwidth (e.g. streaming video on 3G)?
        3. **Scalability**: All systems need to scale, but does this system have unique scaling requirements? For example, does it have bursty traffic at a specific time of day? Are there events, like holidays, that will cause a significant increase in traffic? Also consider the read vs write ratio here. Does your system need to scale reads or writes more?
        4. **Latency**: How quickly does the system need to respond to user requests? Specifically consider any requests that require meaningful computation. For example, low latency search when designing Yelp.
        5. **Durability**: How important is it that the data in your system is not lost? For example, a social network might be able to tolerate some data loss, but a banking system cannot.
        6. **Security**: How secure does the system need to be? Consider data protection, access control, and compliance with regulations.
        7. **Fault Tolerance**: How well does the system need to handle failures? Consider redundancy, failover, and recovery mechanisms.
        8. **Compliance**: Are there legal or regulatory requirements the system needs to meet? Consider industry standards, data protection laws, and other regulations.
    3. Capacity Estimations:
        
        Skip math, and do it when and if its necessary
        
2. Core Entities - 2 mins
3. API or Interface - 5 mins
4. Data Flow - [optional] ~5 mins: for data processing like systems that have sequence of jobs
5. High Level Design: by this point you should have a bruteforce simple 3 tier architecture in place. Here as a staff you should tell that we have to handle NFR of scaling, that we will do right after, first we are giving a E2E system
6. Deep Dives: this is where you will make it handle the NFRs like reaching 100M DAU/ low latency outputs etc.

![image.png](assets/delivery-framework.png)

Avoid talking over the interviewer & make sure you are listening to him and also are proactive.