# PoShGW2 Wiki

Welcome to the GW2.PS wiki!  Here we'll list details and info about the module and how to work with it.

## Why?

So why in the world would someone bother with this? Mostly just an exercise to try and see if I could, and make it available in case someone else would like to tinker with it. Basically, this makes any information available via Guild Wars 2's published [APIv2](https://wiki.guildwars2.com/wiki/API:Main#Version_2_endpoints) available for any player to grab via PowerShell (either command line, script, etc). Also, as this runs on both Windows PowerShell v5.1 or PowerShell Core v6.0+, you can do this from Windows, Linux, or Mac. You could also do this from [Azure Functions](https://docs.microsoft.com/en-us/azure/azure-functions/functions-reference-powershell), containers, or other things.

You can read more about this and other commons quieries in the [[FAQ]].

## Submodules

The parent module GW2.PS is actually made up a few sub modules to organize the commands together and potentially minimize the footprint of the modules.

* [[GW2.PS.API]] = Commands directly interfacing with the [[GW2 API]]
* [[GW2.PS.Cache]] = Commands used to store and retrieve information from local temporary storage.
* [[GW2.PS.LiteDB]] = For working with data stored in a local copy of the API in a [[LiteDB]] database for faster retrieval of static content.

## Categories

Core details:

* [[Installation]]

Command sections:

For a list of all commands, use this command after installing the module:

```powershell
Get-Command -Module GW2.PS
```

* #### **API Based**
  * [[Account]]
  * [[Characters]]
  * [[Achievements]]
  * [[Items]]
  * [[Daily]]
  * [[Mechanics]]
  * [[Guild]]
  * [[Home Instance]]
  * [[Map]]
  * [[Story]]
  * [[Trading Post]]
  * [[PvP]]
  * [[WvW]]
  * [[Miscellaneous]]

* #### Optimization
  * [[Cache]]
  * [[Grouping]]

## Example(s)

Once the module is installed and setup, you can then run common commands to retrieve data about your account.  For example, if you would like to retrieve your daily achievements, you can run the following command:

    Get-GW2Achievement -Daily

Also, check out [[Examples]] for more details.

## Support

This is a voluntary, community based project, so we'll help out as we can but nothing is guaranteed.  Come join us on our [[Discord Server]] and stumble your way through with us!

## See Also

* [[Change Log]]
* [License](/smallfoxx/GW2.PS/blob/main/LICENSE)

Copyright (c) 2022 SmallFoxx
