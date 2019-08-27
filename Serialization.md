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