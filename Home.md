**Eveneum is a simple, developer-friendly Event Store with snapshots, backed by Azure Cosmos DB.**

```
var database = "Eveneum";
var collection = "Events";

var client = new CosmosClient("connection-string");
var databaseResponse = await client.CreateDatabaseIfNotExistsAsync(database);
var containerResponse = await databaseResponse.Database
    .CreateContainerIfNotExistsAsync(new ContainerProperties(collection, "/StreamId"));

IEventStore eventStore = new EventStore(client, database, collection);
await eventStore.Initialize();

var streamId = Guid.NewGuid().ToString();
EventData[] events = GetEventsToWrite();
await eventStore.WriteToStream(streamId, events);
await eventStore.CreateSnapshot(streamId, 7, GetSnapshotForVersion(7));

var stream = await eventStore.ReadStream(streamId);
```
Check [Quick Start](https://github.com/Eveneum/Eveneum/wiki/Quick-Start) for more info.

## Project Goals

The aim of the project is to provide a straightforward implementation of Event Store by utilising the features of Azure Cosmos DB.  
The library benefits from automatic indexing, replication and scalability offered by Cosmos DB. 

 - Ability to store and read stream of events in a single method call. The library will handle retries and batching,
 - Ability to store and read snapshots, including support for reading a snapshot and only consecutive events,
 - Ability to customize the schema of documents stored in Cosmos DB to allow for rich querying capabilities,
 - Built-in optimistic concurrency checks,
 - "Cosmos DB Change Feed"-friendly design to enable building independent projections using Change Feed.

## Major versions

### 7.x (currently in preview)

Introduces support for System.Text.Json serializer. Newtonsoft Json.NET has been extracted to a separate nuget package (Eveneum.NewtonsoftJson).
There are breaking changes to the initialization of EventStore:

```
IEventStore eventStore = new EventStore(client, database, collection);
```
is replaced by

```
// System Text Json
var persistence = new Eveneum.Persistence.CosmosPersistence<Eveneum.Documents.EveneumDocument>(client, database, collection);
IEventStore eventStore = new EventStore(persistence, options);

// Newtonsoft Json.Net
var persistence = new Eveneum.Persistence.CosmosPersistence<Eveneum.NewtonsoftJson.Documents.NewtonsoftJsonEveneumDocument>(client, database, collection);
IEventStore eventStore = new EventStore(persistence, options);
```

There is no need to migrate existing data, and it is possible to switch from Json.NET to STJ serialization transparently by defining correct serialization options.

Please report any issues / comments under this ticket: https://github.com/Eveneum/Eveneum/issues/34

### 4.x, 5.x, 6.x

Current major version of Eveneum is 6.x. It uses **Cosmos DB SDK 3.35.4** and supports transactional writes. This version is actively worked on and should be a default choice for new projects. 

### 2.x, 3.x

Those major versions use **Cosmos DB SDK 3.1.1**. Please consider upgrading to 4.x as there are no breaking changes in API.
 
The support for non-partitioned collections in Cosmos DB has been removed in version 2.x, as the non-partitioned collections are being retired from Cosmos DB. If you need to support non-partition collections, please use version 1.x.

### 1.x

This version uses **Cosmos DB SDK 2.x** and supports both partitioned and non-partitioned collections. This version is *not* actively maintained with only bug-fixes being considered.