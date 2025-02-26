
Map editor is divided into 2 main sections: map view (right) and sidebar (left).

![](Media/EditorMapEditor.png)

Map view is where you interact with your map - draw cells, edit borders, symbols etc. Sidebar contains navigation options, various editing modes and, depending on the mode, some options.

The editor supports undo/redo. <kbd><kbd>Ctrl</kbd>+<kbd>Z</kbd></kbd> is undo, <kbd><kbd>Ctrl</kbd>+<kbd>Y</kbd></kbd>/<kbd><kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Z</kbd></kbd> is redo. Right now these shortcuts can't be changed.

![](Media/EditorUndo.gif)

## Navigation

It's important to note that the map is divided into layers. Using them is optional; they can be parallel worlds, interior sub-maps or whatever use-case you come up with. The editor properly displays a single layer, that is all cells, symbols, custom elements etc. Sometimes it's desired to see another layer at the same time, to make parallel rooms and stuff. This is what "Preview Layer" option is for - it allows to display another layer. The other layer will be translucent and some elements are omitted, but you will see general shape of the layer.

![](Media/EditorLayers.gif)

You can change current layer either on the side-bar, using <kbd>Q</kbd>/<kbd>E</kbd> keys (physical). Layers can be changed via dropdown, but only named layers can be selected this way. Double click a layer to edits its name.

![](Media/EditorLayerNames.gif)

> [!NOTE]
> Named layers can be accessed in code by using `MetSys.get_layer_by_name()`.

You can pan the map view using <kbd>Middle Mouse Button</kbd>; the Recenter View button on the sidebar moves you to `(0, 0)` in case you get lost (the canvas is infinite). In the top-left corner of the map view you can see the coordinates of the hovered cell.

There is also a zoom feature. It's very basic and simply scales the map view, but it's useful if you have high display resolution and find the map too small.

![](Media/EditorZoom.gif)

You can also zoom using <kbd><kbd>Ctrl</kbd>+<kbd>Mouse Wheel</kbd></kbd>.

## Room Layout Mode

This is the most basic mode and allows you to draw rooms with a rectangle tool. Use <kbd>Left Mouse Button</kbd> to draw a room and <kbd>Right Mouse Button</kbd> to erase. If you draw a rectangle that overlaps another room, they will be merged.

![](Media/EditorRoomLayout.gif)

Note that any modifications to a room will remove its assigned scene.

You can rearrange rooms by holding <kbd>Shift</kbd> and drag and dropping them. You can't drop a room into a space occupied by another room. Rooms moved this way will retain their scene.

![](Media/EditorRearrange.gif)

## Cell Color Mode

Mode that allows overriding the default cell color. Use <kbd>LMB</kbd> to assign the color, <kbd>RMB</kbd> to clear it (so default will be used). You can pick the color using the color picker on the sidebar or by <kbd>Ctrl</kbd>+Clicking a colored cell. You can also color the whole room at once by holding <kbd>Shift</kbd>.

![](Media/EditorCellColor.gif)

## Cell Symbol Mode

Mode that allows drawing cell symbols. A symbol may represent a save point, teleport, treasure, anything. Symbols need to be registered in the [[theme|Theme-Properties#Symbols]] first, then you can select one from the list on the sidebar or by <kbd>Ctrl</kbd>+Clicking a cell with a symbol. Use <kbd>LMB</kbd> to draw symbol, <kbd>RMB</kbd> to remove. A cell may have only a single symbol.

![](Media/EditorCellSymbol.gif)

Symbols are more useful at runtime. They can be [[assigned dynamically and automatically|Basic-Map-Features#Markers]].

## Cell Group Mode

Mode that allows assigning groups to cells. Select group ID on the sidebar, use <kbd>LMB</kbd> to assign selected group and <kbd>RMB</kbd> to unassign. Holding <kbd>Shift</kbd> will add or remove group to the whole room. Cell groups are a mean to operate on multiple cells at once. The most common use case are [[maps items that discover a portion of the world map|Basic-Map-Features#Discovering]]. A cell may belong to any number of groups.

![](Media/EditorCellGroup.gif)

Cell groups can be named just like layers and accessed with equivalent `MetSys.get_group_by_name()` method. See [[Groups and layers|Basic-Map-Features#Groups-And-Layers]] for more info and usage.

## Border Type Mode

Mode that allows changing room's borders. There are 2 default border types: wall and passage. More border types can be registered in the [[theme|Theme-Properties#Border-Textures]]. They can be doors, special barriers or narrow passages, anything. A cell's edge will be highlighted when hovering near it with the cursor. You can pick a border type from the sidebar list or by <kbd>Ctrl</kbd>+Clicking a border. Draw borders using <kbd>LMB</kbd>, remove (reset to wall) with <kbd>RMB</kbd>. You can hold and drag to draw multiple borders; useful when you want to draw them at both sides of an edge. Also holding <kbd>Shift</kbd> will set the borders for the whole room.

![](Media/EditorBorderType.gif)

## Border Color Mode

Border colors can be changed separately from the cell color. The process is the same - use picker or <kbd>Ctrl</kbd> to select color, use <kbd>LMB</kbd>/<kbd>RMB</kbd> to draw/remove color, hold <kbd>Shift</kbd> to set color for all borders in a room.

![](Media/EditorBorderColor.gif)

## Scene Assign Mode

This mode allows to assign scenes to rooms on the map. The scenes are used in the editor in the Map Viewer and at runtime for room transitions. MetSys will automatically detect enclosed rooms; click one to open a file dialog that lets you choose a scene. Only scenes from the [[designated scene directory|Manage#General-Settings]] can be selected. Rooms with scenes assigned are highlighted and hovering them will display the assigned scene name in the top-left.

![](Media/EditorSceneAssign.gif)

Scenes can also by assigned by simply dropping them on the rooms:

![](Media/EditorSceneDrag.gif)

From this view you can also create new scenes, by using the "Create New Scene" button in the bottom-left corner of the file dialog:

![](Media/EditorCreateNewScene.png)

Clicking it will open a dialog similar to Godot's own scene creation dialog:

![](Media/EditorNewDialog.png)

You can configure scene name and root node name here (by default the root is called Map). The created scene is always Node2D, and a [[RoomInstance|Godot-Editor-Integration#room-instance-editor]] is added automatically.

By default the scenes are assigned by "room name", i.e. scene path relative to map root folder, but MetSys supports scene assign via UID. Using UID allows to rename and move the scene file without breaking references and it's transparent to the user for the most part. To assign UID, simply enable this checkbox:

![](Media/EditorAssignUID.png)

When a scene has UID assigned, it will display differently in the tooltip:

![](Media/EditorUID.png)

Each scene can be assigned to a single room only. When a scene is already assigned to a room and you try to assign it to another one, the previous room assignment will be removed.

## Custom Elements Mode

In this mode you can draw custom elements, like special multi-cell markers, elevators, map labels, anything. They need to be first [[defined in the main config|Manage#General-Settings]]. Elements in the editor are drawn as rectangles, but they occupy only their top-left cell. Use <kbd>LMB</kbd> to draw an element and <kbd>RMB</kbd> on its origin cell to erase it. You can provide a custom String data that will be passed to the draw callback of the element.

![](Media/EditorCustomElements.gif)

Custom element is drawn only if a part of its area is within the drawn coordinates. Make sure the content is encompassed to avoid wrong culling. If the custom element list does not match what you defined, you can use "Refresh Custom Elements" option in the [[Manage tab|Manage]].
