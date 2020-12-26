Microsoft ApplicationInsight has a certain limitation which affects logging all information included in Eveneum and CosmosDB exceptions. 

ApplicationInsights logs only `Message` and `StackTrace` properties of any exception raised. It disregards any additional, custom properties and `Data` dictionary. Since Eveneum and CosmosDB exceptions contain additional properties (`StreamId`, `RequestCharge`, etc.) they will not be captured by ApplicationInsights by default.

The solution is to use an `Eveneum.ApplicationInsights` nuget package that contains custom telemetry initializers that will enrich exception logs in ApplicationInsights with additional data.

The package contains two telemetry initializers:
- `EveneumTelemetryInitializer` - enriches logs for `EveneumException` and derived exceptions
- `CosmosTelemetryInitializer` - enriches logs for `CosmosException`, thrown by Azure Cosmos DB SDK

You can use any one initializer on its own, or both at the same time. `CosmosTelemetryInitializer` will process all instances of `CosmosException`, even the ones that are not thrown within Eveneum `EventStore` - this includes exception throw when using Azure Cosmos DB SDK directly.

# Eveneum Telemetry Initializer #

## Installation ##

After adding a reference to [Eveneum.ApplicationInsights](https://www.nuget.org/packages/Eveneum.ApplicationInsights/) nuget package you need to add `EveneumTelemetryInitializer` to ApplicationInsights configuration. This can be achieved in two ways:

1. In `ApplicationInsights.config` file:
```
<ApplicationInsights>
  <TelemetryInitializers>
    <!-- Fully qualified type name, assembly name: -->
    <Add Type="Eveneum.ApplicationInsights.EveneumTelemetryInitializer, Eveneum.ApplicationInsights"/>
    ...
  </TelemetryInitializers>
</ApplicationInsights>
```

2. In code:
```
// .Net Framework
protected void Application_Start()
{
    TelemetryConfiguration.Active.TelemetryInitializers.Add(
        new Eveneum.ApplicationInsights.EveneumTelemetryInitializer());
}

// .Net Core
public void ConfigureServices(IServiceCollection services)
{
    services.AddSingleton<ITelemetryInitializer, Eveneum.ApplicationInsights.EveneumTelemetryInitializer>();
}
```

## Additional Properties ##

Below is the list of additional properties logged for each type of exception raised by Eveneum.

### JsonDeserializationException ###
- `Type` - target type that the json should be deserialized to
- `Json` - json payload that is being deserialized

### OptimisticConcurrencyException ###
- `StreamId` - id of the stream
- `RequestCharge` - request charge incured prior to the exception being thrown
- `ExpectedVersion` - version of the stream when loaded from event store
- `ActualVersion` - current version of the stream in event store

### StreamAlreadyExistsException  ###
- `StreamId` - id of the stream
- `RequestCharge` - request charge incured prior to the exception being thrown

### StreamDeletedException  ###
- `StreamId` - id of the stream
- `RequestCharge` - request charge incured prior to the exception being thrown

### StreamDeserializationException ###
- `StreamId` - id of the stream
- `RequestCharge` - request charge incured prior to the exception being thrown
- `Type` - type that failed to deserialize

### StreamNotFoundException ###
- `StreamId` - id of the stream
- `RequestCharge` - request charge incured prior to the exception being thrown

### TypeNotFoundException ###
- `Type` - type that failed to deserialize as it's not present in the current AppDomain

### WriteException ###
- `StreamId` - id of the stream
- `RequestCharge` - request charge incured prior to the exception being thrown
- `StatusCode` - status code returned by Cosmos DB

# Cosmos Telemetry Initializer #

## Installation ##

After adding a reference to [Eveneum.ApplicationInsights](https://www.nuget.org/packages/Eveneum.ApplicationInsights/) nuget package you need to add `CosmosTelemetryInitializer` to ApplicationInsights configuration. This can be achieved in two ways:

1. In `ApplicationInsights.config` file:
```
<ApplicationInsights>
  <TelemetryInitializers>
    <!-- Fully qualified type name, assembly name: -->
    <Add Type="Eveneum.ApplicationInsights.CosmosTelemetryInitializer, Eveneum.ApplicationInsights"/>
    ...
  </TelemetryInitializers>
</ApplicationInsights>
```

2. In code:
```
// .Net Framework
protected void Application_Start()
{
    TelemetryConfiguration.Active.TelemetryInitializers.Add(
        new Eveneum.ApplicationInsights.CosmosTelemetryInitializer());
}

// .Net Core
public void ConfigureServices(IServiceCollection services)
{
    services.AddSingleton<ITelemetryInitializer, Eveneum.ApplicationInsights.CosmosTelemetryInitializer>();
}
```

## Additional Properties ##

Below is the list of additional properties logged for `CosmosException`.

- `StatusCode` - request completion status code from the Azure Cosmos DB service
- `SubStatusCode` - request completion sub status code from the Azure Cosmos DB service
- `ActivityId` - activity ID for the request from the Azure Cosmos DB service
- `RetryAfter` - retry after time - this tells how long a request should wait before doing a retry
- `ResponseBody` - the body of the cosmos response message as a string
- `RequestCharge` - request charge for this request from the Azure Cosmos DB service
- `ClientElapsedTime` - end to end elapsed time of the request
- `Session` - session token for the current response
- `ETag` - entity tag associated with the resource from the Azure Cosmos DB service
- `ContinuationToken` - continuation token in the current response
- `Location` - location for the current content in the response
