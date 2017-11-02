#### API

```csharp
public HashSet<String> getInvolvedSchemas(String tableId)
```

#### Description

Return a `Set` of schema identifiers which a table is used in.

A schema can use a table in the following places:

- schema selection
- input validation
- an an inclusion/exclusion for a mapping
- the table path of a mapping

#### Examples

```csharp
TNMStagingCSharp.Src.Staging.Staging staging = TNMStagingCSharp.Src.Staging.Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

// get all schemas which use the table "ssf1_jpd"
HashSet<String> schemas = staging.getInvolvedSchemas("ssf1_jpd");

Assert.AreEqual(3, schemas.Count);
Assert.IsTrue(schemas.Contains("kidney_renal_pelvis"));
Assert.IsTrue(schemas.Contains("bladder"));
Assert.IsTrue(schemas.Contains("urethra"));
```