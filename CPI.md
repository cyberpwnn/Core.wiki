#CPI
The API CPI, stands for Core Programming Interface. This api is helpful for debugging, loading dependencies, and more.
## Functions
All functions are called as CPI.functionName(pars)

Function | Second Header
------------- | -------------
requireAPI(name)  | Returns when that api is marked as loaded. This prevents lua from loading your api until that file is loaded. You can use the name of the api, or the direct path if you need to.
inf(text) | Outputs debug information to the screen, debugger, and or monitor. Displayed as *Information.
wrn(text) | Outputs debug information to the screen, debugger, and or monitor. Displayed as *Warnings.
err(text) | Outputs debug information to the screen, debugger, and or monitor. Displayed as *Errors.
vrb(text) | Outputs debug information to the screen, debugger, and or monitor. Displayed as *Verbose Information.
output(text, color) | Outputs debug information to the screen, debugger, and or monitor with the supplied color.
loadAPI(path) | Explicitly loads the api at the directed path.
unloadAPI(path) | unloads the api from the path supplied.
isLoaded(name) | returns a boolean value if the name or path is loaded or is being loaded (in the api cache).
