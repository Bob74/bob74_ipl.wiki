
# DLC Bikers: Document forgery office

Getting the main object to interact with the interior:  
```Lua
DocumentForgery = exports['bob74_ipl']:GetDocumentForgeryObject()
```
---

## Coordinates
This interior can be found at:

| X | Y | Z |
|-----|------|------|
| 1165.0 | -3196.6 | -39.01306 |

## Interior Ipls
Loading Ipls related files in game:  
```Lua
DocumentForgery.Ipl.Interior.Load()
```

---

Removing Ipls from game:  
```Lua
DocumentForgery.Ipl.Interior.Remove()
```

## Style
Setting the interior's style:  
```Lua
DocumentForgery.Style.Set(style, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| style | None, basic or upgraded | `DocumentForgery.Style.basic` or `DocumentForgery.Style.upgrade` |
| refresh | Refresh the whole interior | `true` or `false` |

---

Removing the interior's style:  
```Lua
DocumentForgery.Style.Clear()
```

## Equipment
Setting the office equipments:  
```Lua
DocumentForgery.Equipment.Set(eqpt, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| eqpt | None, basic or upgraded | `DocumentForgery.Equipment.none` or `DocumentForgery.Equipment.basic` or `DocumentForgery.Equipment.upgrade` |
| refresh | Refresh the whole interior | `true` or `false` |

---

Removing the interior's style:  
```Lua
DocumentForgery.Style.Clear()
```

## Security
Setting the security:  
```Lua
DocumentForgery.Security.Set(security, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| security | Basic or upgraded | `DocumentForgery.Security.basic` or `DocumentForgery.Security.upgrade` |
| refresh | Refresh the whole interior | `true` or `false` |

---

Removing the security:  
```Lua
DocumentForgery.Security.Clear()
```

## Details
Enable or disable some interior related details:  
```Lua
DocumentForgery.Details.Enable(details, state, refresh)
```

|Parameter | Description |Valid values |
|-----|------|------|
| details  | Papers, pencils | `DocumentForgery.Details.production` |
| | Printers, shredders | `DocumentForgery.Details.furnitures` |
| | Pizza boxes, cups | `DocumentForgery.Details.clutter` |
| | Chair at a desk | `DocumentForgery.Details.chair1`, `DocumentForgery.Details.chair2`, `DocumentForgery.Details.chair3`, `DocumentForgery.Details.chair4`, `DocumentForgery.Details.chair5`, `DocumentForgery.Details.chair6`, `DocumentForgery.Details.chair7` |
| state | Enabled or disabled | `true` or `false` |
| refresh | Refresh the whole interior | `true` or `false` |


# How to use in your own resources
You can handle and customize the interiors in your own resources using the exported functions:  

```Lua
Citizen.CreateThread(function()
    -- Getting the object to interact with
        DocumentForgery = exports['bob74_ipl']:GetDocumentForgeryObject()

    -- Loading Ipls
        DocumentForgery.Ipl.Interior.Load()

    -- Setting the style
        DocumentForgery.Style.Set(DocumentForgery.Style.basic, false)
    
    -- Setting the equipments
        DocumentForgery.Style.Set(DocumentForgery.Equipment.basic, false)

    -- Setting the security
        DocumentForgery.Security.Set(DocumentForgery.Security.basic, false)

    -- Enabling details
        DocumentForgery.Details.Enable(DocumentForgery.Details.production, true, false)
        DocumentForgery.Details.Enable(DocumentForgery.Details.production, true, false)
        DocumentForgery.Details.Enable(DocumentForgery.Details.setup, true, false)
        DocumentForgery.Details.Enable(DocumentForgery.Details.clutter, true, false)
        -- Adding the chairs
            DocumentForgery.Details.Enable({
                    DocumentForgery.Details.chair1,
                    DocumentForgery.Details.chair2,
                    DocumentForgery.Details.chair3,
                    DocumentForgery.Details.chair4,
                    DocumentForgery.Details.chair5,
                    DocumentForgery.Details.chair6,
                    DocumentForgery.Details.chair7,				
                }true, false)

    -- Refreshing the interior to the see the result
        RefreshInterior(DocumentForgery.interiorId)
end)
```
