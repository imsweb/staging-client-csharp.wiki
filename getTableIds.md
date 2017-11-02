#### API

```csharp
public HashSet<String> getTableIds()
```

#### Description

Return a `Set` of all table identifiers.

#### Examples

```csharp
TNMStagingCSharp.Src.Staging.Staging staging = TNMStagingCSharp.Src.Staging.Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

Assert.IsTrue(staging.getTableIds().Count > 0);
Assert.IsTrue(staging.getTableIds().Contains("extension_bdi"));
```