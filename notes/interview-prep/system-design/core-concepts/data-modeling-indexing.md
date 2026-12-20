# Data Modeling & Indexing

This is important, keep your query patterns in mind. Usually stick to Postgres unless you need flexible schemas or need to scale horizontally without complex joins.

Go with normalized data & only denormalize only if the need still persists and cannot be met.  

For NoSQL DBs its important to identify the right partitioning and clustering keys. 

Database Indexing goes hand in hand to make reads faster. Right indexing is important, and too much indexing will hamper write performance.

Special databases:

- PostGIS for geospatial data.
- Elasticsearch: For extreme searches like full text search, via CDC.