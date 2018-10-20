
# DLC Bikers: Cocaine lockup

Getting the main object to interact with the interior:  
```Lua
Cocaine = exports['bob74_ipl']:GetCocaineObject()
```
---

## Coordinates
This interior can be found at:

| X | Y | Z |
|-----|------|------|
| 1093.6 | -3196.6 | -38.99841 |

## Interior Ipls
Loading Ipls related files in game:  
```Lua
Cocaine.Ipl.Interior.Load()
```
---

Removing Ipls from game:  
```Lua
Cocaine.Ipl.Interior.Remove()
```

## Style
Setting the interior's style:  
```Lua
Cocaine.Style.Set(style, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| style | None, basic or upgraded | `Cocaine.Style.none` or `Cocaine.Style.basic` or `Cocaine.Style.upgrade` |
| refresh | Refresh the whole interior | `true` or `false` |

---

Removing the interior's style:  
```Lua
Cocaine.Style.Clear()
```

## Security
Setting the security:  
```Lua
Cocaine.Security.Set(security, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| security | None, basic or upgraded | `Cocaine.Security.none` or `Cocaine.Security.basic` or `Cocaine.Security.upgrade` |
| refresh | Refresh the whole interior | `true` or `false` |

---

Removing the security:  
```Lua
Cocaine.Security.Clear()
```

## Details
Enable or disable some interior related details:  
```Lua
Cocaine.Details.Enable(details, state, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| details | Coke on basic table 1 | `Cocaine.Details.cokeBasic1` |
|  | Coke on basic table 2 | `Cocaine.Details.cokeBasic2` |
|  | Coke on basic table 3 | `Cocaine.Details.cokeBasic3` |
|  | Coke on upgraded table 1 | `Cocaine.Details.cokeUpgrade1` |
|  | Coke on upgraded table 1 | `Cocaine.Details.cokeUpgrade2` |
| state | Enabled or disabled | `true` or `false` |
| refresh | Refresh the whole interior | `true` or `false` |

# How to use in your own resources
You can handle and customize the interiors in your own resources using the exported functions:  

```Lua
Citizen.CreateThread(function()
    -- Getting the object to interact with
        Cocaine = exports['bob74_ipl']:GetCocaineObject()

    -- Loading Ipls
        Cocaine.Ipl.Interior.Load()

    -- Setting the style
        Cocaine.Style.Set(Cocaine.Style.basic, false)
    
    -- Setting the security
        Cocaine.Security.Set(Cocaine.Security.basic, false)

    -- Enabling details
        Cocaine.Details.Enable({Cocaine.Details.cokeBasic1, Cocaine.Details.cokeBasic2, Cocaine.Details.cokeBasic3}, true, false)
        
    -- Refreshing the interior to the see the result
        RefreshInterior(Cocaine.interiorId)
end)
```
