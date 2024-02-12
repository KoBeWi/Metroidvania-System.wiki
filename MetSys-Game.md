MetSysGame is a script to use for your main game scene. It provides map management and can automatically track player position. If you call `set_player()`, the provided Node2D will be used for `MetSys.set_player_position()` called at the end of every physics frame. `load_room()` allows to load a new map and add it to scene tree. If previous map already exists, it's automatically removed before the new one is loaded. You can use scene name (located in the map root folder) or an absolute path to the scene. There is also `add_module()` method that adds a module to your Game. Modules do not require additional setup.

The script is located at `Template/Scripts/MetSysGame.gd` inside the addon's folder. The aforementioned modules are located in `Modules` directory.

### Room Transitions module

Listens for `room_changed` signal and automatically changes scenes and moves the player to a correct position. For example if you exit a room to the right, the module will load the connected scene and teleport the player on the left side of the entered room.

Call `add_module("RoomTransitions.gd")` in your Game script to include the module.

### Passage Automapper module

Tracks the player position and automatically adds passages that don't exist on the original map. Whenever you cross a border that's marked as a wall, this module will add a CellOverride that changes the border to a passage.

Call `add_module("PassageAutomapper.gd")` in your Game script to include the module.