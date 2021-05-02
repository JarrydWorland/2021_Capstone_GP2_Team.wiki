Like many other rogue-like / rogue-lite games, our game will be featuring a top-down camera, with an angle similar to many 2d role playing games such as the older final fantasy games, and Pokemon. Our reasoning behind this camera perspective is that it is very common for the rogue like genre, arguably dating back to the original Rogue game (if you consider ascii graphics to be a top-down camera), primarily one of our heavy inspirations The Binding of Isaac also has this type of camera.

# Focus

Rather than following the player as they move around the room, the camera will focus on the room the player is currently in, and will stay frozen focused on the center of the room. As the player navigates between rooms the camera will follow by snapping to the room the player changes too. For larger sized rooms, the camera can also adjust its "height" by zooming out, this ensures the entire room is always in frame.

# Smoothing

If the camera was to instantly snap to a new room after the player navigates through the environment, it would be quite jarring. To address this we smooth the camera movements. This has two advantages. The first is that it solves the jarring nature of the camera movements, it is a lot easier to make sense of where the camera is taking you. The second is that it acts as room transition animation by smoothing in the direction of the door the player entered, meaning if the player travels East the camera will fling east and the player will emerge from the West door of the new room.

