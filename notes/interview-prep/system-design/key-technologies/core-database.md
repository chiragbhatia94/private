# Core Database

Default choice Postgres. As it supports ACID and can help avoid unnecessary pitfalls.

Dont compare SQL & NoSQL databases, its a trap. Both SQL & NoSQL can work well for relational data & can scale well. If you are asked to compare, focus on the differences in the databases you are familiar with. 

## SQL

- Supports Joins
- Indexes for faster lookups, Hash Table for pointed lookup, B trees for range lookups
- Transactions

## NoSQL

NoSQL is a strong candidate where:

- Flexible data model
- Scalability
- Handling big data & realtime web apps

Things to remember:

- Data Models: NoSQL databases have columnar, key-value stores, document stores, graph, etc. Many diff types.
- Consistency Mode: Strong to eventual, all are possible
- Indexing
- Scalability