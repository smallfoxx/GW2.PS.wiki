
So, say you want to have all the skins on the Black Lion Trading Post that you have not already unlocked.  The first thing you will want to do is make sure you have GW2.PS [[installed and setup|Installation]].

> UPDATE!! With inclusion of version v0.2, there is now a local database based in LiteDB to cache details of the API that are generally static. There is an updated version of this script to utilize these features that runs in ~5 minutes. However, data must be downloaded first using `Import-GW2EndpointData -Core`.  Listed below is first the new DB version, but there is a previous version that is pre-database that will still work as well.

## LiteDB Enabled version

Full script available at [AllLockedSkinsOnTP.ps1](https://raw.githubusercontent.com/smallfoxx/GW2.PS/main/Examples/Scripts/AllLockedSkinsOnTP.ps1).  Some additional filtering and checks are included with the full script.

```powershell
    $CSVFilePath=((New-TemporaryFile).FullName)
    If (Test-Path $CSVFilePath -ErrorAction SilentlyContinue) {
        $CSVFile = Get-Item $CSVFilePath
        If ($CSVFile.Extension -ne ".csv") {
            $newFilePath = $CSVFile.FullName -replace "$([RegEx]::Escape($CSVFile.Extension))$",".csv"
            Rename-item $CSVFile.FullName $newFilePath
            $CSVFilePath = $newFilePath
        }
    }
    Write-Host ("{0:[HH:mm:ss]} Will export data to {1}" -f (Get-Date),$CSVFilePath)

    Write-Host ("{0:[HH:mm:ss]} Getting unlocked skin IDs..." -f (Get-Date))
    $unlockedSkins = Get-GW2AccountSkin -Online


    Write-Host ("{0:[HH:mm:ss]} Found $($unlockedSkins.count) unlocked. Geting locked skin IDs..." -f (Get-Date))
    $allSkinIDs = Get-GW2Skin
    $lockedSkinIDs = $allSkinIDs | Where-Object { $_ -notin $unlockedSkins }

    Write-Host ("{0:[HH:mm:ss]} Found $($lockedSkinIDs.count) locked. Building query..." -f (Get-Date))
    $generalFilters=@()

    If ($Rarity) {
        $generalFilters += "`$.rarity = '$Rarity'"
    }
    If ($ItemType) {
        $generalFilters += "`$.type = '$ItemType'"
    }
    If ($Weight) {
        $generalFilters += "`$.details.weight_class = '$Weight'"
    }
    If ($Slot) {
        $generalFilters += "`$.details.type = '$Slot'"
    }
    If ($WeaponType) {
        $generalFilters += "`$.details.type = '$WeaponType'"
    }

    Write-Host ("{0:[HH:mm:ss]} Querying for locked items..." -f (Get-Date))
    $lockedItems = ForEach ($lockedGroup in ($lockedSkinIDs | Group-GW2ObjectByCount)) {
        $lockedGroup = $lockedGroup -replace ",","','"
        $thisFilters = @("`$.default_skin IN ['{0}']" -f $lockedGroup) + $generalFilters
        $queryString = $thisFilters -join " AND "
        Write-Debug ("`t{0:[HH:mm:ss]} Query for this group: {1}" -f (Get-Date),$queryString)
        Get-GW2DBEntryByQuery -CollectionName 'items' -QueryString $queryString
    }
    write-host "Found $($lockedItems.count)"
    $lockedTradeable = $lockedItems | Where-Object { ($_.Flags -notcontains 'AccountBound') -and ($_.Flags -notcontains 'SoulbindOnAcquire') }
    write-Host "Of those, $($lockedTradeable.count) are tradeable"


    Write-Host ("{0:[HH:mm:ss]} Getting auction listings of locked items..." -f (Get-Date))
    $auctionListingsTable = @{}
    $lockedItemlistings = $lockedTradeable.id | Group-GW2ObjectByCount | Get-GW2CommerceListing -Online #-UseCache:$false -UseDB:$false
    ForEach ($listing in $lockedItemlistings) {
        $auctionListingsTable.($listing.id) = $listing
    }
    Write-Host "Found $($auctionListingsTable.count) listings"

    Write-Host ("{0:[HH:mm:ss]} Adding skins and listings to locked items..." -f (Get-Date))
    ForEach ($lockedItem in $lockedTradeable) {
        $skin = Get-GW2DBEntry -CollectionName 'skins' -id $($lockedItem.default_skin)
        $lockedItem | Add-Member NoteProperty Skin $Skin -Force
        $lockedItem | Add-Member NoteProperty Listings ($auctionListingsTable.($lockedItem.id)) -Force
    }

    Write-Host ("{0:[HH:mm:ss]} Associating details about items..." -f (Get-Date))
    $lockedTradeable | Add-Member ScriptProperty WikiURL { "https://wiki.guildwars2.com/wiki/?search={0}&ns0=1" -f ($this.chat_link) } -Force
    $lockedTradeable | Add-Member ScriptProperty Slot { $this.details.type } -Force
    $lockedTradeable | Add-Member ScriptProperty Weight_Class { $this.details.weight_class } -Force
    $lockedTradeable | Add-Member ScriptProperty Defense { $this.details.Defense } -Force
    $lockedTradeable | Add-Member ScriptProperty Power { $this.details.max_power } -Force
    $lockedTradeable | Add-Member ScriptProperty SkinId { $this.Skin.id } -Force
    $lockedTradeable | Add-Member ScriptProperty SkinName { $this.Skin.name } -Force
    $lockedTradeable | Add-Member ScriptProperty SkinType { $this.Skin.type } -Force
    $lockedTradeable | Add-Member ScriptProperty SkinIcon { $this.Skin.icon } -Force
    $lockedTradeable | Add-Member ScriptProperty Buys { if ($this.Listings) { $this.Listings.Buys } } -Force
    $lockedTradeable | Add-Member ScriptProperty Sells { if ($this.Listings) { $this.Listings.Sells } } -Force
    $lockedTradeable | Add-Member ScriptProperty MaxBuy { if ($this.Listings) { ($this.Buys | Sort-Object unit_price | Select-Object -last 1).unit_price/10000 } } -Force
    $lockedTradeable | Add-Member ScriptProperty MinSell { if ($this.Listings) { ($this.Sells | Sort-Object unit_price | Select-Object -first 1).unit_price/10000 } } -Force -PassThru:$PassThru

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

    Write-Host ("{0:[HH:mm:ss]} Saving to CSV file..." -f (Get-Date))
    $lockedTradeable | Where-Object { $_.Listings } | Select-Object -Property $OutputFields | Export-CSV -NoTypeInformation -Path $CSVFilePath -Append:$Append

    Write-Host ("{0:[HH:mm:ss]} Attempting to open CSV file with default app..." -f (Get-Date))
    Start-Process $CSVFilePath

    Write-Host ("{0:[HH:mm:ss]} CSV file should be found at {1}" -f (Get-Date),$CSVFilePath)
