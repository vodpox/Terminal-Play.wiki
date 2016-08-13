Game is the object that unifies various parts of the game (Like scenes, input handler, graphics handler, etc). This object is also responsible for the main loop of the game.

### Members

- [`Graphics graphics`](Graphics)

   Handles the graphics drawing for the game. Check it's reference for details.

- [`Input input`](Input)

  Handles the input for the game. Check it's reference for details.

### functions

- `void setScene(Scene *scene)`

  Sets the given scene as current, calls `onExit()` and `onEnter()` for appropriate scenes. Current scenes are the ones that get their `update()` and `draw()` functions used.

desc

- `void loop()`

  Starts the main game loop. Usually called from the `main()` function after creating the scenes. Make sure to use `setScene(Scene *scene)` before calling this function!

desc

- `void quit()`

  Quits the game after the frame it's called.