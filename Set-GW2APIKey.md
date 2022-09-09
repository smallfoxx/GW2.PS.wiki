This command will securely store an API Key from the ArenaNet [Account Applications](https://account.arena.net/applications) page or a subtoken generated under an API Key.

# Syntax

```powershell
Set-GW2APIKey
  [-SecureAPIKey <securestring>]
  [-GW2Profile <string>]
  [-Force]
  [<CommonParameters>]
```

```powershell
Set-GW2APIKey
  -APIKey <string>
  [-GW2Profile <string>]
  [-Force]
  [<CommonParameters>]
```

# Examples

## Example 1: Paste an API Key to the Default profile

```powershell
Set-GW2APIKey
Please paste API Key: ************************************************************************
```

## Example 2: Store an API Key in profile called "MainAccount"

```powershell
Set-GW2APIKey -GW2Profile 'MainAccount' -APIKey 00000000-0000-0000-0000-00000000000000000000-0000-0000-0000-0000000000000
```

# See-Also

* [[Set-GW2DefaultProfile]]
* [Account Applications](https://account.arena.net/applications)