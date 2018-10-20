
# DLC Bikers: Meth lab

Getting the main object to interact with the interior:  
```Lua
MethLab = exports['bob74_ipl']:GetMethLabObject()
```
---

## Coordinates
This interior can be found at:

| X | Y | Z |
|-----|------|------|
| 1009.5 | -3196.6 | -38.99682 |

## Interior Ipls
Loading Ipls related files in game:  
```Lua
MethLab.Ipl.Interior.Load()
```
---

Removing Ipls from game:  
```Lua
MethLab.Ipl.Interior.Remove()
```

## Style
Setting the interior's style:  
```Lua
MethLab.Style.Set(style, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| style | None, basic or upgraded | `MethLab.Style.none` or `MethLab.Style.basic` or `MethLab.Style.upgrade` |
| refresh | Refresh the whole interior | `true` or `false` |

---

Removing the interior's style:  
```Lua
MethLab.Style.Clear()
```

## Security
Setting the security:  
```Lua
MethLab.Security.Set(security, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| security | None or upgraded | `MethLab.Security.none` or `MethLab.Security.upgrade` |
| refresh | Refresh the whole interior | `true` or `false` |

---

Removing the security:  
```Lua
MethLab.Security.Clear()
```

## Details
Enable or disable some interior related details:  
```Lua
MethLab.Details.Enable(details, state, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| details | Detail(s) to enable or disable | `MethLab.Details.production` |
| state | Enabled or disabled | `true` or `false` |
| refresh | Refresh the whole interior | `true` or `false` |


# How to use in your own resources
You can handle and customize the interiors in your own resources using the exported functions:  

```Lua
Citizen.CreateThread(function()
    -- Getting the object to interact with
        MethLab = exports['bob74_ipl']:GetMethLabObject()

    -- Loading Ipls
        MethLab.Ipl.Interior.Load()

    -- Setting the style
        MethLab.Style.Set(MethLab.Style.basic, false)
    
    -- Setting the security
        MethLab.Security.Set(MethLab.Security.upgrade, false)

    -- Enabling details
        -- Enabling product packages
        MethLab.Details.Enable(MethLab.Details.production, true, false)
        
    -- Refreshing the interior to the see the result
        RefreshInterior(MethLab.interiorId)
end)
```
