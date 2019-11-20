Eveneum uses Json.NET to serialize events, snapshots and metadata as JSON. The data is stored in Cosmos DB as fully fledged JSON and not as encoded string. This allows for full indexing and querying capabilities of Cosmos DB to be utilized. 

If you want to customize how the serialization is performed, you can pass a `JsonSerializer` instance to `EventStore` constructor. If not custmized, Eveneum creates a serializer using `JsonSerializer.CreateDefault()`, which will use any global settings you might have already defined.

### Header

![Header document in Cosmos DB](images/optimistic-concurrency/header.png)

Header `Body` property (line 9) contains serialized header metadata. You can use Cosmos DB SQL to easily query using the serialized metadata. For example:  

`SELECT * FROM c WHERE CONTAINS(c.Body.Nested.Content, "caron")`

### Event

![Event document in Cosmos DB](images/optimistic-concurrency/event.png)

Event `Body` property (line 9) contains serialized event data. You can query the serialized content in exactly the same way as for Header:

`SELECT * FROM c WHERE c.Body.Version <= 10`

### Custom Type Providers

Version 2.4.0 introduced support for custom type providers. By default, `MetadataType` and `BodyType` properties will contain the Assembly Qualified Name (full type name and assembly name) of the object in corresponding `Metadata` and `Body` properties. This approach assumes that all seralized types will be kept in your source code untacked and will be available during deserialization. 

In order to support easy refactorings (for example, changing event class namespace) you can define a custom provider that will be used by Eveneum to obtain custom identifiers for each type. Implement the following interface:

```
namespace Eveneum.Serialization
{
    public interface ITypeProvider
    {
        string GetIdentifierForType(Type type);
        Type GetTypeForIdentifier(string identifier);
    }
}
```

and provide an instance in `EventStoreOptions`:

```
var options = new EventStoreOptions
{
    TypeProvider = new MyCustomTypeProvider()
};

IEventStore eventStore = new EventStore(cosmosClient, database, collection, options);

```

### Document Serializer

Version 3.3.0 introduced `EveneumDocumentSerializer` and exposed `EveneumDocument`. This allows you to easily deserialize documents stored by Eveneum when using CosmosDB Change Feed or when querying manually.

### Ignoring Missing Types

Version 4.1.0 added support for ignoring missing types during deserialization. This may be useful during development when switching between branches that introduce new events. When `EventStoreOptions.IgnoreMissingTypes` is set to true, document serializer won't throw `TypeNotFoundException` and set the related property to `null` instead. 

`IgnoreMissingTypes` is set to `false` by default. It is discouraged to set it to `true` in production environment.