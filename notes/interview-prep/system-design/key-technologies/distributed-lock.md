# Distributed Lock

Distributed locks are perfect for situations where you need to lock something across different systems or processes for a reasonable period of time. They're often implemented using a distributed key-value store like Redis or [**ZooKeeper**](https://www.hellointerview.com/learn/system-design/deep-dives/zookeeper). The basic idea is that you can use a key-value store to store a lock and then use the atomicity of the key-value store to ensure that only one process can acquire the lock at a time.

Locks can also be set for a certain predefined time to avoid perpetual locking.

Here are some common examples of when to use a distributed lock in a system design interview:

1. **E-Commerce Checkout System:** Use a distributed lock to hold a high-demand item, like limited-edition sneakers, in a user's cart for a short duration (like 10 minutes) during checkout to ensure that while one user is completing the payment process, the item isn't sold to someone else.
2. **Ride-Sharing Matchmaking:** A distributed lock can be used to manage the assignment of drivers to riders. When a rider requests a ride, the system can lock a nearby driver, preventing them from being matched with multiple riders simultaneously. This lock can be held until the driver confirms or declines the ride or until a certain amount of time has passed.
3. **Distributed Cron Jobs:** For systems that [**run scheduled tasks (cron jobs) across multiple servers**](https://www.hellointerview.com/learn/system-design/problem-breakdowns/job-scheduler), a distributed lock ensures that a task is executed by only one server at a time. For instance, in a data analytics platform, a daily job aggregates user data for reports. A distributed lock can prevent the duplication of this task across multiple servers to save compute resources.
4. **Online Auction Bidding System:** In an [**online auction**](https://www.hellointerview.com/learn/system-design/problem-breakdowns/online-auction), a distributed lock can be used during the final moments of bidding to ensure that when a bid is placed in the last seconds, the system locks the item briefly to process the bid and update the current highest bid, preventing other users from placing a bid on the same item simultaneously.

#### **Things to remember**

1. **Locking Mechanisms**: There are different ways to implement distributed locks. 
2. **Lock Expiry**
3. **Locking Granularity**
4. **Deadlocks**