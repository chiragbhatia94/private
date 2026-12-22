# Data Engineering 101

## Data Engineering Lifecycle

![1797834269202.png](../../assets/1797834269202.png)

## Generation

Data from app is stored in a OLTP (Online Transaction Processing) database. Never run business queries on OLTP. Because data is stored here one row at a time, without thousands of rows a second.

![1797834522067.png](../../assets/1797834522067.png)

For Analytics, OLAP (Online Analytical Processing) databases are used.
![1797834500370.png](../../assets/1797834500370.png)

OLTP databases like Postgres, MySQL etc stores full rows together.
OLAP databases store in columanar fasion & hence running analytical queries are fast & efficient.

![1797834639926.png](../../assets/1797834639926.png)

![1797834704715.png](../../assets/1797834704715.png)

Running Analytics on the app database will slow down the real customers, while the analytical query is executing:
![1797834774556.png](../../assets/1797834774556.png)

## Storage

Copy the data from the app database to an OLAP database for business questions. How we store matters a lot, if we store in the format of csv or json, it will be larger in size & difficult to process.

Popular Formats:
* Row based:
  * CSV
  * JSON
  * Avro: Row based but binary, where schema is stored along side the data. Popular for streaming
* Columnar:
  * Parquet: good at compression due to similarity of data within a column, it also stores basic metrics of each chunk of data within a column, to speed up agregations or avoid reading them when not needed. 

Paritioning is a very imp, usually date based. Usually parquet with date based paritioning is the default choice. 

![1797834858369.png](../../assets/1797834858369.png)

### Data warehouse
Split storage from compute, this avoids resource contention and compute is only used when needed. Data is usually stored in cost effective cloud storage. 

![1797835389692.png](../../assets/1797835389692.png)

![1797835450226.png](../../assets/1797835450226.png)

### MPP
Aka massively parallel processing

![1797835573256.png](../../assets/1797835573256.png)

### Data Lake

Data lake is just a object storage that has data from anything and everything. The format of data could be anything ranging from json, csv, jpg, parquet, txt, etc. But if there is no structure to the way data is stored, sooner than later, the data will not be of any use, this is known as Data Swamp.

![1797835662845.png](../../assets/1797835662845.png)

![1797835700684.png](../../assets/1797835700684.png)

To avoid data swamp, data lake needs rules from day one.

![1797835864224.png](../../assets/1797835864224.png)

### Lakehouse

Data cleanup in a warehouse is easy, just a single query with the right filter and done. But in a lake, the data could be in thousands of files, and cleaning will need massive jobs that rewrite the parquets. Hence we have metadata tables over datalake aka Lakehouse.

![1797836109533.png](../../assets/1797836109533.png)

Here update is done by creating new parquets and swapping in a single step, so readers see either old version or new. Never an inconsistent state, i.e. ACID transactions on files, note, as old files are not removed, it also gives us time travel & schema evaluation.
![1797836154674.png](../../assets/1797836154674.png)

![1797836323972.png](../../assets/1797836323972.png)

## Ingestion
We should ask how stale can the data be, at times its needed almost in realtime, there you need streaming, while if its okay if you get some delay, then batching, the frequence of batching can be adjusted accordingly. 

Note: streaming is costly & diff, while batching is cheap & easy. Pick the right solution at the right time.

![1797836569196.png](../../assets/1797836569196.png)

### How to copy the data?

#### Copy data from owned sources
* Full Load: Slower as the data grows & also puts pressure on app database
* Incremental Load: Might need handling for deletes and also needs updated_at to be always updated.
* Change Data Capture: uses a WAL via kafka etc to recreate the snapshot one event at a time.
![1797836870497.png](../../assets/1797836870497.png)

#### Copy data from sources not owned by you
![1797836951595.png](../../assets/1797836951595.png)

### Do not send saperate events for every team

![1797837059882.png](../../assets/1797837059882.png)
![1797837154685.png](../../assets/1797837154685.png)

## Transformation
ETL vs ELT
![1797837214925.png](../../assets/1797837214925.png)

![1797837309534.png](../../assets/1797837309534.png)

![1797837381141.png](../../assets/1797837381141.png)

### Data Modeling
If we copy the data as is from app database, we might need to perform complex joins between 10s of tables. Hence we should model the data in such a way that querying is easy. Use star method, described below, where there is a fact table that has events and each dimension has its own table that describes them, so queries are straight forward joins.


![1797837611518.png](../../assets/1797837611518.png)

Also deciding the granularity of data is is also important, usually called as grain.

![1797837770447.png](../../assets/1797837770447.png)

#### Slowly Changing Dimensions

![1797837864134.png](../../assets/1797837864134.png)

### Parallelization with Spark

Spark splits the data in partitions and provide a couple of partitions to each executor to process, but if in case the data that is provided to executor doesnt match the query pattern, then it needs to be shuffled this is known as shuffling, and its the most expensive operation, hence watch out for shuffling.

![1797837969776.png](../../assets/1797837969776.png)

### Trasformation in Layers
* The Medallion Architecture: ![1797838409542.png](../../assets/1797838409542.png)

* Transformations as code
![1797838517381.png](../../assets/1797838517381.png)

![1797838560747.png](../../assets/1797838560747.png)

## Serving
Data is only useful when someone reads it. Following are the main ways:
* Analytics: dashboards for business
* Machine Learning: learning from data to draw insights
* Reverse ETL: use data learned from the above two to create campaigns and offers etc to achieve business KPIs.

![1797838859042.png](../../assets/1797838859042.png)
![1797838914353.png](../../assets/1797838914353.png)
![1797838951374.png](../../assets/1797838951374.png)
![1797838991078.png](../../assets/1797838991078.png)


## Undercurrents
### Orchestration
define pipeline as a dag
![1797839081994.png](../../assets/1797839081994.png)
![1797839121474.png](../../assets/1797839121474.png)
Note: tasks should be idempotent i.e. same input -> same output. No matter how many times its retired.

![1797839251535.png](../../assets/1797839251535.png)

![1797839284609.png](../../assets/1797839284609.png)

### DataOps
Most data pipelines fail for some or other reason 

![1797839391287.png](../../assets/1797839391287.png)

Catch failures early

![1797839439731.png](../../assets/1797839439731.png)

![1797839480845.png](../../assets/1797839480845.png)

### Data Goverance:
Data Management & Security

* What data do we have?
* Where does it come from and go?
* Who can see it?

Useful Tools:
* Unity Catalog
* Snowflake
* BigQuery

![1797839586091.png](../../assets/1797839586091.png)
![1797839612369.png](../../assets/1797839612369.png)
![1797839661029.png](../../assets/1797839661029.png)

## E2E of Data Engineering

![1797839831859.png](../../assets/1797839831859.png)