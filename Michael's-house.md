
# GTA V: Michael's house
Getting the main object to interact with the interior:  
```Lua
Michael = exports['bob74_ipl']:GetMichaelObject()
```

## Coordinates
This interior can be found at:  

| X | Y | Z |
|-----|-----|-----|
| -802.311 | 175.056 | 72.8446 |

## Object structure
```
Michael
  +-- interiorId
  +-- garageId
  +-- Style
  |   +-- normal
  |   +-- moved
  |   +-- Set(style, refresh)
  |   +-- Clear(refresh)
  +-- Bed
  |   +-- tidy
  |   +-- messy
  |   +-- Set(bed, refresh)
  |   +-- Clear(refresh)
  +-- Garage
  |   +-- scuba
  |   +-- Enable(scuba, state, refresh)
  +-- Details
  |   +-- moviePoster
  |   +-- fameShamePoste
  |   +-- planeTicket
  |   +-- spyGlasses
  |   +-- bugershot
  |   +-- Enable(details, state, refresh)
  +-- LoadDefault()
```

---

## Style
Setting the interior's style:  
```Lua
Michael.Style.Set(style, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| style | House state normal | `Michael.Style.normal` |
| | House state after the family has left | `Michael.Style.moved` |
| refresh | Refresh the whole interior | `true` or `false` |

---

Removing the interior's style:  
```Lua
Michael.Style.Clear(refresh)
```

## Bed
Setting the bed state:  
```Lua
Michael.Bed.Set(bed, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| bed | Tidy bed | `Michael.Bed.tidy` |
| | Messy bed | `Michael.Bed.messy` |
| refresh | Refresh the whole interior | `true` or `false` |

---

Removing bed's state:  
```Lua
Michael.Bed.Clear(refresh)
```

## Garage
Enable or disable some garage related details:  
```Lua
Michael.Details.Enable(scuba, state, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| scuba | Scuba gear | `Michael.Garage.scuba` |
| state | Enabled or disabled | `true` or `false` |
| refresh | Refresh the whole interior | `true` or `false` |

## Details
Enable or disable some interior related details:  
```Lua
Michael.Details.Enable(details, state, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| details | Meltdown movie poster | `Michael.Details.moviePoster` |
| | Next to Tracey's bed | `Michael.Details.fameShamePoste` |
| | Plane ticket | `Michael.Details.planeTicket` |
| | On the shelf inside Michael's bedroom | `Michael.Details.spyGlasses` |
| | Bag and cup in the kitchen, next to the sink | `Michael.Details.bugershot` |
| state | Enabled or disabled | `true` or `false` |
| refresh | Refresh the whole interior | `true` or `false` |

---

# Default values set by  `bob74_ipl`
```Lua
LoadDefault = function()
    Michael.Garage.Enable(Michael.Garage.scuba, false, true)
    Michael.Style.Set(Michael.Style.normal, false)
    Michael.Bed.Set(Michael.Bed.tidy, false)
    Michael.Details.Enable(Michael.Details.moviePoster, false, false)
    Michael.Details.Enable(Michael.Details.fameShamePoste, false, false)
    Michael.Details.Enable(Michael.Details.spyGlasses, false, false)
    Michael.Details.Enable(Michael.Details.planeTicket, false, false)
    Michael.Details.Enable(Michael.Details.bugershot, false, false)
    RefreshInterior(Michael.interiorId)
end
```

# Example: How to use in your own resources
You can handle and customize the interiors in your own resources using the exported functions:  

```Lua
Citizen.CreateThread(function()
    -- Getting the object to interact with
    Michael = exports['bob74_ipl']:GetMichaelObject()

    -- Scuba gear in the garage
    Michael.Garage.Enable(Michael.Garage.scuba, false, true)

    -- Set the house to messy (after the family left)
    Michael.Style.Set(Michael.Style.moved, false)

    -- Set the bed to messy too
    Michael.Bed.Set(Michael.Bed.messy, false)

    -- Enable Michael's movie poster upstair
    Michael.Details.Enable(Michael.Details.moviePoster, true, false)

    -- Enable Fame or Shame poster in Tracey's rorm
    Michael.Details.Enable(Michael.Details.fameShamePoste, true, false)

    -- Enable spyglasses on Michael's bedroom shelf
    Michael.Details.Enable(Michael.Details.spyGlasses, true, false)

    -- Plane tickets on the shelf in the corridor
    Michael.Details.Enable(Michael.Details.planeTicket, true, false)

    -- Put burger shots bags and cup in the kitchen
    Michael.Details.Enable(Michael.Details.bugershot, true, false)
    
    RefreshInterior(Michael.interiorId)

end)
```
