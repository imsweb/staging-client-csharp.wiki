#### API

```csharp
public bool isValidHistology(String histology)
```

#### Description

Return true if the passed code is a valid histology.

#### Examples

```csharp
TNMStagingCSharp.Src.Staging.Staging staging = TNMStagingCSharp.Src.Staging.Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

// invalid histologies
Assert.IsFalse(staging.isValidHistology(null));
Assert.IsFalse(staging.isValidHistology(""));
Assert.IsFalse(staging.isValidHistology("810"));
Assert.IsFalse(staging.isValidHistology("8176"));

// valid histologies
Assert.IsTrue(staging.isValidHistology("8000"));
Assert.IsTrue(staging.isValidHistology("8201"));
```