## Prerequisites

You need Azure Cosmos DB to use the libarary.

If you want to try Cosmos DB out without spending any money, you can install a free local emulator.
You can download the latest version of the emulator from [Microsoft Download Center](https://aka.ms/cosmosdb-emulator). 

Please follow steps from this [Microsoft Documentation article](https://docs.microsoft.com/en-us/azure/cosmos-db/local-emulator#installation) to install it.

## Installation

Use your favourite package manager to install **Eveneum** [NuGet package](https://www.nuget.org/packages/Eveneum/).
The current major version 2.x targets *.NET Standard 2.0*.

Make sure you've created Cosmos DB database and collection - Eveneum doesn't create any resources itself, leaving it to you to configure Cosmos DB as you require: you can use geo-replication, multi-region writes, database provisioned throuput. 

Eveneum will not change the throughput allocated to container it uses.

When creating Cosmos DB resource, please make sure that you:
1. Select **Core (SQL)** API when creating the database account,
2. Use **/StreamId** as partition key when creating the container.

## Usage

Create a single instance of `Eveneum.EventStore` for each container. In case of a single-tenant application you may use a single container for storing all streams. For multi-tenant scenarios I recommend you physically seperate tenant data by storing each tenant in a seperate container. You will then create a single instance of `EventStore` for each tenant. You can use a single container in multi-tenant application by ensuring stream names are globally unique - one way to achieve it is to include tenant name in stream names.

```
IEventStore eventStore = new EventStore(cosmosClient, "<database>", "<container>");
await eventStore.Initialize();
```

I suggest you use `IEventStore` interface in your application instead of referencing `EventStore` class - this will allow for easy mocking / testing. CosmosDB SDK is currently not unit-testing friendly and it is very difficult to mock `CosmosClient` and related classes.