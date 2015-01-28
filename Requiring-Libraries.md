#Requiring Libraries
Sometimes you will need apis that are sure to be loaded, but since they are loaded in alphabetical order, you may need to wait for the unit to be loaded before your code is loaded. For example if you have a file named FileA and you require FileB.someFunction(), your out of luck, unless you use CPI.requireAPI("FileB"), you will be stuck in some errors. FileB is loaded after your file is loaded, which is already causing errors because it cant find FileB

Using the RequireAPI function, you wont have any trouble. CPI will force your program to yield to the file you require. Once that file is loaded, it is removed from the load cache, and returns that function, allowing CPI to resume loading your file.

/not/in/core/lib/directory/fileA
``` lua
-- This file will never be loaded by core unless it is required by another file.
function test(n)
  print(tostring(n))
end
```

/core/lib/fileB
``` lua
 -- This will load that fileA FIRST, BEFORE this file
CPI.require("/not/in/core/lib/directory/fileA") -- Waiting for fileA

fileA.test("jello")
```