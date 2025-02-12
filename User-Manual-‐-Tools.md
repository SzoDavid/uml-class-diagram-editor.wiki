# Tools

The toolbar on the left edge of the canvas provides various tools for editing, moving, adding, and removing elements in the UML class diagram editor.

## Edit Mode

In this mode, you can select elements and modify their properties in the side panel.

### Editing Connections

When selecting a connection (e.g., a generalization), initially, only a part of it is selected—such as an endpoint, a breakpoint, or a section. Clicking on it again selects the entire connection.

If a section is selected, a breakpoint can be added via the side panel, splitting the section into two separate segments.

## Move Mode

In this mode, you can move nodes or reposition the entire canvas.

### Moving Connections

- If an **endpoint** of a connection is selected and moved over a classifier node, it becomes loosely connected to it. This means the connection will always point toward the node's center, and the endpoint will appear on its edge. The connection can be detached by moving the endpoint away from the node.
- If a **section** of a connection is selected, moving it will shift its two neighboring points. If either of these points is loosely connected to a node, they will remain fixed.

## Add Mode

After selecting the `Add` tool, you can choose a node type in the side panel. Once placed on the canvas, the `Edit` tool will automatically be selected unless the '*keep adding*' checkbox is enabled.

### Adding Connections

Connections (e.g., generalizations) can be created by clicking and dragging on the canvas. The connection will be drawn between the starting point (mouse press) and the endpoint (mouse release).

- If one or both endpoints are placed over a classifier node, they will become loosely connected, ensuring the connection always points to the node's center while appearing on its edge.

## Remove Mode

Clicking on a node will remove it from the canvas.