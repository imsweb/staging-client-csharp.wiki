#### API

```csharp
public StagingTable getTable(String id)
```

#### Description

Get a `StagingTable` based on table identifier.

#### Examples

```csharp
TNMStagingCSharp.Src.Staging.Staging staging = TNMStagingCSharp.Src.Staging.Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

Assert.IsNotNull(staging.getTable("extension_bdi"));
Assert.AreEqual("Extension", staging.getTable("extension_bdi").getName());
```