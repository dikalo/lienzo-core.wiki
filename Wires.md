* Need Resize start, resize, end event handlers. So that magnets can be updated.
* Resize and Point control events should also trigger align and distribute indexe updates*
* Maybe have a generalised start/action/end Handler interface, with a "type". Where type is drag, resize etc.
* Point controls that change the shape of the shape should disconnect all magnets, so they can be destroyed and recreated. user will need to manually add the connections back.