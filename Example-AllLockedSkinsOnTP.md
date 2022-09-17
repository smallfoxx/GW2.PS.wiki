
So, say you want to have all the skins on the Black Lion Trading Post that you have not already unlocked.  The first thing you will want to do is make sure you have GW2.PS [[installed and setup|Installation]].

Full script available at [AllLockedSkinsOnTP.ps1](https://raw.githubusercontent.com/smallfoxx/GW2.PS/main/Examples/Scripts/AllLockedSkinsOnTP.ps1).

> WARNING:  This script can take a while to run.  You may just want to kick this off and then walk away.

> BETA WARNING: This module is still new and in development.  You may encounter errors where the API is throttling you or connection issues.  This module will just trod on and keep going so there may be gaps in information.  This will be fixed in future versions of the module, but this script will largely stay the same.

```powershell
# First, we get all the skins unlocked on your account
[string]$CSVFilePath=((New-TemporaryFile).FullName),

If (Test-Path $CSVFilePath -ErrorAction SilentlyContinue) {
    $CSVFile = Get-Item $CSVFilePath
    If ($CSVFile.Extension -ne ".csv") {
        $newFilePath = $CSVFile.FullName -replace "$([RegEx]::Escape($CSVFile.Extension))$",".csv"
        Rename-item $CSVFile.FullName $newFilePath
        $CSVFilePath = $newFilePath
    }
}

Write-Host "Getting unlocked skin IDs..."
$unlockedSkins = Get-GW2AccountSkin

Write-Host "Geting locked skin IDs..."
$allSkins = Get-GW2Skin
$lockedSkins = $allSkns | Where-Object { $_ -notin $unlockedSkins }

Write-Host "Getting items with locked skins..."
$allItems = Get-GW2Item
$itemsWithLockedSkins = $allItems | Get-GW2Item | Where-Object { $_.default_skin -in $lockedSkins }

Write-Host "Getting details about items..."
ForEach ($item in $itemsWithLockedSkins) {
    $item | Add-Member NoteProperty Skin (Get-GW2Skin -id $item.default_skin)
    $item | Add-Member ScriptProperty WikiURL { "https://wiki.guildwars2.com/wiki/?search={0}&ns0=1" -f ($this.chat_link) }
    $item | Add-Member ScriptProperty Slot { $this.details.type }
    $item | Add-Member ScriptProperty Weight_Class { $this.details.weight_class }
    $item | Add-Member ScriptProperty Defense { $this.details.Defense }
    $item | Add-Member ScriptProperty Power { $this.details.max_power }
    $item | Add-Member ScriptProperty SkinName { $this.Skin.name }
    $item | Add-Member ScriptProperty SkinType { $this.Skin.type }
    $item | Add-Member ScriptProperty SkinIcon { $this.Skin.icon }
    If ($item.flags -notcontains "AccountBound") {
        $item | Add-Member NoteProperty Listings (Get-GW2CommerceListing -id $item.id)
        $item | Add-Member ScriptProperty Buys { $this.Listings.Buys }
        $item | Add-Member ScriptProperty Sells { $this.Listings.Sells }
        $item | Add-Member ScriptProperty MaxBuy { ($this.Buys | Sort-Object unit_price | Select-Object -last 1).unit_price/1000 }
        $item | Add-Member ScriptProperty MinSell { ($this.Sells | Sort-Object unit_price | Select-Object -first 1).unit_price/1000 }
    }
}

$OutputFields = @(
	"id",
	"name",
	"type",
	"Slot",
	"MaxBuy",
	"MinSell",
	"Weight_Class",
	"Defense",
	"Power",
	"level",
	"rarity",
	"description",
	"chat_link",
	"WikiURL",
	"icon",
	"SkinIcon",
	"SkinName",
	"SkinType"
)

Write-Host "Saving to CSV file..."
$itemsWithLockedSkins | Select-Object -Property @OutputFields | Export-CSV -NoTypeInformation -Path $CSVFilePath

Write-Host "Attempting to open CSV file with default app..."
Start $CSVFilePath
```
