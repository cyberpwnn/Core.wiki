#Objective Functionality
There are many times when there is a need for multiple instances of the same functionality with slight differences. In this case, there is always the option of using objective functionality. Here is a typical example using the [[CPI Library|CPI]].

This is an example object
```lua
local Object = CPI.object() --Initialize an empty object for use.

function newObject(par1, par2)
  local self = CPI.object(Object) --Link the object created above for use in this function, this is the constructor
  self.par1 = par1 --Store par1 into the self object for later use  
  self.par2 = par2 --Store par2 into the self object for later use
  self.var1 = "Anything you want"

  return self --This returns the self object. This is required
end

function Object:example1(s) -- Object:name() is required for a function otherwise set as name()
  print(s.. " and par1 is " .. self.par1) -- Looks up the specific object variable.
end
```

This is an example use for this object
```lua
local ex1 = newObject("hello 1", 4) --Create object and store it in ex1
local ex2 = newObject("hello 2", false) --Create another object and store it in ex2

ex1:example1("Test") --Outputs "Test and par1 is hello 1"
ex2:example1("Testing") --Outputs "Testing and par1 is hello 2"
```