#Filesystem
The API Filesystem, allows the use of file manipulation with a few perks such as auto-closing with the help of the CPI event system, plus some tools that make file manipulation much easier.
## Functions
All functions are called as Filesystem.functionName(pars)

Function | Description
------------- | -------------
open(location, mode) | Opens the file at location with the mode mode.
File:write(s) | Writes s to the object File
File:writeLine(s) | Writes the line s to the object File
File:read() | Reads the entire file of File
File:readLine() | Reads a line of File
File:flush() | Flush Saves the file File
File:close() | Closes the file File