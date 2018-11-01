
# GTA V: Ammunations
Getting the main object to interact with the interior:  
```Lua
Ammunations = exports['bob74_ipl']:GetAmmunationsObject()
```

## Object structure
```
Ammunations
  +-- ammunationsId
  +-- gunclubsId
  +-- Details
  |   +-- hooks
  |   +-- hooksClub
  |   +-- Enable(details, state, refresh)
```

---

## Hooks
Setting the gun display hooks:  
```Lua
Ammunations.Details.Enable(details, state, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| details| For ammunations or gun clubs | `Ammunations.Details.hooks` or `Ammunations.Details.hooksClub` |
| state| enabled or disabled | `true` or `false` |
| refresh | Refresh the whole interior | `true` or `false` |


# Default values set by  `bob74_ipl`
```Lua
LoadDefault = function()
    Ammunations.Details.Enable(Ammunations.Details.hooks, true, true)
    Ammunations.Details.Enable(Ammunations.Details.hooksClub, true, true)
end
```

# Example: How to use in your own resources
You can handle and customize the interiors in your own resources using the exported functions:  

```Lua
Citizen.CreateThread(function()
    -- Getting the object to interact with
        Ammunations = exports['bob74_ipl']:GetAmmunationsObject()

        -- No hooks in ammunations
        Ammunations.Details.Enable(Ammunations.Details.hooks, false, true)

        -- Hook enabled in gun clubs
        Ammunations.Details.Enable(Ammunations.Details.hooksClub, true, true)
end)
```
