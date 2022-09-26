# Frequently Asked Questions

Just a few common questions that come with this module sometimes. Hopefully this answers your quick query, but if not feel free to reach out for more assistance.

- [Frequently Asked Questions](#frequently-asked-questions)
  - [Why?](#why)
  - [What is an API? REST API? or an API Wrapper?](#what-is-an-api-rest-api-or-an-api-wrapper)
  - [Can't I already do this elsewhere?](#cant-i-already-do-this-elsewhere)
  - [Where I can use this?](#where-i-can-use-this)
  - [What can I do with this mess?](#what-can-i-do-with-this-mess)
  - [If I'm using an online app that uses API, why would I want to use this?](#if-im-using-an-online-app-that-uses-api-why-would-i-want-to-use-this)
  - [I need some more help](#i-need-some-more-help)

## Why?

So why in the world would someone bother with this? Mostly just an exercise to try and see if I could, and make it available in case someone else would like to tinker with it. Basically, this makes any information available via Guild Wars 2's published [APIv2](https://wiki.guildwars2.com/wiki/API:Main#Version_2_endpoints) available for any player to grab via PowerShell (either command line, script, etc).

## What is an API? REST API? or an API Wrapper?

An Application Programming Interface (API) is a for programs to talk to each other through an agreed upon language. The Guild Wars 2 APIv2 is a type commonly referred to as REST API. Its essentially an interface that can be run over Web protocols (HTTPS) to get the information.  An API Wrapper is simply a tool that allows you to access a particular API using native code.  This case GW2.PS wraps the Guild Wars 2 APIv2 in PowerShell commands and use PowerShell conventions.

## Can't I already do this elsewhere?

Yes. This an interface to let you and third-parties to access information in the game. This is what services like [GW2Efficiency](https://gw2efficiency.com/), [Killproof](https://killproof.me/), [TACtical Overlay](http://www.gw2taco.com/), etc. use to get information about your account & characters. This is not particularly personal information (ie: just names, items, achievements, etc.) and it only retrieve the information (can't change or remove items).  The intention of GW2.PS to allow you to do similar things yourself from your own computer or develop your own apps/scripts to share utilizing these commands to easily access the information.

## Where I can use this?

This module works on any modern version of PowerShell. This includes Windows PowerShell v5.1 which is bundled with Windows and PowerShell Core v6 or later which is available for Windows, Linux, or MacOS. There are also options for running PowerShell in hosted serverless environments or within a container, which can also use this module.

## What can I do with this mess?

As this is a wrapper, its not intended to be a full fledge, easy to use solution for the end user.  Instead, this is intended to be an easy interface for an advanced user or developer to access information and then coorelate it together in another solution. This is intended as a tool for you to do anything from get basic account information:

![Example of Get-GW2Account  1](images/Example-Get-GW2Account.png)  

To exporting all of your material storage, finding the current price of anything tradeable on the trading post, exporting it all to a CSV file and open them in the default program:

![Example getting all the materials, current prices, and CSV](images/Example-MatsToCSV.png)  

> WARNING!! This is not the most efficient way to do this, and it could take a while if you've been accumulating materials for a while; its just an example.

Also, check out [[Examples]] for more opportunities.

## If I'm using an online app that uses API, why would I want to use this?

Professionally, well built sites have been out there for a long time and doing an excellent job of correlating and displaying the data available. And many have very unique and useful solutions that this project will never touch. However, there maybe small nuance items that you may want to achieve they don't quite solve, your not comfortable giving access of your information to third parties, or you just like to tinker; these are all things GW2.PS can help with.

GW2.PS gives you full access to all of the API endpoints with simple PowerShell commands and building documentation to use yourself. You can even use it to generate specifically limited subtokens that can be used in place of API Keys to grant short term and/or specific access to your account (see [[New-GW2Subtoken]]).  This is just another tool in your toolbelt (and you don't even have to play an engi).

## I need some more help

We can't list everything here and its understandable you might need something else.  However, this is an open community project so we can't give round the clock, persistent, guaranteed support.  BUT, we're happy to help when we can at our [[Discord Server]] (also available directly [here](https://discord.gg/Jx4q93wgFU)).