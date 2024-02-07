MetSys comes with some features that enhance editing scenes.

### Room Instance (editor)

The base bridge between MetSys and your game is RoomInstance node. You can find it under Nodes in MetroidvaniaSystem addon folder. It provides two-fold functionality: allows to identify the current room when it's visited in game and draws room boundaries in the editor. You can put this node anywhere in the scene, but keep in mind that the position affects where the bounds are drawn. You should add RoomInstance to every room with assigned scene.

![](Media/EditorRoomInstance.png)

The white lines are borders of map cells, while the magenta lines are mark connections to adjacent rooms. You can configure the colors in [Database Theme](#database-theme). Size of the cell is defined by In Game Cell Size of [General Settings](#general-settings).

When a room is connected to another one at the border, it's scene's preview will be displayed:

![](Media/EditorPreviews.png)

If you select the RoomInstance node, you can interact with the previews. Clicking the preview will go to that scene, while preserving the current editor view.

![](Media/EditorPreviewInteractions.gif)

While MetSys tries to keep the previews up-to-date, if they get outdated for any reason, you can force refresh them using the Refresh Adjacent Previews button at the top (visible when RoomInstance is selected).

![](Media/EditorAdjacentPreviews.png)
