
# GTA V: Strip club
Getting the main object to interact with the interior:  
```Lua
StripClub = exports['bob74_ipl']:GetStripClubObject()
```

## Coordinates
This interior can be found at:  

| X | Y | Z |
|-----|-----|-----|
| 99.23 | -1291.95 | 29.27 |

## Object structure
```
StripClub
  +-- interiorId
  +-- Details
  |   +-- mess
  |   +-- Enable(details, state, refresh)
  +-- LoadDefault()
```

---

## Details
Enable or disable some interior related details:  
```Lua
StripClub.Details.Enable(details, state, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| details | Add Trevor's mess in the office | `StripClub.Details.mess` |
| state | Enabled or disabled | `true` or `false` |
| refresh | Refresh the whole interior | `true` or `false` |

---

# Default values set by  `bob74_ipl`
```Lua
LoadDefault = function()
    StripClub.Details.Enable(StripClub.Details.mess, false, true)
end
```

# Example: How to use in your own resources
You can handle and customize the interiors in your own resources using the exported functions:  

```Lua
Citizen.CreateThread(function()
    -- Getting the object to interact with
    StripClub = exports['bob74_ipl']:GetStripClubObject()

    -- Enable the mess
    StripClub.Details.Enable(StripClub.Details.mess, true, true)
end)
```
