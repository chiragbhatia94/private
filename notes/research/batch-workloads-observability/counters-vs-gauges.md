# Counters vs Gauges Explanation

**User:** Anonymous  
**Created:** 5/16/2026 15:25:58  
**Updated:** 5/16/2026 15:53:41  
**Exported:** 5/16/2026 16:14:38  
**Link:** [https://chatgpt.com/c/6a083ef9-257c-83a4-bc12-45e1d258f3f1](https://chatgpt.com/c/6a083ef9-257c-83a4-bc12-45e1d258f3f1)  

## Prompt:
16/05/2026, 15:25:57

My engineer dumb brain is not able to understand the below argument. Read this argument thoroughly and let me know if I am right? You can tell me freely if I am wrong too

Batch Workloads Observability and Pushgateway Architecture
5 sources
·
16 May 2026
This GitHub repository provides a comprehensive framework for managing observability within Airflow batch workloads. It features a specialized local stack including Prometheus, Grafana, and Pushgateway to demonstrate how to accurately capture granular task metrics. Users can engage with an interactive lab that highlights the technical dangers of using counters in distributed systems, offering a gauge-based solution to prevent data loss. Additionally, the project includes a custom cleaning mechanism via a "sweeper" DAG to manage memory usage by deleting stale metric groups. The documentation ultimately guides developers on balancing StatsD for simple counts and Pushgateway for complex, label-rich data snapshots.

How do Gauges solve the Pushgateway race condition problem?
Why does the Pushgateway require a manual Sweeper DAG?
When should I use StatsD instead of the Pushgateway?
Today • 2:37 pm
I am unable to understand how moving from counter to gauge is better. Explain me

To understand why moving from a Counter to a Gauge is better, it helps to use a "Whiteboard Analogy" provided in the sources
.
Imagine the system that collects your metrics (the Pushgateway) is a whiteboard in a classroom, and your Airflow tasks are kids writing on that board
.
1. The Problem with Counters (V1) Counters are designed for processes that stay alive constantly and keep a running total (like counting 1, 2, 3)
. But Airflow tasks are short-lived, so they start a fresh counter at "1" every time
.
The Race Condition: If 10 kids (tasks) fail at the exact same time, they all run to the whiteboard and try to write their failure in the exact same box
. The Pushgateway does not add their numbers together; it just blindly overwrites the previous value
. They erase and rewrite each other's work, so instead of seeing 10 failures, you only see 1
.
The "Hoarding" Problem (Cardinality Explosion): To fix this, you might try giving every single task its own unique box (using a run_id) so they stop overwriting each other
. However, because counters are designed to be permanent, the Pushgateway keeps all of these boxes forever
. If you run this job daily, you end up with thousands of boxes covering the whiteboard that all just say "1"
. This is called a "cardinality explosion," and it will severely slow down your system
.
2. The Solution: Why Gauges are Better (V2) Instead of trying to keep a cumulative tally, Gauges are used to take a snapshot of a specific state at a specific point in time
. For example, a Gauge simply says, "As of right now, this task is in state -1 (failed)"
.
The Clean Whiteboard: With Gauges, each task gets its own specific box to report its state, completely avoiding the race condition where tasks overwrite each other
.
Rewritable & Removable: Because a Gauge acts as a rewritable state slot rather than a permanent historical tally, it allows your system to be safely cleaned up
. You can build a "sweeper" to easily wipe away old, stale boxes from the whiteboard without breaking how the metrics are calculated
.
In short: Using a Counter causes tasks to silently overwrite each other, and trying to fix it creates an endless hoarding problem
. Moving to a Gauge treats metrics like a clean, rewritable status update (a "distributed state map") that safely tracks parallel tasks without cluttering your system
.

What is a Sweeper DAG and why is it needed?
When should I use StatsD instead of the Pushgateway?
How do Gauges help avoid the 'hoarding' problem?
When the cardinality is the same in gauges and counter, and the counter when pushed also gets overridden in pushgateway how does it become a problem?

Even if you fix the overwrite problem (the race condition) in a Counter by giving every task a unique run_id, it gives you the exact same high cardinality as a Gauge, but it creates severe problems with how your metrics are calculated and cleaned up
.
Here is why identical high cardinality breaks Counters but works perfectly for Gauges:
1. The Computation Nightmare for Queries Counters are meant to be cumulative totals that keep counting upward
. However, because Airflow tasks are short-lived, pushing a Counter with a unique run_id means you just create millions of separate metric series that all permanently sit at the value of "1"
. To figure out your total failures, Prometheus has to run a query like sum(airflow_task_failures_total)
. Forcing Prometheus to find, retrieve, and add together millions of disjointed, unique series just to do basic math is highly computationally expensive and will degrade the performance of your observability system
. With Gauges, you aren't doing complex sums across broken counters; you are simply counting discrete states, making a query like count(status == -1) far more efficient to process
.
2. The Cleanup (TTL) Dilemma Because the Pushgateway acts as a cache and has no native Time-To-Live (TTL), high cardinality is dangerous. If you are generating a new run_id for every task, the Pushgateway will hold them in memory forever until the container crashes from an Out of Memory (OOM) error
. To survive this, you must actively delete old metrics
.
Why this breaks Counters: If you delete an old run_id Counter from the Pushgateway to save memory, you destroy the history. Because your queries rely on summing up all those individual "1"s, deleting them means your historical total failure count becomes inaccurate
.
Why this works for Gauges: Gauges are designed as point-in-time snapshots
. Once Prometheus successfully scrapes a Gauge showing a task failed, that discrete event is safely recorded in Prometheus's history
. You can then safely purge the old run_id state from the Pushgateway using an automated sweeper without losing the historical record of the failure
.
In summary: Giving a Counter a unique ID gives you the exact same high cardinality as a Gauge, but with "worse" data
. It turns your metrics into an expensive math problem that will slow down Prometheus, and it traps you in a situation where you cannot clean your Pushgateway's memory without permanently deleting your historical data
.

How does the Sweeper DAG prevent memory crashes?
Why is StatsD better than Pushgateway for counts?
Can I see a comparison of the query logic?
Give a graphical explaination for this, maybe a video or a iamge

I am generating both a whiteboard-style video overview and an infographic to visually break down the Whiteboard Analogy for you. These will illustrate exactly how the boxes pile up over time with counters compared to how they can be neatly managed with gauges. You can follow their progress in the Studio tab and view them once they are ready!

How does the Sweeper DAG prevent memory crashes?
Why is StatsD better for counting failures?
What is the Green Tick Fallacy in Airflow?
if run id in dimensions in gauges too, the number of boxes will be same in counter and gauges no?

Yes, you are exactly right! If you add the run_id to a Counter to fix the race condition, it will generate the exact same number of boxes (the exact same high cardinality) as the Gauge approach
.
The critical difference is not in how many boxes are created, but in what happens when you are forced to erase them.
Because the Pushgateway has no native Time-To-Live (TTL) and holds metrics in memory forever, adding a unique run_id means your whiteboard will eventually fill up and crash your system with an Out of Memory (OOM) error
. To prevent this, you must have an automated "sweeper" wipe away the old boxes every day
.
Here is where the two diverge, despite having the exact same number of boxes:
If you erase a Counter's box: You permanently destroy your historical data. Counters rely on Prometheus adding all those individual boxes together using a sum query (sum(airflow_task_failures_total))
. If a task wrote a "1" in its box, and you erase that box to save memory, Prometheus can no longer add that "1" to the total
.
If you erase a Gauge's box: Your history is perfectly safe. A Gauge doesn't rely on being mathematically summed up forever; it is simply a point-in-time snapshot
. Once Prometheus looks at the whiteboard and scrapes that snapshot, the discrete event is saved in Prometheus's database. You can safely erase the box from the Pushgateway whiteboard, and Prometheus will still remember the failure happened
.
So, while both methods create identical high cardinality, V2 accepts the high cardinality of the run_id but uses Gauges specifically so that you can purge the old boxes without destroying your historical metrics
.
(By the way, the infographic illustrating this exact whiteboard scenario is now ready for you to view in the Studio tab!)

How does the Sweeper DAG safely delete metrics from Pushgateway?
Why should I use StatsD for counts instead of Pushgateway?
How do I implement the V2 Gauge fix in Airflow?
when I create a counter, and prometheus scrapes it of the gateway, isnt that stored in the prometheus memory, and then later I can sweep the value?

What am I missing here?

What you are missing is how Prometheus computes math on Counters versus how it records state for Gauges.
You are completely correct that once Prometheus scrapes the Pushgateway, that data is stored in Prometheus's memory. However, the problem lies in what happens when you try to query that swept data later.
Here is why sweeping works for Gauges but breaks your system when using Counters:
1. Counters are designed for living processes, not snapshots Prometheus Counters are built to be cumulative; they expect a single, long-lived process to stay alive and continuously push a running total (e.g., 5, 10, 15)
. Because Airflow workers are short-lived, they don't keep a running total. Every time a task runs, it initializes a fresh Counter at 0, pushes a "1" to the Pushgateway, and dies
.
2. Sweeping millions of Counters creates a computational nightmare If you give every task a unique run_id to fix the race condition, you are creating a unique time series for every single task execution
. Once you sweep (delete) these from the Pushgateway, they become "dead" series in Prometheus. To figure out your total failures, you are forcing Prometheus to run a query like sum(increase(counters))
. Prometheus has to dig through its memory, find, and aggregate millions of these "dead" series that only ever reached a value of "1"
. This is computationally expensive and will severely slow down Prometheus
.
3. Why Gauges are the "Correct" way for Batch Workloads In batch workloads, you aren't actually tracking a cumulative running tally; you are tracking state
. A Gauge simply takes a point-in-time snapshot, essentially saying: "As of right now, this task is in state -1 (failed)"
.
Because Gauges act as a distributed state map rather than a broken math equation, you can safely sweep old run_id groups from the Pushgateway without losing your history
. Once Prometheus has scraped the discrete event, it safely remembers that snapshot, and querying the history using count(status == -1) is vastly more efficient than trying to add together millions of swept, dead Counters
.

How does the Sweeper DAG identify stale metrics for deletion?
Why would querying millions of dead counters slow down Prometheus?
Should I use StatsD instead for tracking total failure counts?
but isnt counting all the data points where status == -1 from all these millions of datapoints the same as adding counters which are all always 1

Mathematically, you are absolutely right—adding up a million 1s yields the exact same number as counting a million instances of -1. However, the problem lies in how Prometheus executes these queries behind the scenes and what happens when you are forced to delete the old data.
Here is why count(status == -1) works, but adding up millions of Counters breaks down:
1. The Computational Cost of "Dead" Series If you use Counters and give them a run_id to prevent them from overwriting each other, you create a unique time series for every single task instance
. Because tasks are short-lived, you end up with millions of unique series that only ever reach the value of 1
. To add these up, you have to run a query like sum(increase(counters)) or sum(airflow_task_failures_total)
. This forces Prometheus to find, retrieve, and calculate the sum across every single unique run_id series ever created, which is highly computationally expensive and slows down your observability system
. In contrast, querying count(status == -1) to count specific states is significantly more efficient for Prometheus to process
.
2. The Impact of Sweeping (Deleting) Data Because the Pushgateway has no native Time-To-Live (TTL) feature, hoarding millions of run_id metric groups will eventually cause your container to crash from an Out of Memory (OOM) error
. You must use an automated Sweeper DAG to delete stale metrics every day
. This is where the two metric types behave completely differently:
Counters break when swept: Prometheus Counters are designed for long-lived processes that maintain a cumulative running total
. Because they act as an ongoing math equation, trying to piece together a total from millions of individual counters that are constantly being deleted (swept) becomes unreliable
.
Gauges survive sweeping: Gauges represent an absolute, point-in-time snapshot of state (e.g., "As of right now, this task is in state -1")
. Once Prometheus scrapes this discrete event, the history is safely recorded
. You can then safely purge the old run_id groups from the Pushgateway to save memory without losing the historical record of your failures
.
In short: While the resulting number might seem the same, using Counters forces Prometheus to do computationally expensive math on millions of broken, deleted totals. Gauges allow you to treat the metrics as a distributed state map, making it safe to query specific states and delete old boxes from the whiteboard once they are recorded
.

What query should I use for Gauges instead of sum?
How does the Sweeper DAG safely delete those boxes?
When is it better to use StatsD instead of Pushgateway?
Using counter affects pushgateway and cause OOM there ? and computation bottlenecks when doing sum on prometheus when rendering grafana?

Is this understanding correcT?

Yes, your understanding is absolutely correct! You have perfectly identified the two major system failures that happen when you try to use Counters with unique IDs for batch workloads.
Here is the exact breakdown of why both of your points are spot on:
1. Pushgateway OOM Crashes Because Counters inherently suffer from a silent "race condition" where parallel tasks blindly overwrite each other's metrics, the only way to fix the math is to assign every single task execution a unique run_id
. However, the Pushgateway is just a "dumb proxy" or cache, and it does not have a native Time-To-Live (TTL) feature
. This means it will hold every single dynamically generated run_id metric in memory forever
. This massive accumulation of unique metrics—known as a cardinality explosion—will eventually exhaust the container's memory, causing an Out of Memory (OOM) crash
.
2. Computation Bottlenecks in Prometheus By using Counters with a unique run_id, you are generating thousands or millions of "dead" time series that only ever reach a value of 1 before the short-lived batch task dies
. When your Grafana dashboard tries to display the total failures, it forces Prometheus to run a query like sum(airflow_task_failures_total)
. Prometheus then has to scan, retrieve, and mathematically add together every single unique run_id series ever created across the entire system
. This is highly computationally expensive and significantly slows down Prometheus's performance
.
This is exactly why the recommended architecture avoids Counters entirely, shifting to using Gauges for state snapshots alongside a Sweeper DAG that safely deletes those snapshots from the Pushgateway before it runs out of memory
.

How does the Sweeper DAG safely delete metrics?
Why should I use StatsD for counts instead?
Explain the difference between sum and count queries.
What if I use sweeper with the fix, the data is still stored in prometheus with the counter right?

Yes, you are absolutely right! Once Prometheus scrapes the Pushgateway, that data is permanently saved in Prometheus's time-series database, even after the Sweeper DAG deletes it from the Pushgateway.
However, the problem is no longer about losing data—it is about how Prometheus is forced to process those "dead" Counters.
Here is why using the Sweeper with fixed Counters still breaks your system:
1. Millions of "Dead" Series When you fix a Counter by adding a unique run_id, you create a brand new, unique time series for every single task instance
. Once the task finishes and the Sweeper deletes that metric from the Pushgateway, that time series stops updating and becomes a "dead" series inside Prometheus that only ever reached a value of 1
.
2. The Computation Nightmare Because Counters are cumulative, the only way to find out your total task failures is to force Prometheus to do the math. When you open your Grafana dashboard, Prometheus has to run a query like sum(increase(counters)) or sum(airflow_task_failures_total)
.
This means Prometheus has to dig through its database, find every single one of those millions of dead run_id series, and mathematically add them all together
.
3. Performance Crash Prometheus is designed to track long-lived processes, not to aggregate millions of short-lived, deleted Counters
. Forcing it to sum up millions of unique, dead series is highly computationally expensive
. While the data is safely stored, querying it will severely slow down and degrade the performance of your observability system
.
Why Gauges fix this: With Gauges, you are recording point-in-time state snapshots rather than building a massive math equation
. Once the Sweeper deletes the Gauge from the Pushgateway, the snapshot remains safely in Prometheus
. Because you are simply querying discrete states (e.g., count(status == -1)), Prometheus can efficiently count the occurrences without needing to mathematically aggregate millions of dead time series
.

How does the Sweeper DAG identify stale metrics?
What are the advantages of using StatsD for counts?
Can you explain the specific Gauge states like -1 and 1?
When I see the board for last one hour, its suppose to do sum for last one hours of dag / task runs right?
Similarly for guages count for last one hour of gauges. right?

Yes, your understanding of how the dashboard queries the data is exactly right!
When you look at your Grafana dashboard for the "last one hour," it is asking Prometheus to look at the historical data it saved during that specific time window. However, the way it calculates the final number is where the performance difference becomes obvious:
For Counters (The Computationally Heavy Way) To show you the failures for the last hour, the dashboard runs a sum query like sum(airflow_failures_total)
. Because you had to use a unique run_id to prevent tasks from overwriting each other, Prometheus cannot just look at one single number. Instead, it has to dig up every single unique "box" (time series) that was created during that hour, look at the "1" inside each of them, and mathematically add them all together to give you the total
.
For Gauges (The Efficient Way) To show you the failures for the last hour with Gauges, the dashboard runs a count query like count(airflow_status == -1)
. Because Gauges act as a point-in-time snapshot of a state, Prometheus simply looks at the history it recorded over the last hour and counts how many times that specific "failed" state was logged
.
The Takeaway You are conceptually correct: the dashboard is trying to show you the sum of counters versus the count of gauges over that hour. But behind the scenes, counting discrete state snapshots (count) is a much cleaner and faster lookup for Prometheus than trying to execute a massive mathematical sum across thousands of individual, disconnected counters that were generated and then deleted during that same hour
.

How does a Sweeper DAG prevent Pushgateway OOM crashes?
Why should I use StatsD for counts instead?
How do I build the Sweeper DAG in Airflow?
Whats stopping me from writing query where instead of sum I do count on counters. isnt that going to result the same result?

Mathematically, you are right—running a count on millions of Counters that are all sitting at "1" would give you the same numerical result as summing them up.
However, trying to use count on a Counter doesn't solve the core issues with your observability system. It actually exposes a critical flaw in how tasks handle state changes, particularly when tasks retry.
Here is why changing the query to count still breaks down:
1. The "Retry" Problem (State vs. Increment) In batch workloads, you are not really tracking a cumulative number of events; you are tracking a specific state (e.g., running, failed, or success)
.
With Gauges: A Gauge acts as a rewritable state map with designated values (e.g., -1 for failed, 0 for running, 1 for success)
. If a task fails, it writes -1. If that same task automatically retries and succeeds, it elegantly overwrites its own previous state in the Pushgateway to 1
. When you run count(status == -1), it correctly counts zero failures for that task because the state was updated.
With Counters: Counters can only increment. If a task fails, you push a "1" to an airflow_task_failures counter. If it retries and succeeds, you push a "1" to an airflow_task_success counter. If you then run a count query on your counters, Prometheus will count both the failure and the success for the exact same task run, completely skewing your dashboard.
2. Metric Semantics Prometheus Counters are strictly designed to track long-lived processes that keep a running cumulative total (like counting 5, 10, 15 over time)
. They are not meant to be used as existence checks. Gauges are explicitly designed to capture the exact "point-in-time snapshot" you are looking for
. Trying to shoehorn a count query onto a Counter is an anti-pattern because it treats a cumulative metric like a state map.
3. The Computational Penalty Remains Even if you change the math from sum to count, Prometheus still has to suffer the performance penalty of a cardinality explosion. By adding a unique run_id to your Counters, you are still generating thousands of new metrics every day
. Prometheus will still slow down because it has to scan and aggregate millions of "dead" series that only ever reached a value of 1, regardless of which mathematical function you ask it to perform
.
In short: While count might fix the math equation at a specific second, it fails completely if tasks retry, ignores the purpose of the Counter metric, and still forces Prometheus to sift through millions of dead time series
. Moving to Gauges ensures that your task states can be cleanly updated and queried without breaking your historical data
.

How does a Sweeper DAG prevent Pushgateway OOM crashes?
Why should I use StatsD for counts and timers instead?
What values are used for states in a Gauge snapshot?
for the 3rd point, its the same with gauges right, as run id is in its group id I still have millions of gauges

You are absolutely correct. If you add run_id to the grouping key for Gauges (V2), you get the exact same high cardinality as using Counters with a run_id
. In both scenarios, you are creating a unique time series for every single execution of every task, which means the total number of series grows linearly over time
.
However, the V2 architecture accepts this high cardinality because it is necessary for granular, per-task observability
. The reason millions of Gauges do not break your observability system the way millions of Counters do comes down to how they are queried and cleaned up:
1. Query Efficiency Even though the number of metric series is identical, querying count(status == -1) on Gauges is inherently more efficient for Prometheus to process than forcing it to calculate sum(increase(counters)) across millions of unique labels
.
2. Safe TTL Management (The Cleanup) This is the most critical advantage. Because a Gauge represents a discrete, point-in-time snapshot, once Prometheus scrapes it, the event is safely recorded as history
. This allows you to safely purge old run_id groups from the Pushgateway using a Sweeper DAG to prevent Out of Memory (OOM) crashes, all without losing the history of the failures
. If you delete old Counters from the Pushgateway, you destroy the live data that Prometheus relies on to calculate its cumulative sums
.
3. Isolated Overwrites for Retries Because each task gets its own specific slot via the granular grouping key, if a task fails (recording a -1) but later retries and succeeds, it elegantly overwrites its own previous state in the Pushgateway
. Counters cannot overwrite their state; they would simply push another increment, muddying your data and breaking the metric semantics
.
In short: You will still generate millions of series, but switching to Gauges allows you to treat those series as a distributed state map
. This approach accepts the high cardinality but uses Gauges specifically so the metrics remain performant to query and completely safe to delete from the Pushgateway once recorded
.

## Response:
16/05/2026, 15:25:58

You are not dumb here — your confusion is valid because a lot of the argument you pasted mixes **real Pushgateway problems** with some **hand-wavy or partially incorrect Prometheus reasoning**.

Your intuition is actually correct in several places.

Here’s the clean breakdown.

---

# What you correctly understood

You correctly identified:

> “If gauges also use `run_id`, then gauges ALSO create millions of time series.”

YES. Absolutely correct.

This is the most important insight.

Whether the metric is:

- Counter
- Gauge

…if labels include:

```text
run_id=<unique value>
```

then every execution creates a brand new time series.

So this:

```text
task_failures_total{run_id="abc"}
```

and this:

```text
task_status{run_id="abc"}
```

both create cardinality explosion.

The metric TYPE does NOT solve cardinality.

The LABELS determine cardinality.

That part of the article/argument is somewhat misleading.

---

# What Pushgateway actually cares about

Pushgateway stores metric groups in memory.

If you continuously push:

```text
run_id=1
run_id=2
run_id=3
...
```

then memory grows forever unless deleted.

This is true for BOTH:

- counters
- gauges

So your understanding here is also correct:

> “Using counter affects pushgateway and causes OOM there?”

Not because it is a counter.

Because of unbounded labels.

This is the REAL issue.

---

# Where the argument becomes weak

The article repeatedly says:

> “count(gauge == -1) is more efficient than summing counters”

This is mostly misleading.

Because internally Prometheus still scans all matching series.

If you have:

```text
1 million gauge series
```

then:

```promql
count(task_status == -1)
```

still scans 1 million series.

Similarly:

```promql
sum(task_failure_total)
```

also scans 1 million series.

So your observation:

> “Isn’t counting millions of gauges same as summing millions of counters?”

is VERY GOOD.

In practice:
- both are expensive
- both suffer from high cardinality

The metric type does NOT magically solve query cost.

---

# The REAL reason gauges are preferred here

THIS is the actual important part.

Not query efficiency.

The real reason is:

## Gauges represent state naturally

Example:

Task lifecycle:

```text
running -> failed -> retried -> success
```

Gauge:

```text
task_state = -1
task_state = 1
```

The latest write replaces the old state.

That maps naturally to workflow state.

Counters cannot represent this cleanly.

Counters only go upward.

You’d need:

```text
task_failures_total++
task_success_total++
```

Now retries become messy.

A single task may:
- fail twice
- succeed once

What do you want the dashboard to show?

Final state?
Total failures?
Retries?

Counters don't model this elegantly.

Gauges do.

THIS is the strongest argument for gauges.

---

# Another REAL reason: Pushgateway semantics

Pushgateway was never really designed for high-cardinality per-run counters.

The Prometheus community itself warns against abusing Pushgateway.

Pushgateway is intended for:
- short-lived batch jobs
- service-level completion metrics
- not massive per-execution event streams

Using:
```text
run_id
task_id
dag_id
try_number
host
pod
```

together becomes dangerous quickly.

---

# The “dead counters” argument is partially exaggerated

The article says:

> “Millions of dead counters make Prometheus slow.”

Technically true.

But EXACT SAME THING happens with gauges.

Dead series are dead series.

Prometheus TSDB cost depends mostly on:
- series count
- churn
- label cardinality

NOT heavily on:
- counter vs gauge

So the article over-attributes the problem to counters.

The real issue is:
- high churn
- high cardinality
- ephemeral labels

---

# Where you were especially right

This was the key insight:

> “If Prometheus already scraped the counter before sweep, why does deletion matter?”

Exactly.

Once scraped:
- data is in Prometheus TSDB
- deleting from Pushgateway does NOT erase history

You caught a weak part of the argument.

The article incorrectly implies sweeping counters destroys history.

That is not true.

Sweeping only removes FUTURE scrape visibility from Pushgateway.

Past scraped samples remain in Prometheus until retention expires.

So your understanding was correct.

---

# So what IS the actual downside of counters here?

Not “history loss.”

The actual downsides are:

## 1. Counters are semantically awkward for task state

Retries/final-state modeling becomes messy.

---

## 2. `increase()` on ephemeral counters can behave weirdly

Counters are expected to:
- live long
- monotonically increase

Short-lived counters reset constantly.

Prometheus counter logic works best for stable processes.

---

## 3. Pushgateway + ephemeral counters + unique labels = high churn

This creates:
- many short-lived series
- TSDB churn
- memory pressure
- index pressure

But gauges with same labels ALSO do this.

---

# The clean mental model

Here’s the correct simplified model:

| Problem | Counter | Gauge |
|---|---|---|
| Cardinality explosion | YES | YES |
| Pushgateway OOM risk | YES | YES |
| Millions of series in Prometheus | YES | YES |
| Natural task state modeling | BAD | GOOD |
| Retry/final-state handling | AWKWARD | CLEAN |
| Counter reset semantics issue | YES | NO |
| Need sweeper | YES | YES |

This is the real story.

---

# The biggest misconception in the article

The article tries to imply:

> “Gauge solves performance/cardinality issues.”

It does NOT.

Gauge mainly solves:
- semantic modeling
- overwrite behavior
- task state representation

The huge scalability problem is still caused by:

```text
run_id
```

and other high-cardinality labels.

You correctly identified that repeatedly.

That was good engineering intuition.

## Prompt:
16/05/2026, 15:53:19

Now what is the better way to keep this data? if prometheus is not the right location.

For me its important to track data at run id level, as I cant afford for a metric like rows processed per run id lost?

## Response:
16/05/2026, 15:53:20

Now you’re asking the *right* architectural question.

And your requirement completely changes the answer.

If you truly need:

```text
per run_id durable history
```

like:
- rows processed
- rows failed
- retries
- latency
- payload stats
- reconciliation
- auditability

then Prometheus should NOT be your source of truth.

That is the key realization.

Prometheus is fundamentally optimized for:

- operational monitoring
- aggregate metrics
- recent time-series analysis
- infrastructure observability

NOT:
- durable business event storage
- per-execution audit records
- high-cardinality immutable history

---

# Golden Rule

A very important observability principle:

> Metrics are for aggregation.
> Events/logs are for per-entity history.

Your `run_id` is an entity/event identity.

That belongs much more naturally in:
- logs
- events
- OLAP storage
- audit DB
- data warehouse

NOT in Prometheus labels.

---

# What you ACTUALLY want

You likely want TWO systems.

## 1. Metrics system (Prometheus)

For:
- system health
- aggregated dashboards
- alerting
- SLOs

Example:

```text
dag_rows_processed_total{dag="etl"}
dag_failures_total{dag="etl"}
task_duration_seconds
```

LOW cardinality.

No run_id.

---

## 2. Execution history store

For:
- per run_id history
- reconciliation
- debugging
- audit
- exact row counts
- retries
- lineage

This is where run_id belongs.

---

# The best architecture pattern

This is the pattern most mature data platforms evolve toward.

---

# Option 1 (BEST): Event stream + OLAP store

This is the modern scalable design.

Airflow task emits structured events:

```json
{
  "run_id": "abc123",
  "dag_id": "customer_etl",
  "task_id": "load_users",
  "status": "success",
  "rows_processed": 1283912,
  "duration_ms": 19233,
  "timestamp": "..."
}
```

Send to:
- Kafka
- Pulsar
- Kinesis

Then sink into:
- ClickHouse
- BigQuery
- Elasticsearch
- Cassandra
- Snowflake
- Druid

This becomes your durable execution history.

---

# Why this is superior

Because these systems are BUILT for:
- high cardinality
- append-only events
- long retention
- querying by run_id
- filtering
- aggregations
- auditability

Prometheus is not.

---

# Then Prometheus only stores aggregates

Example:

```text
etl_rows_processed_total{dag="customer_etl"}
etl_run_failures_total{dag="customer_etl"}
```

No run_id.

Tiny cardinality.

Fast dashboards.

Cheap queries.

---

# This is how large-scale systems do it

Very common architecture:

| Concern | Storage |
|---|---|
| Infra metrics | Prometheus |
| Logs | Loki / Elasticsearch |
| Execution history | ClickHouse / BigQuery |
| Events | Kafka |
| Traces | Tempo / Jaeger |

Different tools for different access patterns.

---

# If you MUST keep run_id in Prometheus

Sometimes people still do it temporarily.

Then:

## Keep VERY SHORT retention

Maybe:
- few hours
- 1 day

---

## Use remote write

Ship old metrics elsewhere.

---

## Aggressively sweep Pushgateway

Mandatory.

---

## Expect high resource usage

Because this is fundamentally high-cardinality telemetry.

---

# Best practical recommendation for YOU

Based on your wording:

> “I can’t afford rows processed per run_id lost”

This sounds like:
- audit
- reconciliation
- correctness-critical metrics

That should NEVER depend on Prometheus.

Instead:

## Recommended architecture

Airflow task:
- writes authoritative execution record to DB/event stream
- emits lightweight aggregate metrics to Prometheus

Example:

## Durable store

```json
{
  "run_id": "abc",
  "rows_processed": 120391,
  "rows_failed": 33,
  "status": "success"
}
```

Stored in:
- Kafka + ClickHouse
OR
- Cassandra
OR
- Postgres
OR
- Elasticsearch

---

## Prometheus metrics

```text
rows_processed_total{dag="customer_etl"}
dag_success_total
dag_duration_seconds
```

No run_id.

---

# If you want near-perfect architecture

For Airflow batch workloads:

## My recommendation

### Operational metrics
Use:
- Prometheus
- StatsD exporter

For:
- task counts
- durations
- throughput
- failures

---

### Per-run durable history
Use:
- Kafka
- ClickHouse

This combo is EXTREMELY good for:
- batch observability
- analytical queries
- high cardinality
- cheap storage
- fast aggregations

Very popular modern design.

---

# One final important thing

You were correct to feel something was “off” in the original argument.

Because they were trying to force:
- observability metrics
to behave like
- durable execution history.

Those are different workloads.

And once you separate them, the whole confusion disappears.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)