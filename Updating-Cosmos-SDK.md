Eveneum is upgraded fairly regularly when there are changes made to Cosmos DB SDK, taking into account a [minimum recommended version](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/sdk-dotnet-v3#recommended-version).

However, not every release of Cosmos SDK NuGet package will be mirrored by an Eveneum release.
Also, you might want to use a pre-release Cosmos SDK package in your project.

If you want to use a newer minor version of Cosmos SDK, you can install SDK package directly in the projects that reference Eveneum. Evenuem assumes Microsoft follows SemVer conventions and supports working with newer minor versions, but won't support a newer major version, as it contains breaking changes. When Microsoft releases a newer major version of SDK, a corresponding Eveneum version will be provided.