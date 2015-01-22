#Event
The API Event, grants the ability to objectively create your own events, and call them when you need to. Other libraries can call them simply.
## Functions
All functions are called as Event.functionName(pars)

Function | Description
------------- | -------------
newEvent(name) | Creates a new event object with name
Event:call(...) | Calls the event to all, with the pars (...)
pull(name, f) | Schedules f() to be called when name is called
callEvent(name, ...) | Explicitly calls name with the pars (...)