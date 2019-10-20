Getting the main object to interact with the interior:  
```Lua
GunrunningYacht = exports['bob74_ipl']:GetGunrunningYachtObject()
```

## Coordinates
This ipl can be found at:  

| X | Y | Z |
|-----|-----|-----|
| -1363.724 | 6734.108 | 2.44598 |

## Object structure
```
GunrunningYacht
  +-- ipl
  +-- Enable(state)
  +-- Water
  |   +-- Enable
```

---

## Enable/Disable
Enable or disable the yacht:  
```Lua
GunrunningYacht.Enable(state)
```

|Parameter | Description |Valid values |
|-----|------|------|
| state | Enabled or disabled | `true` or `false` |

---

## Water
Enable or disable the water inside the yacht hot tub:  
```Lua
GunrunningYacht.Water.Enable(state)
```

|Parameter | Description |Valid values |
|-----|------|------|
| state | Enabled or disabled | `true` or `false` |

---

# Default values set by `bob74_ipl`
```Lua
GunrunningYacht.Enable(true)
```

# Example: How to use in your own resources
You can handle and customize the interiors in your own resources using the exported functions:  

```Lua
Citizen.CreateThread(function()
    -- Getting the object to interact with
    GunrunningYacht = exports['bob74_ipl']:GetGunrunningYachtObject()

    -- Disabling the yacht
    GunrunningYacht.Enable(false)
end)
```
