#### API

```csharp
public HashSet<String> getInputs(StagingSchema schema)
public HashSet<String> getInputs(StagingSchema schema, Dictionary<String, String> context)
```

#### Description

Examine all tables involved in a schema and return a `Set` of input keys that could be used when staging.  As each mapping is examined, any mapped inputs are taken into effect.  In addition, the inputs from each mapping will only be included if it passes the inclusion/exclusion criteria based on the context.  Note that if an input to a table was not a supplied input (i.e. it was created as an output of a previous table) it will not be included in the list of inputs.  The inputs will also include any used in schema selection.  

The most common use-case for this API is to determine the required inputs for a schema after performing schema selection.  For example, depending on the histology range certain inputs may not be used in the staging process and therefore do not need to be supplied to the staging API.  This helps in building intelligent data-entry screens that only collect information that is actually needed.

There are multiple versions of the API, however the two commonly used operate on a single schema and optionally supply a context to use for evaluation.

#### Examples

```csharp
TNMStagingCSharp.Src.Staging.Staging staging = TNMStagingCSharp.Src.Staging.Staging.getInstance(CsDataProvider.getInstance(CsVersion.v020550));

// test without context
HashSet<String> test1 = new HashSet<String>() {"extension", "site", "extension_eval", "mets_eval", "nodes_eval", "nodes", "hist", "year_dx", 
    																					 "cs_input_version_original", "mets" };
HashSet<String> test2 = _STAGING.getInputs(_STAGING.getSchema("adnexa_uterine_other"));
Assert.IsTrue(test1.SetEquals(test2));


test1 = new HashSet<String>() {"site", "nodes_pos", "mets_eval", "nodes_eval", "ssf16", "ssf15", "ssf13", "cs_input_version_original", 
    													 "lvi", "extension", "extension_eval", "ssf1", "ssf2", "ssf3", "hist", "ssf4", "nodes", "ssf5", "year_dx", "mets" };
test2 = _STAGING.getInputs(_STAGING.getSchema("testis"));
Assert.IsTrue(test1.SetEquals(test2));


test1 = new HashSet<String>() {"site", "nodes_eval", "mets_eval", "ssf10", "cs_input_version_original", "ssf8", "extension", "extension_eval", 
    													 "ssf1", "ssf3","hist", "nodes", "year_dx", "grade", "mets" };
test2 = _STAGING.getInputs(_STAGING.getSchema("prostate"));
Assert.IsTrue(test1.SetEquals(test2));




// test with context
Dictionary<String, String> context = new Dictionary<String, String>();
context[StagingData.PRIMARY_SITE_KEY] = "C619";
context[StagingData.HISTOLOGY_KEY] = "8120";
context[StagingData.YEAR_DX_KEY] = "2004";

// for this context, neither AJCC6 or 7 should be calculated so "grade" and "ssf1" 
// should not be in the set of inputs
test1 = new HashSet<String>() {"site", "nodes_eval", "mets_eval", "ssf10", "cs_input_version_original", "ssf8", "extension", "extension_eval", "ssf3", 
    													 "hist", "nodes", "year_dx", "mets" };
test2 = staging.getInputs(staging.getSchema("prostate"), context));
Assert.IsTrue(test1.SetEquals(test2));
```