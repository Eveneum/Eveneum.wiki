### Optimistic Concurrency

Eveneum supports optimistic concurrency using Header version and internally utilising Cosmos DB eTag.

Methods that mutate the stream take `expectedVersion` as a parameter and will throw `OptimisticConcurrencyException` if the current version of the stream does not match it.

Let's look at the following example:

1. A stream **S** is created with 10 events. The Header has version **10**,
2. Process **P1** reads the stream and loads 10 events,
3. Process **P2** reads the stream and loads 10 events,
4. Process **P3** reads the stream and loads 10 events,
5. Process **P3** appends 5 events to the stream **S** - stream version is now **15** but neither process **P1** nor **P2** is aware of it,
6. Process **P2** tries to append 3 events to stream **S** passing expected version **10** - an `OptimisticConcurrencyException` will be thrown as the current version is **15**,
7. Process **P1** tries to delete stream **S** passing expected version **10** - an `OptimisticConcurrencyException` will be thrown as the current version is **15**.

### What should I do when `OptimisticConcurrencyException` is thrown?

The answer depends entirely on your application requirements.

Consider a concurrency violation when you try to delete a stream: some other process has appended new events to the stream. Is the delete action still valid? Should the user be informed that the stream they are trying to delete has just been modified? - they might change their mind now.

Let's also consider a concurrency violaton during stream appending: is it still valid to append new events? With event sourcing you can actually make an informed decision - you can read the stream with newly appended events and inspect them. Often events that were written by the other process and events that you are trying to append are independent. A concrete example would consist of appending `MobilePhoneProvided` and `PreferedDeliveryAddressSet` events to a `Customer` stream. The fact that other process provided a phone number doesn't really impact you trying to set a prefered delivery address. In such case you can retry the write attempt passing updated `expectedVersion`.

### Document eTags

Cosmos DB generates an eTag for each document it stores. eTag is a timestamp that indicates a revision of the document. 

Before each write / delete action is performed, Eveneum reads the current revision of the stream Header document. The Header `version` is compared to the `expectedVersion` provided by the caller. If the versions do not match than `OptimisticConcurrencyException` is thrown and the current version of the Header is reported. Otherwise, Eveneum updates the Header with either a new version or `Deleted` flag set. This update action is performed conditionally by passing an eTag obtained during the read to Cosmos DB. If the Header document hasn't been modified by a different process in the time between read and write (when versions are being compared) than the update will succeed and Eveneum will complete the acton. Otherwise, Cosmos DB will report an eTag mismatch and Eveneum will throw `OptimisticConcurrencyException` with the current version of the stream.

The above process guarantees that the stream is always modified in an expected manner.