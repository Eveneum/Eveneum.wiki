CosmosDB offers two indexing policies: Consistent and None. You can read more about them [here](https://docs.microsoft.com/en-us/azure/cosmos-db/index-policy).

By default CosmosDB uses Consistent policy and indexes all data stored.

This should be a good option for most cases, as it allows you to query the database yourself without any limitations. For example, as part of investigation into a bug or a support request, you might want to search for all the events that contain certain values in body or metadata. 

Eveneum requires certain internal fields to be indexed - however, you might want to exclude your payload from being indexed in order to reduce database size and time / RU/s spend during writes.

`EveneumDocument` class describes document stored in CosmosDB. See the source code [here](https://github.com/Eveneum/Eveneum/blob/master/Eveneum/Documents/EveneumDocument.cs). All properties except `Body` and `Metadata` should be included in your indexing policy. You can safely exclude both `Body` and `Metadata` as in the examples below.

You can include previously excluded paths (or sub-paths) back to the indexing policy later on without any downtime. However, depending on the size of your dataset, it may take some time (minutes / hours).

More info on excluding / including document paths is available in Microsoft [documentation](https://docs.microsoft.com/en-us/azure/cosmos-db/index-policy#include-exclude-paths).

### Excluding event body only

```
{
    "indexingMode": "consistent",
    "automatic": true,
    "includedPaths": [{
        "path": "/*"
    }],
    "excludedPaths": [{
            "path": "/\"Body\"/?"
        }
    ]
}
```

### Excluding event body and metadata


```
{
    "indexingMode": "consistent",
    "automatic": true,
    "includedPaths": [{
        "path": "/*"
    }],
    "excludedPaths": [{
            "path": "/\"Body\"/?"
        },
        {
            "path": "/\"Metadata\"/?"
        }
    ]
}
```