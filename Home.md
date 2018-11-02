Welcome to the bob74_ipl wiki!

- Refresh interior:

False by default


- Enabling multiples props at once: 
 
This:  
```Lua
        Franklin.Details.Enable(Franklin.Details.flyer, true)
        Franklin.Details.Enable(Franklin.Details.tux, true)
        Franklin.Details.Enable(Franklin.Details.tshirt, true)
        Franklin.Details.Enable(Franklin.Details.bong, true)
```
is equal to:  
```Lua
        Franklin.Details.Enable({Franklin.Details.flyer, Franklin.Details.tux, Franklin.Details.tshirt, Franklin.Details.bong}, true)
```


You can enable/disable multiple details at once using tables (`{detail1, detail2, etc.}`):  
ie: Enabling weed on the tables, ceiling and the chairs at once:
```Lua
BikerWeedFarm.Details.Enable({BikerWeedFarm.Details.production, BikerWeedFarm.Details.drying, BikerWeedFarm.Details.chairs}, true, false)
```