```

## Classic API only version

> WARNING:  This script can take a while to run (~15 minutes).  You may just want to kick this off and then walk away.  Also, the first time it is run, the script will download about 100MB of cache to store on the local system and may add additional time to first run.

```powershell
[string]$CSVFilePath=((New-TemporaryFile).FullName)

    # First we make sure the CSV file is something usable and has the right extension
    If (Test-Path $CSVFilePath -ErrorAction SilentlyContinue) {
        $CSVFile = Get-Item $CSVFilePath
        If ($CSVFile.Extension -ne ".csv") {
            $newFilePath = $CSVFile.FullName -replace "$([RegEx]::Escape($CSVFile.Extension))$",".csv"
            Rename-item $CSVFile.FullName $newFilePath
            $CSVFilePath = $newFilePath
        }
    }
    Write-Host ("{0:[HH:mm:ss]} Will export data to {1}" -f (Get-Date),$CSVFilePath)

    Write-Host ("{0:[HH:mm:ss]} Getting unlocked skin IDs..." -f (Get-Date))
    $unlockedSkins = Get-GW2AccountSkin

    Write-Host ("{0:[HH:mm:ss]} Geting locked skin IDs..." -f (Get-Date))
    $allSkins = Get-GW2Skin
    $lockedSkins = $allSkins | Where-Object { $_ -notin $unlockedSkins }

    Write-Host ("{0:[HH:mm:ss]} Getting all items' details..." -f (Get-Date))
    $allItems = Get-GW2Item 
    $allItemDetails = $allItems | Group-GW2ObjectByCount | Get-GW2Item | Where-Object { ($_.Flags -notcontains 'AccountBound') -and ($_.Flags -notcontains 'SoulbindOnAcquire') }

    Write-Host ("{0:[HH:mm:ss]} Getting items ($($allItemDetails.count)) with locked skins ($($lockedSkins.count))..." -f (Get-Date))
    $itemsWithLockedSkins = $allItemDetails | Where-Object { $_.default_skin -in $lockedSkins }
    $lockedSkinIds = $itemsWithLockedSkins.default_skin | Select-Object -Unique

    Write-Host ("{0:[HH:mm:ss]} Getting details of locked skins ($($lockedSkinIds.count))..." -f (Get-Date))
    $lockedSkinDetailsTable = @{}
    $lockedSkinIds | Group-GW2ObjectByCount | Get-GW2Skin | ForEach-Object { $id=$_.id; $lockedSkinDetailsTable.$id = $_ }
    $itemsWithLockedSkins | Add-Member ScriptProperty Skin { $lockedSkinDetailsTable.($this.default_skin) } -Force

    Write-Host ("{0:[HH:mm:ss]} Getting auctions of locked items..." -f (Get-Date))
    $auctionListingsTable = @{}
    ($itemsWithLockedSkins | Where-Object { $_.default_skin -in $lockedSkinIds } ).id | 
        Group-GW2ObjectByCount | Get-GW2CommerceListing -UseCache:$false | ForEach-Object { $id=$_.id; $auctionListingsTable.$id = $_ }

    Write-Host ("{0:[HH:mm:ss]} Associating details about items..." -f (Get-Date))
    $itemsWithLockedSkins | Add-Member ScriptProperty WikiURL { "https://wiki.guildwars2.com/wiki/?search={0}&ns0=1" -f ($this.chat_link) } -Force
    $itemsWithLockedSkins | Add-Member ScriptProperty Slot { $this.details.type } -Force
    $itemsWithLockedSkins | Add-Member ScriptProperty Weight_Class { $this.details.weight_class } -Force
    $itemsWithLockedSkins | Add-Member ScriptProperty Defense { $this.details.Defense } -Force
    $itemsWithLockedSkins | Add-Member ScriptProperty Power { $this.details.max_power } -Force
    $itemsWithLockedSkins | Add-Member ScriptProperty SkinId { $this.Skin.id } -Force
    $itemsWithLockedSkins | Add-Member ScriptProperty SkinName { $this.Skin.name } -Force
    $itemsWithLockedSkins | Add-Member ScriptProperty SkinType { $this.Skin.type } -Force
    $itemsWithLockedSkins | Add-Member ScriptProperty SkinIcon { $this.Skin.icon } -Force
    $itemsWithLockedSkins | Add-Member ScriptProperty Listings { if ($this.flags -notcontains "AccountBound") { $auctionListingsTable.($this.id) } }
    $itemsWithLockedSkins | Add-Member ScriptProperty Buys { if ($this.Listings) { $this.Listings.Buys } } -Force
    $itemsWithLockedSkins | Add-Member ScriptProperty Sells { if ($this.Listings) { $this.Listings.Sells } } -Force
    $itemsWithLockedSkins | Add-Member ScriptProperty MaxBuy { if ($this.Listings) { ($this.Buys | Sort-Object unit_price | Select-Object -last 1).unit_price/10000 } } -Force
    $itemsWithLockedSkins | Add-Member ScriptProperty MinSell { if ($this.Listings) { ($this.Sells | Sort-Object unit_price | Select-Object -first 1).unit_price/10000 } } -Force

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

    Write-Host ("{0:[HH:mm:ss]} Saving to CSV file..." -f (Get-Date))
    $itemsWithLockedSkins | Where-Object { $_.Listings } | Select-Object -Property $OutputFields | Export-CSV -NoTypeInformation -Path $CSVFilePath -Append:$Append

    Write-Host ("{0:[HH:mm:ss]} Attempting to open CSV file with default app..." -f (Get-Date))
    Start-Process $CSVFilePath

Write-Host ("{0:[HH:mm:ss]} CSV file should be found at {1}" -f (Get-Date),$CSVFilePath)
```
