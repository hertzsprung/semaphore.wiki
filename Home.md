Welcome to the semaphore wiki!

# The world

The world is a (mostly) 2D grid of tiles.  A tile is unit rectangle (1×1 in size).  We identify a tile using (x,y) coordinates in the world coordinate space.  The world is rendered to device space using [cairo's transformation matrix](http://cairographics.org/manual/cairo-Transformations.html).

## Layers
To handle graded junctions, we might need two layers of tiles.  That way, we could even add >2 layers for even fancier junctions.  When a train is going to move to a new tile, it must check all layers.  When rendering, each layer will replot the tile so that the trains underneath are partially obscured.

## Game time
The timer maintains a list of future actions that need to occur at a specified time.  Game time is measured in *ticks*.  A *multiplier* is used to convert from real time to game time.  A multiplier value of one means one tick is equivalent to one millisecond.  Game time may start at any specified value.

# Action list
All unexecuted actions before or at the current game time are executed in chronological order.  If multiple actions occur at exactly the same time, the order in which they are invoked is undefined.  An action function might want to know:
- the sem_heap_entry itself (which contains the time and context)
- the sem_heap, so that it can add further actions to the list
- the time that the action_list was executed

## Freeing `sem_heap_entries`
`sem_heap_execute()` is responsible for destroying actions.  For now, just use a `bool` to indicate whether `sem_heap_execute()` should `free()` `sem_heap_entries`.  Later, we could use a NULLable function pointer if we need to do custom destruction (of nested objects in the action context, for example).

This is fine except that we can't share contexts between actions.  For example, a `train_action_context` should be passed from one action to the next (on successive moves, for example) so we don't want to destroy and create new contexts for every action.

Instead, let's have `sem_action_list_execute()` set `action->destroyable = true` before calling the action function.  If the action function wants to mutate the action and add it back to the heap, it should set `action->destroyable = false` (or, better yet, we could make `sem_heap_insert()` do this for us).  After the action function has returned, `sem_action_list_execute()` checks to see if  `action->destroyable` is still true and, if so, calls action->free function pointer to free any children, then free()s the action itself.  Mutations to the action must not involve changing pointer references otherwise we could create a memory leak.  

# Input
## Mouse events
Assuming for now the whole of the screen is given to rendering the world (no floating dialog windows etc)

A mouse event may be an interaction with:
- a train
- a tile (points, signals, etc)

We should fire the input event on mouse up, not mouse down.  That way, we could let the user cancel an erroneous click by pressing Esc.

The device coordinates of click events must be translated to world coordinate space using [cairo_device_to_user()](http://cairographics.org/manual/cairo-Transformations.html#cairo-device-to-user)

Once we know which tile has been clicked, we must query each handler in our input handler list asking if it wishes to handle the event.  Our input handler list should be: `[train_input_handler, tile_input_handler]` because, if a train occupies a tile, we assume the user wants to interact with the train rather than the tile itself.

In the future, we should detect drag vs click if the mouse moves too far from its original position while the button is down.

`sem_input_event`
 - time (game time)
 - type (just a positive number to represent a primary/secondary/tertiary action, could correspond to l/m/r mouse button for example)
 - (x,y) coord of tile

1. translate keyboard/mouse input into something more abstract (primary/secondary/tertiary action) depending on mouse button/key/modifiers
2. translate into a meaningful action in the game world (model with a sem_action?)

- may wish to do nothing (if the tile doesn't have a train on it)
- may wish to change the train state
- may wish to insert an action onto the heap


# Trains
A train may be moving or not.  In our first iteration, we will let the user click on the train to start or stop it.  The click event is passed to the train_input_handler which modifies the `sem_train.moving` flag.  When the train action is executed, it checks this flag.  If the train is moving, it adds another action to the heap.

## Crashes
Happens when either
- two cars occupy the same tile
- two adjacent cars of one train and two adjacent cars of another occupy the same point shared by a 2x2 square of tiles (for when tracks cross diagonally)

Any time any train moves it must check if it has collided with any other train.  This isn't especially scalable but, for example, with 100 moving trains that's 100*100=10000 collision detections which is probably still fast enough.

Once two trains have crashed the no longer move.  In the original RailPro this was game over but I don't think that should be mandatory in semaphore.

## Movement
When a train movement occurs we must find out what the train's new direction is.  The train must ask the underlying track what its new direction should be.

More thoughts: this takes care of regular track and points.  We could use a similar technique for signals changing a train's speed.  Also need to think about buffer stops etc.