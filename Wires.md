* Need Resize start, resize, end event handlers. So that magnets can be updated.
* Resize and Point control events should also trigger align and distribute indexe updates*
* Maybe have a generalised start/action/end Handler interface, with a "type". Where type is drag, resize etc.
* Drag and Attribute change interfere with each other, especially with batch - which can cause the same action to happen twice. timestamps at the end of drag can allow attribute change to shortcut this. I think we can make a base class of drag and attribute handlers that does this out of the box. Probably add a helper method os that it auto subscribes all 4 handler methods, and possible handles removal too.
* Point controls that change the shape of the shape should disconnect all magnets, so they can be destroyed and recreated. user will need to manually add the connections back.
* get/set Location(double, double) for better change support.