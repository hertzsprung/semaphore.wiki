Welcome to the semaphore wiki!

# The world

The world is a (mostly) 2D grid of tiles.
A tile is unit rectangle (1×1 in size).
We identify a tile using (x,y) coordinates in the world coordinate space.
The world is rendered to device space using [cairo's transformation matrix](http://cairographics.org/manual/cairo-Transformations.html).

Mapping mouse event to the world

The device coordinates of click events must be translated to world coordinate space using [cairo_device_to_user()](http://cairographics.org/manual/cairo-Transformations.html#cairo-device-to-user)