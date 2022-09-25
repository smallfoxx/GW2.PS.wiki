
Perhaps you're looking to track how much [Imperial Favor](https://wiki.guildwars2.com/wiki/Imperial_Favor) you have because you're looking to make a Gen3 Legendary weapon.  The first thing you will want to do is make sure you have GW2.PS [[installed and setup|Installation]].

## Script details

Full script available at [HowManyImperialFavor.ps1](https://raw.githubusercontent.com/smallfoxx/GW2.PS/main/Examples/Scripts/HowManyImperialFavor.ps1).  Some additional filtering and checks are included with the full script.

```powershell
$TargetFavor = 10000

$ImperialFavorID = '97233'
$ImperialFavorCurrID = '68'
$WritIDs = @('95692', '96561', '96533', '96680')

$All = @{
    'Favors'=@{}
    'Writs'=@{}
}
$Wallet = Get-GW2AccountWallet
$All.Favors.Wallet = ($Wallet | Where-Object { $_.ID -eq $ImperialFavorCurrID }).Value

$Bank = Get-GW2AccountBank

$All.Favors.Bank = $Bank | ? { $_.Id -eq $ImperialFavorID }
$All.Writs.Bank = $Bank | ? { $_.Id -in $WritIDs }
$All.Writs.Material = Get-GW2AccountMaterial |? { $_.id -in $WritIDs }

$Total = [PSCustomObject]@{
    'Favors' = $All.Favors.Wallet +  (@($all.Writs.'Bags',$all.writs.'bank') | measure-object -sum -Property Count).Sum
    'Writs' = ($All.Writs.values | %{ $_  } | Measure-Object -Sum -Property Count).Sum
    'Target' = $TargetFavor
}

$Total | Add-Member ScriptProperty Complete { $this.Favors + $this.Writs*5 } -Force
$Total | Add-Member ScriptProperty Remaining { $this.Target - $this.Complete }

$Total
```
