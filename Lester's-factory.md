
# GTA V: Lester's factory
Getting the main object to interact with the interior:  
```Lua
LesterFactory = exports['bob74_ipl']:GetLesterFactoryObject()
```

## Coordinates
This interior can be found at:  

| X | Y | Z |
|-----|-----|-----|
| 717.6641 | -965.4236 | 30.395 |

## Object structure
```
LesterFactory
  +-- interiorId
  +-- Details
  |   +-- bluePrint
  |   +-- bag
  |   +-- fireMan
  |   +-- armour
  |   +-- gasMask
  |   +-- janitorStuff
  |   +-- Enable(details, state, refresh)
  +-- LoadDefault()
```

---

## Details
Enable or disable some interior related details:  
```Lua
LesterFactory.Details.Enable(details, state, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| details | Blueprint on the office desk | `LesterFactory.Details.bluePrint` |
| | Bag under the office desk | `LesterFactory.Details.bag` |
| | Firemans helmets in the office | `LesterFactory.Details.fireMan` |
| | Body armor in storage | `LesterFactory.Details.armour` |
| | Gas mask and suit in storage | `LesterFactory.Details.gasMask` |
| | Janitor stuff in the storage | `LesterFactory.Details.janitorStuff` |
| state | Enabled or disabled | `true` or `false` |
| refresh | Refresh the whole interior | `true` or `false` |

---

# Default values set by  `bob74_ipl`
```Lua
LoadDefault = function()
    LesterFactory.Details.Enable(LesterFactory.Details.bluePrint, false, false)
    LesterFactory.Details.Enable(LesterFactory.Details.bag, false, false)
    LesterFactory.Details.Enable(LesterFactory.Details.fireMan, false, false)
    LesterFactory.Details.Enable(LesterFactory.Details.armour, false, false)
    LesterFactory.Details.Enable(LesterFactory.Details.gasMask, false, false)
    LesterFactory.Details.Enable(LesterFactory.Details.janitorStuff, false, false)
    RefreshInterior(LesterFactory.interiorId)
end
```

# Example: How to use in your own resources
You can handle and customize the interiors in your own resources using the exported functions:  

```Lua
Citizen.CreateThread(function()
    -- Getting the object to interact with
    LesterFactory = exports['bob74_ipl']:GetLesterFactoryObject()

    -- No blueprint
    LesterFactory.Details.Enable(LesterFactory.Details.bluePrint, false, false)

    -- No bag
    LesterFactory.Details.Enable(LesterFactory.Details.bag, false, false)

    -- Enable firemans helmets
    LesterFactory.Details.Enable(LesterFactory.Details.fireMan, true, false)

    -- Enable body armour
    LesterFactory.Details.Enable(LesterFactory.Details.armour, true, false)

    -- Enable gasmasks
    LesterFactory.Details.Enable(LesterFactory.Details.gasMask, true, false)

    -- No janitor stuff
    LesterFactory.Details.Enable(LesterFactory.Details.janitorStuff, false, false)

    RefreshInterior(LesterFactory.interiorId)
end)
```
