Module: [[GW2.PS.API]]

Retrieve a listing of all buys and sells orders.  Includes quantity at each individual price-point.

# Syntax

```powershell
Get-GW2CommerceListing
    [<CommonGW2Parameters>]
    [<CommonParameters>]
```

# Examples

## Example 1: Get the current buy and sell listings for [Antique Summoning Stone](https://wiki.guildwars2.com/wiki/Antique_Summoning_Stone).

```powershell
PS> Get-GW2CommerceListing -ID 96978 | Format-List

id    : 96978
buys  : {@{listings=1; unit_price=57512; quantity=64}, @{listings=1; unit_price=57511; quantity=30}, @{listings=2;
        unit_price=57510; quantity=60}, @{listings=1; unit_price=57509; quantity=20}…}
sells : {@{listings=2; unit_price=58013; quantity=8}, @{listings=1; unit_price=58014; quantity=4}, @{listings=1;
        unit_price=58015; quantity=3}, @{listings=2; unit_price=58016; quantity=6}…}

id    : 96978
buys  : {@{listings=1; unit_price=57513; quantity=21}, @{listings=1; unit_price=57512; quantity=60}, @{listings=1;
        unit_price=57511; quantity=30}, @{listings=2; unit_price=57510; quantity=60}…}
sells : {@{listings=1; unit_price=58012; quantity=4}, @{listings=2; unit_price=58013; quantity=8}, @{listings=1;
        unit_price=58014; quantity=4}, @{listings=1; unit_price=58015; quantity=3}…}
```

# Related Links

* [[Get-GW2CommercePrice]]
