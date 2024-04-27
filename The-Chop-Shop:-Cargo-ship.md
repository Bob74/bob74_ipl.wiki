Getting the main object to interact with the interior:  
```Lua
ChopShopCargoShip = exports['bob74_ipl']:GetChopShopCargoShipObject()
```

## Coordinates
This ipl can be found at:  

| X | Y | Z |
|-----|-----|-----|
| -344.4349 | -4062.832 | 17.000 |

## Object structure
```
ChopShopCargoShip
  +-- Ipl
  |   +-- ipl
  |   +-- Load()
  |   +-- Remove()
  +-- Enable(state)
```

---

## Ipls
Loading Ipls related files in game:  
```Lua
ChopShopCargoShip.Ipl.Load()
```
---

Removing Ipls from game:  
```Lua
ChopShopCargoShip.Ipl.Remove()
```

---

# Default values set by `bob74_ipl`
```Lua
LoadDefault = function()
	ChopShopCargoShip.Ipl.Load()
end
```

# Example: How to use in your own resources
You can handle and customize the interiors in your own resources using the exported functions:  

```Lua
Citizen.CreateThread(function()
	-- Getting the object to interact with
	ChopShopCargoShip = exports['bob74_ipl']:GetChopShopCargoShipObject()

	-- Removing the cargo ship
	ChopShopCargoShip.Ipl.Remove()
end)
```
