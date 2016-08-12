If you are not familiar with the term 'scene' in game development you can think of them as your levels.

### Variables
- [`Camera camera`](Camera)

  This scene's camera. See it's reference on how to use it.

### Functions
- `virtual void onEnter()`

   You can overload this function when writing your scene. This function is called every time Scene is set as current scene. It's called after `onExit()`

- `virtual void onExit()`

   You can overload this function when writing your scene. This function is called every time Scene this scene becomes no longer set as current. It's called before `onEnter()`.

- `virtual void update()`

   You can overload this function when writing your scene. This function is called every frame before `virtual void draw()` is called. Use this to do all your game's logic, input handling, etc.

- `virtual void draw()`

   You can overload this function when writing your scene. This function is called every frame after `virtual void update()` is called. Use this to add all the graphics to be drawn.