#### API

```csharp
public HashSet<String> getOutputs(StagingSchema schema)
public HashSet<String> getOutputs(StagingSchema schema, Dictionary<String, String> context)
````

#### Description

Examine all tables involved in a schema and return a Set of output keys that could be created when staging. As each mapping is examined, any mapped inputs are taken into effect. The outputs from each mapping will only be included if it passes the inclusion/exclusion criteria based on the context.

A common use-case for this API is to determine which staging outputs will be produced based on schema selection. For example, in CS, certain histology ranges will produce only summary stage.

There are multiple versions of the API, however the two commonly used operate on a single schema and optionally supply a context to use for evaluation.

#### Examples

```csharp
TNMStagingCSharp.Src.Staging.Staging staging = TNMStagingCSharp.Src.Staging.Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

// get outputs without context
HashSet<String> outputs = staging.getOutputs(schema);

Assert.AreEqual(41, outputs.Count);
Assert.IsTrue(outputs.Contains("ss77"));
```