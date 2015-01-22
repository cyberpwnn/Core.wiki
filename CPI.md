#CPI
The API CPI, stands for Core Programming Interface. This api is helpful for debugging, loading dependencies, and more.
## Functions
All functions are called as CPI.functionName(pars)

Function | Description
------------- | -------------
requireAPI(name)  | Returns when that api is marked as loaded. This prevents lua from loading your api until that file is loaded. You can use the name of the api, or the direct path if you need to. For more information on loading apis, check out [[Requiring Libraries|Requiring Libraries]].
onStart(f) | Executes f() when the CPI finishes loading and starting up.
onStop(f) | Executes f() when the CPI stops running.
onCrash(f) | Executes f(e) when the CPI Crashes, returning a table of strings (bummers)
object(o) | Returns an empty object, used for plugging it back in. If you supply the object created, however, it will return a self object with the object supplied. Check out [[Objective Functionality|Objective Functionality]].
output(text, color) | Outputs debug information to the screen, debugger, and or monitor with the supplied color.
inf(text) | Outputs as *Information.
wrn(text) | Outputs as *Warnings.
err(text) | Outputs as *Errors.
vrb(text) | Outputs as *Verbose Information.
loadAPI(path) | Explicitly loads the api at the directed path.
unloadAPI(path) | unloads the api from the path supplied.
isLoaded(name) | returns a boolean value if the name or path is loaded or is being loaded (in the api cache).
getPath() | returns the current core path loaded. Typically set to "/core". Its in the startup file
