#### API

```csharp
public bool isValidSite(String site)
```

#### Description

Return true if the passed code is a valid primary site.

#### Examples

```csharp
TNMStagingCSharp.Src.Staging.Staging staging = TNMStagingCSharp.Src.Staging.Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

// invalid sites
Assert.IsFalse(staging.isValidSite(null));
Assert.IsFalse(staging.isValidSite(""));
Assert.IsFalse(staging.isValidSite("C21"));
Assert.IsFalse(staging.isValidSite("C115"));

// valid site
Assert.IsTrue(staging.isValidSite("C509"));
```