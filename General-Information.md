Unlike in the editor, at runtime all interactions with MetSys are through code. The main code component is MetSys autoload singleton automatically added with the plugin. All interactions with the system go through the singleton, that includes methods and signals. The code is fully documented as a class called MetroidvaniaSystem. It has multiple additional components in form of preloaded scripts. Anything that doesn't have description is not intended to be called/accessed by the user (but of course it's possible if you want to do some advanced hacks).

You can check the included [example project](#sample-project) if you are unsure how to implement some things.

### Saving and loading MetSys runtime data

MetSys comes with a simple save system that allows you to serialize its runtime data. Stored things include:
- discovered cells
- registered storable objects
- stored objects
- custom markers
- cell override data (however if you created cells with Map Builder, you need to store their coords yourself if you want to modify/destroy them in the future)

This means that you don't need to worry about keeping the data of runtime MetSys operations, the system does it for you. To obtain the data, use `MetSys.get_save_data()`. It returns a Dictionary with the aforementioned contents. You need to save it yourself, e.g. using `store_var()`, `var_to_str()` or by adding it to your own save system. Note that using JSON is not recommended, because the data contains Godot's native types and integers.

To restore the data use `MetSys.set_save_data()`, passing the saved Dictionary. It will restore all discovered cells, stored objects etc. If you give empty Dictionary (default), the data will be cleared. When starting a new game session, you should always call `MetSys.reset_state()` and `MetSys.set_save_data()`. The former will reset the singleton to make sure player position and other variables are properly cleared. The latter will initialize the save data; you should always call it if you want to use save data, as otherwise the data is `null`.

### Room instance (runtime)

The currently active RoomInstance node can be accessed at runtime using `MetSys.get_current_room_instance()`. It grants access to a few useful methods:
- `adjust_camera_limits(camera: Camera2D)`: Adjusts limit properties of the given camera to be within the room's boundaries.
- `get_size() -> Vector2`: Returns the size size of the room's bounding rectangle.
- `get_local_cells() -> Array[Vector2i]`: Returns the cells occupied by the room, in local coordinates, i.e. (0, 0) is the top-left coordinate. This is useful to determine shape of irregular (not-rectangle) rooms to draw stuff outside the map etc.
- `get_room_position_offset(other: RoomInstance) -> Array[String]`: Returns the difference of positions of 2 RoomInstance nodes. When changing scenes, you can use this method to teleport player to the entrance of the new room by subtracting offset between new room and old room.
- `get_neighbor_rooms() -> Array[String]`: Returns names of the rooms from cells adjacent to the current room and connected via passages. This method can be used to preload these rooms (likely in a thread) for smoother transitions.
- `get_room_position_offset(other: Node2D) -> Vector2`: By using another RoomInstance node passed as an argument, the method returns the absolute offset between two instances, based on their map coordinates. This is useful for implementing transitions.

Note that since RoomInstance is basically a singleton within MetSys; only one can be active inside scene tree. When RoomInstance enters tree, it will assign itself to MetSys and automatically remove itself when left. If you happen to have multiple room instances (which should be avoided), the newest one will have priority.