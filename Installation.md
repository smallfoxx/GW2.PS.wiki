The module is available from the official PowerShell Gallery with the following command:

```powershell
    Install-Module -Name GW2.PS
```

However, this is still in pre-production, so if you want to use this early, you can download the contents of the [Module](/smallfoxx/GW2.PS/tree/main/Module) folder to your local system and run:

```powershell
    Import-Module <pathToDownloadFolder>\GW2.PS
```

## Setup

Once installed, you will need to setup an API Key for the module to authenticate to Guild Wars 2.  You can obtain a key from the [Applications](https://account.arena.net/applications)
page of your ArenaNet Account:

1. Go to [Applications](https://account.arena.net/applications) (https://account.arena.net/applications) and login with your Guild Wars 2 ArenaNet account
1. Click **New Key**
1. Under the name of the application use "PoShGW2" (or something memorable to you)
1. Check all the boxes under the name (or only those you want to make available to the module)
1. Click **Create API Key** button
1. In the API key list, find the one with the name you used in step 3 (ie: PoShGW2)
1. Click the Copy icon next to the name
1. Open up the PowerShell window where you have **PoShGW2** installed
1. Run the following command, pasting in the API Key when prompted and hit enter

```powershell
    Set-GW2APIKey
```

> Note: You can optionally include the `-GW2Profile <ProfileName>` property with [[Set-GW2APIKey]] if you would like to maintain more than one account.

## DB Setup

A major introduction with version v0.2 was the inclusion of the open source .NET based database [[LiteDB]] for storing relatively static content from the API in a local database for quicker retrieval. This includes content like item stats, properties, icons, skins, etc.  Information like account progress, PvP progess, daily achievements, trading post status, etc. is still pulled directly from the API due to the dynamic nature of the data.

However, to utilize the database, you need to install it after installing the GW2.PS v0.2 or higher, or upgrading to that version. To install the driver follow these steps:

1. Start **PowerShell**
2. Run this command to import the DB module: `Import-Module GW2.PS.LiteDB`
3. Then run this command to install the database driver: `Install-GW2LiteDB`
4. Once this completes, you can run this command to ensure you can connect to the database successfully: `Connect-GW2LiteDB`
5. After successfully completes, free up the connection by running this command: `Disconnect-GW2LiteDB`

### Import Data

Once the database is installed, its most advantageous to pre-populate data in the database before you need it. This can take several minutes depending on your Internet connection to the endpoint, processor speed, other activities on your system, and speed of your database.  It is recommend to get at least the core content, but that should only take up about 75MB of disk space. The full content is around 300MB.

To import the core content into the local system run the following command:

```powershell
Measure-Command { Import-GW2EndpointData -Core}
```

