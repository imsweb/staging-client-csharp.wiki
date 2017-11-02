#### API

```csharp
public StagingSchema getSchema(String id)
```

#### Description

Get a `StagingSchema` based on schema identifier.

#### Examples

```csharp
TNMStagingCSharp.Src.Staging.Staging staging = TNMStagingCSharp.Src.Staging.Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

Assert.IsNull(_STAGING.getSchema("bad_schema_name"));
Assert.IsNotNull(_STAGING.getSchema("brain"));
Assert.AreEqual(143, _STAGING.getSchema("brain").getSchemaNum());
```