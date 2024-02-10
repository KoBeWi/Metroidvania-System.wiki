Unlike in the editor, at runtime all interactions with MetSys are through code. The main code component is MetSys autoload singleton automatically added with the plugin. All interactions with the system go through the singleton, that includes methods and signals. The code is fully documented as a class called MetroidvaniaSystem. It has multiple additional components in form of preloaded scripts. Anything that doesn't have description is not intended to be called/accessed by the user (but of course it's possible if you want to do some advanced hacks).

You can check the included [example project](#sample-project) if you are unsure how to implement some things.

### Room instance (runtime)

The currently active RoomInstance node can be accessed at runtime using `MetSys.get_current_room_instance()`. It grants access to a few useful methods:
- `adjust_camera_limits(camera: Camera2D)`: Adjusts limit properties of the given camera to be within the room's boundaries.
- `get_size() -> Vector2`: Returns the size size of the room's bounding rectangle.
- `get_local_cells() -> Array[Vector2i]`: Returns the cells occupied by the room, in local coordinates, i.e. (0, 0) is the top-left coordinate. This is useful to determine shape of irregular (not-rectangle) rooms to draw stuff outside the map etc.
- `get_room_position_offset(other: RoomInstance) -> Array[String]`: Returns the difference of positions of 2 RoomInstance nodes. When changing scenes, you can use this method to teleport player to the entrance of the new room by subtracting offset between new room and old room.
- `get_neighbor_rooms() -> Array[String]`: Returns names of the rooms from cells adjacent to the current room and connected via passages. This method can be used to preload these rooms (likely in a thread) for smoother transitions.
- `get_room_position_offset(other: Node2D) -> Vector2`: By using another RoomInstance node passed as an argument, the method returns the absolute offset between two instances, based on their map coordinates. This is useful for implementing transitions.

Note that since RoomInstance is basically a singleton within MetSys; only one can be active inside scene tree. When RoomInstance enters tree, it will assign itself to MetSys and automatically remove itself when left. If you happen to have multiple room instances (which should be avoided), the newest one will have priority.