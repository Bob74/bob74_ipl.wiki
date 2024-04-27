Getting the main object to interact with the interior:  
```Lua
ChopShopLifeguard = exports['bob74_ipl']:GetChopShopLifeguardObject()
```

## Coordinates
This ipl can be found at:  

| X | Y | Z |
|-----|-----|-----|
| -1488.153 | -1021.166 | 5.000 |

## Object structure
```
ChopShopLifeguard
  +-- Ipl
  |   +-- ipl
  |   +-- Load()
  |   +-- Remove()
  +-- LoadDefault()
```

---

## Ipls
Loading Ipls related files in game:  
```Lua
ChopShopLifeguard.Ipl.Load()
```
---

Removing Ipls from game:  
```Lua
ChopShopLifeguard.Ipl.Remove()
```

---

# Default values set by `bob74_ipl`
```Lua
LoadDefault = function()
	ChopShopLifeguard.Ipl.Load()
end
```

# Example: How to use in your own resources
You can handle and customize the interiors in your own resources using the exported functions:  

```Lua
Citizen.CreateThread(function()
	-- Getting the object to interact with
	ChopShopLifeguard = exports['bob74_ipl']:GetChopShopLifeguardObject()

	-- Removing the lifeguard extras
	ChopShopLifeguard.Ipl.Remove()
end)
```
