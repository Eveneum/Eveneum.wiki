Eveneum is a library that implements the functionality of an event store using Azure Cosmos DB as persistence store.

Eveneum is _not_ a framework and it doesn't impact your existing code in any way. There is no base class to derive your events from and no attributes to annotate your classes.  
It means that it will be straightforward for you to replace Eveneum with a different Event Store in the future, should you wish so.

Each event, snapshot and stream header itself can be enriched with your custom metadata, which can be queried against in Cosmos DB directly.

Events / metadata are serialized using Newtonsoft.Json and the serialization can be controlled by providing a custom serializer (`EventStore` constructor) or annotating your classes with Json.NET attributes. As Cosmos DB SDK has removed dependency on Json.NET, and with new Json serializer being introduced in .NET Core, it may be considered to provide extensibility with regards to serializer being used.

Eveneum supports both soft (for Change Feed compatibility) and hard deletes.

## Functionality

Currently Eveneum provides the following functionality:

1. Writing to a stream,
1. Creating a snapshot as of a certain version of a stream,
1. Deleting snapshots older than of a certain version,
1. Reading a stream, by returning the latest snapshot and remaining events,
1. Reading a stream as of a certain version,
1. Reading a stream from a certain version, 
1. Reading a stream ignoring any snapshots,
1. Deleting a whole stream, including all snapshots,
1. Loading all events stored,
1. Loading all events matching a certain query.
1. Loading all stream headers matching a certain query

_Please create a new issue if you require other functionality._

Please note that the main `IEventStore` interface is just a composition of smaller, more specialized interfaces:

 - `IReadStream`, 
 - `IWriteToStream`, 
 - `IDeleteStream`, 
 - `IManageSnapshots`
 
You are encouraged to take a dependency on the specialized interfaces in your code, as this may limit the impact of any future refactorings and make mocking / stubbing easier. 