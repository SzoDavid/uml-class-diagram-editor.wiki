# Tools

The tools can be selected on the left edge of the canvas on the toolbar.

## Edit

In this mode, you can select tools and edit them in the side panel. 

### Editing connections

When selecting connections like generalization, at first only a part of it is selected, for example an end- or a break point or one of its sections. Clicking on it again, selects the whole connection.

If a section is selected, in the side panel a break point can be added to it, which breaks the selected section in two separate sections. 

## Move

In this mode, you can move nodes, or the entire canvas. 

### Moving connections

When moving connections like generalization, if an endpoint is selected, if its moved above a classifier node, it gets loosely connected to it, meaning the connection will always point towards the center point of the node, and the endpoint will appear on the edge of the node. This connection can be unlocked, if the endpoint is moved away from the node.

If a section of the connection is selected, moving it will move its two neighboring points. If one, or both of these points are loosely connected to a node, they wont move.

## Add 

After selecting the `Add` tool, on the side panel a type of node can be selected. After placing it on the canvas, the `Edit` tool will be selected, unless the '*keep adding*' checkbox is selected.

### Adding connections

Placing connections like generalization, can be achieved by dragging on the canvas. The connection will appear between the point where the mouse button was pressed down, and where it's been released. If one (or both) of these points were above a classifier node, it gets loosely connected to it, meaning the connection will always point towards the center point of the node, and the endpoint will appear on the edge of the node.

## Remove 

When clicking on a node, it will be removed from the canvas.