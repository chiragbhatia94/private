# Proximity-Based Services

Key is to create geospacial indexing, postgres:

- Postgres with PostGSI extension
- Elasticsearch with Geo Indexing
- Redis’s Geospacial Datatypes (not good)

Note:

While geospatial indexes are great, they're only really necessary when you need to index hundreds of thousands or millions of items. If you need to search through a map of 1,000 items, you're better off scanning all of the items than the overhead of a purpose-built index or service.