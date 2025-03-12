MetSys comes with some features that enhance editing scenes.

## Room Instance (editor)

The base bridge between MetSys and your game is RoomInstance node. You can find it in `addons/MetroidvaniaSystem/Nodes` folder. In editor it draws room boundaries and allows switching to neighboring scenes. You can put this node anywhere in the scene, but keep in mind that the position affects where the bounds are drawn. You should add RoomInstance to every room with assigned scene.

![](Media/EditorRoomInstance.png)

The white lines are borders of map cells, while the magenta lines mark connections to adjacent rooms. You can configure their colors in [[Database Theme|Manage#Database-Theme]]. Size of the cell is defined by **In Game Cell Size** of [[General Settings|Manage#General-Settings]].

When a room is connected to another one at the border, its scene's preview will be displayed:

![](Media/EditorPreviews.png)

If you select the RoomInstance node, you can interact with the previews. Clicking the preview will go to that scene, while preserving the current editor view.

![](Media/EditorPreviewInteractions.gif)

While MetSys tries to keep the previews up-to-date, if they get outdated for any reason, you can force-refresh them using the "Refresh Adjacent Previews" button at the top (visible when RoomInstance is selected).

![](Media/EditorAdjacentPreviews.png)

Rooms are considered connected if there is a non-wall border at either side.