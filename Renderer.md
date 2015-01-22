#Renderer
The API Renderer, renders things onto other things. It can render onto the main screen in the form of boxes at the moment, but the goals and objectives for this file are clear in the readme file.
## Functions
All functions are called as Renderer.functionName(pars)

Function | Description
------------- | -------------
render(x,y,w,h) | Rasters all registered objects onto the screen within the bounds if supplied.
newShape(x,y,z, w,h, t,b,c) | Registers the shape (location, size, textcolor, bgcolor, text/char).
Shape:render() | Renders the shape object created.
Shape:show() | Shows the shape object created.
Shape:hide() | Hides the shape object created.
Shape:move(x,y) | Moves the position of the shape object created TO that location.
