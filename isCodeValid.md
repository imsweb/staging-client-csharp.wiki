#### API

```csharp
public bool isCodeValid(String schemaId, String key, String value)
```

#### Description

Check the code validity of a single field for a specific schema.  If the schema or field do no exist, false will be returned.

#### Examples

```csharp
TNMStagingCSharp.Src.Staging.Staging staging = TNMStagingCSharp.Src.Staging.Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

// bad parameters for schema or field
Assert.IsFalse(staging.isCodeValid("bad_schema_name", "site", "C509"));
Assert.IsFalse(staging.isCodeValid("testis", "bad_field_name", "C509"));

// fields that are validated with a list of value values
Assert.IsFalse(staging.isCodeValid("urethra", "year_dx", "2145"));
Assert.IsTrue(staging.isCodeValid("urethra", "year_dx", "2004"));
Assert.IsTrue(staging.isCodeValid("urethra", "year_dx", "2015"));

// fields that are validated with a table
Assert.IsTrue(staging.isCodeValid("urethra", "extension", "050"));
Assert.IsFalse(staging.isCodeValid("urethra", "extension", "025"));
Assert.IsTrue(staging.isCodeValid("urethra", "ssf1", "020"));
Assert.IsFalse(staging.isCodeValid("urethra", "ssf1", "030"));
```