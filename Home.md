Welcome to the bob74_ipl wiki!

- Enabling multiples props at once: 
 
This:  
```Lua
        Franklin.Details.Enable(Franklin.Details.flyer, true, false)
        Franklin.Details.Enable(Franklin.Details.tux, true, false)
        Franklin.Details.Enable(Franklin.Details.tshirt, true, false)
        Franklin.Details.Enable(Franklin.Details.bong, true, false)
```
is equal to:  
```Lua
        Franklin.Details.Enable({Franklin.Details.flyer, Franklin.Details.tux, Franklin.Details.tshirt, Franklin.Details.bong}, true, false)
```