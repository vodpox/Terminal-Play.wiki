In Terminal Play Graphics class is responsible for putting text in the terminal window and refreshing it. You use it for everything you draw.

Please remember that text formatting on Windows is not possible at this time!

### Functions

- `int getTerminalSizeX()`

   return terminal size along X axis (number of columns in the terminal).

- `int getTerminalSizeY()`

   return terminal size along Y axis (number of rows terminal).

- `void addToWorld(int x, int y, std::string text)`

  Takes coordinates and text. It will print the text starting from given coordinates. Uses world coordinates.

- `void addToScreen(int x, int y, std::string text)`

  Takes coordinates and text. It will print the text starting from given coordinates. Uses screen coordinates (given coordinates + current [Scene's](Scene) [Camera](Camera) coordinates).


- `void addToScreen(int x, int y, std::string text, Camera * camera)`

  Takes coordinates and text. It will print the text starting from given coordinates. Uses screen coordinates (given coordinates + given [Camera's](Camera) coordinates).

- `void setFormat(Format format)`

  Adds given [Format](Format). Formats that you add will give various effects to printed text.

- `void unsetFormat(Format format)`

  Removes given [Format](Format).

- `void resetFormat()`

  Removes all [Formats](Format) that have been added.

- `void setCamera(Camera * camera)`

  Sets which [Camera](Camera) should be used to render next frame.