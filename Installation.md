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

