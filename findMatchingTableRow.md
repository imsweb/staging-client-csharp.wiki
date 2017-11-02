#### API

```csharp
public int findMatchingTableRow(String tableId, String key, String value)
public int findMatchingTableRow(String tableId, Dictionary<String, String> context)
```

#### Description

For a given table, return the index of the row that matches the supplied input.  If there was no match found, -1 is returned.  There are two versions of the this API.  The first takes a single key/value combination while the second accepts a context which contains one or more key/values.  

#### Examples

```csharp
TNMStagingCSharp.Src.Staging.Staging staging = TNMStagingCSharp.Src.Staging.Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

// test looking for a row that does not exist
Assert.IsNull(staging.findMatchingTableRow("size_apa", "size", "996"));

// test by passing in a single key/value
Assert.AreEqual(0, staging.findMatchingTableRow("size_apa", "size", "000"));
Assert.AreEqual(1, staging.findMatchingTableRow("size_apa", "size", "055"));
Assert.AreEqual(1, staging.findMatchingTableRow("size_apa", "size", "988"));
Assert.AreEqual(2, staging.findMatchingTableRow("size_apa", "size", "989"));
Assert.AreEqual(9, staging.findMatchingTableRow("size_apa", "size", "999"));

// test by passing in a context
Dictionary<String, String> context = new Dictionary<String, String>();
context["size"] = "992";
Assert.AreEqual(5, staging.findMatchingTableRow("size_apa", context));

// test matching a table that has multiple inputs
context = new Dictionary<String, String>();
context["t"] = "RE";
context["n"] = "U";
context["m"] = "U";
Assert.AreEqual(167, staging.findMatchingTableRow("summary_stage_rpa", context));
```
