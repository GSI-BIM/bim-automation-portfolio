# Model QA/QC — Parameter validation

> Independent demonstration with synthetic data. This is an illustrative C# rules example, not a compiled Revit add-in or a test inside Revit.

## Problem

A federated model can contain elements that look correct in 3D but lack required information. Before issuing models, the BIM team needs a repeatable way to identify incomplete data and provide a clear list of issues to the relevant discipline teams.

## Approach

Remove Revit-specific dependencies from the validation rules. Use a read-only adapter to collect the element ID, category and agreed parameter values from the source model, then validate the records independently. In a production integration, resolve shared parameters by their verified GUIDs, respect cancellation, and report inaccessible elements separately from validation failures.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

record ModelRecord(int Id, string Category, string? System, string? AssetCode);
record Finding(int ElementId, string Category, string Field);

static class ModelQa
{
    public static IEnumerable<Finding> Validate(ModelRecord item)
    {
        if (string.IsNullOrWhiteSpace(item.System))
            yield return new Finding(item.Id, item.Category, "System");
        if (string.IsNullOrWhiteSpace(item.AssetCode))
            yield return new Finding(item.Id, item.Category, "AssetCode");
    }

    public static void Main()
    {
        ModelRecord[] records = {
            new(1001, "Duct", "Supply Air", "SA-01"),
            new(1002, "Pipe", "", "CW-02"),
            new(1003, "Equipment", "Heating", null),
            new(1004, "Duct", "Extract Air", "EA-04")
        };

        var findings = records.SelectMany(Validate).ToArray();
        var failed = findings.Select(x => x.ElementId).Distinct().Count();
        Console.WriteLine($"Inspected: {records.Length}; Passed: {records.Length - failed}; Failed: {failed}; Issues: {findings.Length}");
        foreach (var issue in findings)
            Console.WriteLine($"{issue.ElementId} | {issue.Category} | Missing {issue.Field}");
    }
}
```

## Expected result

| Element ID | Category | Finding |
|---|---|---|
| 1002 | Pipe | Missing System |
| 1003 | Equipment | Missing AssetCode |

**4 inspected · 2 passed · 2 failed · 2 findings.**

## Integration notes

- Validate parameter identity, binding and data type against the project standard rather than relying on an editable display name.
- Separate data extraction from business rules and reporting. Read-only review does not change the source model.
- Report skipped, inaccessible or failed elements separately. Provide progress, cancellation and a clear handoff to the model owner.
- Confirm the actual Revit build, runtime and model scope before claiming compatibility or production readiness.

No employer source code, client models or confidential project information is included.
