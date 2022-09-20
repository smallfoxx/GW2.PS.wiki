Module: [[GW2.PS.API]]

Retrieve the current lowest Sell price (unit_price) and highest Buy price (unit_price) of an item, as well as the quantity of all items of each.

# Syntax

```powershell
Get-GW2CommercePrice
    [<CommonGW2Parameters>]
    [<CommonParameters>]
```

# Examples

## Example 1: Get the current buy and sell price for [Antique Summoning Stone](https://wiki.guildwars2.com/wiki/Antique_Summoning_Stone).

```powershell
PS> Get-GW2CommercePrice -ID 96978

   id whitelisted buys                                sells
   -- ----------- ----                                -----
96978       False @{quantity=24892; unit_price=57512} @{quantity=8579; unit_price=58013}
```

# Related Links

* [[Get-GW2CommerceListing]]
