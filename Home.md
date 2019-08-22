**Eveneum is a simple, developer-friendly Event Store with snapshots, backed by Azure Cosmos DB.**

## Project Goals

The aim of the project is to provide a straightforward implementation of Event Store by utilising the features of Azure Cosmos DB. The library will benefit from automatic indexing, replication and scalability offered by Cosmos DB. 

 - Ability to store and read stream of events in a single method call. The library will handle retries and batching,
 - Ability to store and read snapshots, including support for reading a snapshot and only consecutive events,
 - Ability to customize the schema of documents stored in Cosmos DB to allow for rich querying capabilities,
 - Built-in optimistic concurrency checks,
 - "Cosmos DB Change Feed"-friendly design to enable building independent projections using Change Feed.

## Major versions

### 2.x

Current major version of Eveneum is 2.x. It uses **Cosmos DB SDK 3.x**. This version is actively worked on and should be a default choice for new projects.
The support for non-partitioned collection in Cosmos DB has been removed from this version, as the non-partitioned collections are being retired from Cosmos DB. If you need to support non-partition collections, please use version 1.x.

### 1.x

This version uses **Cosmos DB SDK 2.x** and supports both partitioned and non-partitioned collections. This version is *not* actively maintained with only bug-fixes being considered.