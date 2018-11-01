
# GTA V: Franklin's aunt house
Getting the main object to interact with the interior:  
```Lua
FranklinAunt = exports['bob74_ipl']:GetFranklinAuntObject()
```

## Coordinates
This interior can be found at:  

| X | Y | Z |
|-----|------|------|
| -9.96562 | -1438.54 | 31.1015 |

## Object structure
```
FranklinAunt
  +-- interiorId
  +-- Style
  |   +-- empty
  |   +-- franklinStuff
  |   +-- franklinLeft
  |   +-- Set(style, refresh)
  |   +-- Clear(refresh)
  +-- Details
  |   +-- bandana
  |   +-- bag
  |   +-- Enable(details, state, refresh)
  +-- LoadDefault()
```

---

## Style
Setting the interior's style:  
```Lua
FranklinAunt.Style.Set(style, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| details| Empty bedroom | `FranklinAunt.Style.empty` |
| | Franklin's stuff | `FranklinAunt.Style.franklinStuff` |
| | After Franklin's left | `FranklinAunt.Style.franklinLeft` |
| refresh | Refresh the whole interior | `true` or `false` |

---

Removing the interior's style:  
```Lua
FranklinAunt.Style.Clear(refresh)
```

## Details
Enable or disable some interior related details:  
```Lua
FranklinAunt.Details.Enable(details, state, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| details | Bandana on the bed | `FranklinAunt.Details.bandana` |
| | Safari mission's bag in the closet | `FranklinAunt.Details.bag` |
| state | Enabled or disabled | `true` or `false` |
| refresh | Refresh the whole interior | `true` or `false` ||

---

# Default values set by  `bob74_ipl`
```Lua
LoadDefault = function()
    FranklinAunt.Style.Set(FranklinAunt.Style.empty, false)
    FranklinAunt.Details.Enable(FranklinAunt.Details.bandana, false, false)
    FranklinAunt.Details.Enable(FranklinAunt.Details.bag, false, false)
    RefreshInterior(FranklinAunt.interiorId)
end
```

# Example: How to use in your own resources
You can handle and customize the interiors in your own resources using the exported functions:  

```Lua
Citizen.CreateThread(function()
    -- Getting the object to interact with
    FranklinAunt = exports['bob74_ipl']:GetFranklinAuntObject()

    -- Franklin hasn't moved yet
    FranklinAunt.Style.Set(FranklinAunt.Style.franklinStuff, false)

    -- Bandana on the bed
    FranklinAunt.Details.Enable(FranklinAunt.Details.bandana, true, false)

    -- Safari mission bag in the closet
    FranklinAunt.Details.Enable(FranklinAunt.Details.bag, true, false)

    RefreshInterior(FranklinAunt.interiorId)
end)
```
