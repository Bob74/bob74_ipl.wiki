
# DLC Bikers: Counterfeit cash factory

Getting the main object to interact with the interior:  
```Lua
Counterfeit = exports['bob74_ipl']:GetCounterfeitObject()
```
---

## Coordinates
This interior can be found at:

| X | Y | Z |
|-----|------|------|
| 1121.897 | -3195.338 | -40.4025 |

## Interior Ipls
Loading Ipls related files in game:  
```Lua
Counterfeit.Ipl.Interior.Load()
```
---

Removing Ipls from game:  
```Lua
Counterfeit.Ipl.Interior.Remove()
```

## Printer
Setting the printers:  
```Lua
Counterfeit.Printer.Set(printer, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| printer | No printers | `Counterfeit.Printer.none` |
| | Basic printers (stopped) | `Counterfeit.Printer.basic` |
| | Basic printers (working) | `Counterfeit.Printer.basicProd` |
| | Upgraded printers (stopped) | `Counterfeit.Printer.upgrade` |
| | Upgraded printers (working) | `Counterfeit.Printer.upgradeProd` |
| refresh | Refresh the whole interior | `true` or `false` |

---

Removing the printers:  
```Lua
Counterfeit.Style.Clear()
```

## Security
Setting the security:  
```Lua
Counterfeit.Security.Set(security, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| security | Basic or upgraded | `Counterfeit.Security.basic` or `Counterfeit.Security.upgrade` |
| refresh | Refresh the whole interior | `true` or `false` |

---

Removing the security:  
```Lua
Counterfeit.Security.Clear()
```

## Dryers from 1 to 4
**This documentation uses Dryer1 as example.** *Replace `Dryer1` with `Dryer2`, `Dryer3` or `Dryer4` to set another dryer.*

Setting up a dryer:  
```Lua
Counterfeit.Dryer1.Set(dryer, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| dryer | None | `Counterfeit.Dryer1.none` |
| | Working | `Counterfeit.Dryer1.on` |
| | Stopped | `Counterfeit.Dryer1.off` |
| | Opened | `Counterfeit.Dryer1.open` |
| refresh | Refresh the whole interior | `true` or `false` |


## Details
Enable or disable some interior related details:  
```Lua
Counterfeit.Details.Enable(details, state, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| details | Brown chairs at the end of the room | `Counterfeit.Details.chairs` |
| | Money cutting machine | `Counterfeit.Details.cutter` |
| | Paper, counting machines | `Counterfeit.Details.furnitures` |
| | Piles of 10$ bills behing counting machine (right) | `Counterfeit.Details.cash10a` |
| | Piles of 10$ bills behing counting machine (middle) | `Counterfeit.Details.cash10b` |
| | Piles of 10$ bills behind counting machine(left) | `Counterfeit.Details.cash10c` |
| | 10$ bills being processed on the tables | `Counterfeit.Details.cash10d` |
| | Piles of 20$ bills behing counting machine (right) | `Counterfeit.Details.cash20a` |
| | Piles of 20$ bills behing counting machine (middle) | `Counterfeit.Details.cash20b` |
| | Piles of 20$ bills behind counting machine(left) | `Counterfeit.Details.cash20c` |
| | 20$ bills being processed on the tables | `Counterfeit.Details.cash20d` |
| | Piles of 100$ bills behing counting machine (right) | `Counterfeit.Details.cash100a` |
| | Piles of 100$ bills behing counting machine (middle) | `Counterfeit.Details.cash100b` |
| | Piles of 100$ bills behind counting machine(left) | `Counterfeit.Details.cash100c` |
| | 100$ bills being processed on the tables | `Counterfeit.Details.cash100d` |
| state | Enabled or disabled | `true` or `false` |
| refresh | Refresh the whole interior | `true` or `false` |


# How to use in your own resources
You can handle and customize the interiors in your own resources using the exported functions:  

```Lua
Citizen.CreateThread(function()
    -- Getting the object to interact with
        Counterfeit = exports['bob74_ipl']:GetCounterfeitObject()

    -- Loading Ipls
        Counterfeit.Ipl.Interior.Load()

    -- Setting the printers
        Counterfeit.Printer.Set(Counterfeit.Printer.basicProd, false)
    
    -- Setting the security
        Counterfeit.Security.Set(Counterfeit.Security.basic, false)

    -- Setting the dryers
        Counterfeit.Dryer1.Set(Counterfeit.Dryer1.on, false)
        Counterfeit.Dryer2.Set(Counterfeit.Dryer2.off, false)
        Counterfeit.Dryer3.Set(Counterfeit.Dryer3.open, false)
        Counterfeit.Dryer4.Set(Counterfeit.Dryer4.on, false)
        
    -- Enabling details
        Counterfeit.Details.Enable(Counterfeit.Details.chairs, true, false)
        Counterfeit.Details.Enable(Counterfeit.Details.furnitures, true, false)

    -- Refreshing the interior to the see the result
        RefreshInterior(Counterfeit.interiorId)
end)
```
