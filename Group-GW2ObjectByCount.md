Module: [[GW2.PS.API]]

Groups objects by a count of objects.

# Syntax

```powershell
Group-GW2ObjectByCount
    [[-InputObject] <Object[]>]
    [[-GroupSize] <int>]
    [-Unique]
    [-SkipJoin]
    [<CommonParameters>]
```

# Examples

## Example 1: Group all GW2 IDs into max request size

This example requests all the Items' IDs from the GW2 API, groups them into sets of 200, and pipes the groups back to the GW2 API for the details.

```powershell
Get-GW2Item | Group-GW2ObjectByCount -GroupSize 200 | Get-GW2Item
```

# Related Links

* [Group-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/group-object)