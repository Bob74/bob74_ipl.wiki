
# GTA V: Franklin's house
Getting the main object to interact with the interior:  
```Lua
Franklin = exports['bob74_ipl']:GetFranklinObject()
```

## Coordinates
This interior can be found at:  

| X | Y | Z |
|-----|-----|-----|
| -4.69 | 522.28 | 174.63 |

## Object structure
```
Franklin
  +-- interiorId
  +-- Style
  |   +-- empty
  |   +-- unpacking
  |   +-- settled
  |   +-- cardboxes
  |   +-- Set(style, refresh)
  |   +-- Clear(refresh)
  +-- GlassDoor
  |   +-- opened
  |   +-- closed
  |   +-- Set(door, refresh)
  |   +-- Clear(refresh)
  +-- Details
  |   +-- flyer
  |   +-- tux
  |   +-- tshirt
  |   +-- bong
  |   +-- Enable(details, state, refresh)
  +-- LoadDefault()
```

---

## Style
Setting the interior's style:  
```Lua
Franklin.Style.Set(style, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| style| Empty and clean house | `Franklin.Style.empty` |
| | A bit of franklin's stuff | `Franklin.Style.unpacking` |
| | Fully decorated house | `Franklin.Style.settled` |
| | Franklin is moving (cardboxes everywhere) | `Franklin.Style.cardboxes` |
| refresh | Refresh the whole interior | `true` or `false` |

---

Removing the interior's style:  
```Lua
Franklin.Style.Clear(refresh)
```

## Bedroom glass door
Setting the glass door state:  
```Lua
Franklin.GlassDoor.Set(door, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| door| Door is opened | `Franklin.GlassDoor.opened` |
| | Door is closed | `Franklin.GlassDoor.closed` |
| refresh | Refresh the whole interior | `true` or `false` |

---

Removing the glass door's state:  
```Lua
Franklin.GlassDoor.Clear(refresh)
```

## Details
Enable or disable some interior related details:  
```Lua
FranklinAunt.Details.Enable(details, state, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| details |Mountain flyer on the kitchen counter | `Franklin.Details.flyer` |
| | Tuxedo suit in the wardrobe | `Franklin.Details.tux` |
| | "I <3 LS" tshirt on the bed | `Franklin.Details.tshirt` |
| | Bong on the table | `Franklin.Details.bong` |
| state | Enabled or disabled | `true` or `false` |
| refresh | Refresh the whole interior | `true` or `false` |

---

# Default values set by  `bob74_ipl`
```Lua
LoadDefault = function()
    Franklin.Style.Set(Franklin.Style.empty, false)
    Franklin.GlassDoor.Set(Franklin.GlassDoor.opened, false)
    Franklin.Details.Enable(Franklin.Details.flyer, false, false)
    Franklin.Details.Enable(Franklin.Details.tux, false, false)
    Franklin.Details.Enable(Franklin.Details.tshirt, false, false)
    Franklin.Details.Enable(Franklin.Details.bong, false, false)
    RefreshInterior(Franklin.interiorId)
end
```

# Example: How to use in your own resources
You can handle and customize the interiors in your own resources using the exported functions:  

```Lua
Citizen.CreateThread(function()
    -- Getting the object to interact with
    Franklin = exports['bob74_ipl']:GetFranklinObject()

    -- Franklin's stuff
    Franklin.Style.Set(Franklin.Style.settled, false)

    -- Closed glass door in the bedroom
    Franklin.GlassDoor.Set(Franklin.GlassDoor.closed, false)

    -- Mountain flyer on the kitchen counter
    Franklin.Details.Enable(Franklin.Details.flyer, true, false)

    -- Tuxedo suit in the wardrobe
    Franklin.Details.Enable(Franklin.Details.tux, true, false)

    -- "I <3 LS" tshirt on the bed
    Franklin.Details.Enable(Franklin.Details.tshirt, true, false)

    -- Bong on the table
    Franklin.Details.Enable(Franklin.Details.bong, true, false)

    RefreshInterior(Franklin.interiorId)
end)
```
