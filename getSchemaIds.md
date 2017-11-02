#### API

```csharp
public HashSet<String> getSchemaIds()
```

#### Description

Return a `Set` of all schema identifiers.

#### Examples

```csharp
TNMStagingCSharp.Src.Staging.Staging staging = TNMStagingCSharp.Src.Staging.Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

Assert.AreEqual(153, staging.getSchemaIds().Count);
Assert.IsTrue(staging.getSchemaIds().Contains("urethra"));
```