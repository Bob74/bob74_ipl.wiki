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