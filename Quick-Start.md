## Prerequisites

You need Azure Cosmos DB to use the libarary.

If you want to try Cosmos DB out without spending any money, you can install a free local emulator.
You can download the latest version of the emulator from [Microsoft Download Center](https://aka.ms/cosmosdb-emulator). 

Please follow steps from this [Microsoft Documentation article](https://docs.microsoft.com/en-us/azure/cosmos-db/local-emulator#installation) to install it.

## Installation

Use your favourite package manager to install **Eveneum** [NuGet package](https://www.nuget.org/packages/Eveneum/).
The current major version targets *.NET Standard 2.0*.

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

## Options

`EventStore` constructor accepts additional options defined in `EventStoreOptions` class:

```
public class EventStoreOptions
{
    public DeleteMode DeleteMode { get; set; } = DeleteMode.SoftDelete;
    public byte BatchSize { get; set; } = 100;
    public JsonSerializer JsonSerializer { get; set; } = JsonSerializer.CreateDefault();
    public ITypeProvider TypeProvider { get; set; } = new PlatformTypeProvider();
    public bool IgnoreMissingTypes { get; set; } = false;
    public TimeSpan StreamTimeToLiveAfterDelete { get; set; } = TimeSpan.FromHours(24);
}
```

#### Delete Mode

The default `SoftDelete` mode will only set `Deleted` property on each document to `true` without actually deleting the document. This allows you to 'undelete' the documents manually and process them in Change Feed.

`TtlDelete` will soft-delete each document document just like the `SoftDelete` mode would, but will also set the TTL property on each document to the value of `StreamTimeToLiveAfterDelete` from options. Cosmos DB will than physically delete the documents after time to live expires.

`HardDelete` mode will physically delete each document.

#### Batch Size

Cosmos DB transactional batch feature has a limit of 100 operations in each batch. It is suggested to leave the batch size at this maximum value. The only reason to lower it may be to avoid 'Request too large' errors when storing many large events. 

#### JSON Serializer

You can customize the way body and metadata is serialized by providing own `JsonSerializer` instance that is configured according to your needs. 

#### Type Provider

See [Serialization](https://github.com/Eveneum/Eveneum/wiki/Serialization#custom-type-providers) page for details about custom type providers.

#### Ignore Missing Types

See [Serialization](https://github.com/Eveneum/Eveneum/wiki/Serialization#ignoring-missing-types) page for details about handling deserialization errros.