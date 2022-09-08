The idea with a subtoken from the Guild Wars 2 API is that you can a temporary token with limited access similar to the API Key.  Whereas an API Key can have broad access and is valid as long as the API Key exists, subtokens have a few more restrictions:

* Subtokens cannot be valid for more than a year
* Subtokens cannot have more permissions than the token used to create them (ie: if the API Key only had access to the characters, a subtoken could not have access to account details)
* Subtokens can be limited to specific URLs (such as `/v2/account/achievements`)
* If the granting token is revoked (deleted), the subtoken is invalidated.

## Syntax

```powershell
    New-GW2Subtoken
      [-SecureAPIKey <SecureString>]
      -Duration <Int32>
      [-Permissions <String[]>]
      [-URLs <String[]>]
      [<CommonParameters>]
```

 
```powershell
    New-GW2Subtoken
      -APIKey <String>
      -Duration <Int32>
      [-Permissions <String[]>]
      [-URLs <String[]>]
      [<CommonParameters>]
 ```

## Parameters

`-SecureAPIKey`

`-APIKey`

`-Duration`

`-Permissions`

`-URLs`

## See Also

* [CreateSubtoken](https://wiki.guildwars2.com/wiki/API:2/createsubtoken) at [GW2 API:Main](https://wiki.guildwars2.com/wiki/API:2)