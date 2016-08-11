Hello! In this tutorial we will be creating a simple demo with Terminal Play. Ready? Lets go!

## Before we start
First of all, make sure that you have Terminal play installed. You can find instructions on how to do it [here](Installing) or in the README.md file.

## Setting up the project
At this time Terminal Play doesn't have any CLI helper. This means that we will have to set up our project be hand. But don't worry! It's really simple.

First, let's copy empty project from examples that come together with the source code. Remember that you'll probably want to modify directories to better suit you! (this example assumes that you have cloned Terminal play into your home folder and want to put your new project into `~/Projects/` directory).

```
$ mkdir Projects
$ cp -r Terminal-Play/examples/empty Projects/project\ name
$ cd project\ name
```

Now all we need to do is change makefile to address that we changed project's directory.
Change this line
```
LDFLAGS = -I ../../src -L../../build -lterminalplay
```
Into this (or something similar according to where you cloned Terminal Play):
```
LDFLAGS = -I $$HOME/Terminal\ Play/src -L $$HOME/Terminal\ Play/build -lterminalplay
```

Now, let's make sure you did everything correctly:
```
$ make
$ ./game
```

If your terminal becomes blank, congratulations! You just set up your first Terminal Play project. Press ctrl+c to close the program.

## Getting  familiar with code that's already there

Let's see what's included in the empty project. First you might want to open Makefile although you'll probably won't have to change it. These are instructions that `make` follows when we build our game.

Now let's inspect `main.cpp`.

First we include `Game.h`. This enables us to create Game object. We use this object's pointer to get various information like terminal's size and input. We also use it to add characters to the screen. We'll see this in action when we'll start to write our own code.
```C++
#include "Game.h"
```

Then we create scene object. These represent some kind of your game state like 'level1', 'main menu' or 'fancy cutscene'.
```C++
class EmptyScene : public tplay::Scene {
	/* scene code */
}
```

Inside the scene we have a few public members. First one is game object's pointer. Without that it wouldn't be possible to properly use engine's features. Note that we are using namespace `tplay::` everywhere. Of course you can also include the namespace and omit this bit of code everywhere.
```C++
class EmptyScene : public tplay::Scene {
	public:
		tplay::Game *game;
		// ...
}
```

After that we have an empty constructor.
```C++
class EmptyScene : public tplay::Scene {
	public:
		// ...
		EmptyScene(tplay::Game &game) : game(&game) {}
		// ...
}
```

And last members are two functions: 'update' and 'draw'. You'll see how these are used when we start writing code.
```C++
class EmptyScene : public tplay::Scene {
	public:
		// ...
		void update() {
			// Called once per frame. Use to get input, move player, etc.
		}
		
		void draw() {
			// Called after update(). Use only for drawing.
		}
}
```

And finally we have our main function. In it we create all the objects we need, set the current scene and start the game loop.
```C++
int main() {
	tplay::Game game;         // Create game object
	EmptyScene scene(game);   // Create scene object
	game.setScene(&scene);    // Set our scene as current running scene
	game.loop();              // Start game loop
	return 0;
}
```

## Writing simple demo

Let's convert this empty project into something similar to simple demo example that is included with the source code. You might want to rename your scene into something other than 'EmptyScene' ;)

We'll start off by including `Input.h` and `Graphics.h`. These will let us use Input and Graphics features of the Framework much more easily (alternatively you could use Game object for everything but the code would get very ugly pretty fast).
```C++
#include "Input.h"
#include "Graphics.h"
```

### Adding player and UI

First feature that we'll add to this game is the player. Start off by adding two `int`s to the scene that will represent player's coordinates.
```C++
class EmptyScene : public tplay::Scene {
	public:
		tplay::Game *game;
		ExampleScene(tplay::Game &game) : game(&game) {}
		
		// Player's coordinates
		int x = 5;
		int y = 5;
		
		// ...
}
```

We should add a way to control our character. Let's use arrow keys for that. We could also make the game quit if player presses q since we are writing input handling.

For checking if some button was pressed well use `bool isButtonDown(tplay::Keyboard)` function from `game->input`. The only parameter it takes is of type `tplay::Keyboard`. That is the key that we want to check. Check the [API reference](Reference) for more information.

To quit the game we'll use `game`'s function `void quit()`. As you can guess it'll just quit the game. To move the player we'll just manipulate the two `int`s we created before.

```C++
class ExampleScene : public tplay::Scene {
	public:
		tplay::Game *game;
		ExampleScene(tplay::Game &game) : game(&game) {}
		
		// Player's coordinates
		int x = 5;
		int y = 5;
		
		void update() {
			// Get input. Arrow keys to move up and down, q quits game.
			if (game->input.isButtonDown(tplay::Keyboard::UP_ARROW)) {
				y++;
			}
			else if (game->input.isButtonDown(tplay::Keyboard::DOWN_ARROW)) {
				y--;
			}
			else if (game->input.isButtonDown(tplay::Keyboard::LEFT_ARROW)) {
				x--;
			}
			else if (game->input.isButtonDown(tplay::Keyboard::RIGHT_ARROW)) {
				x++;
			}
			else if (game->input.isButtonDown(tplay::Keyboard::Q)) {
				game->quit();
			}
		}
		// ...
}
```

If you would build and run the project now (by running `make` and then `./game`) you could use q to quit but wouldn't see the player. This is because we didn't draw anything yet with the  coordinates that we have. Let's do that just now by using `void addToWorld(int, int, std::string)` function from `game->graphics`.

The first two parameters are world coordinates where first letter of our text will be placed. Third parameter is the text (single character in our case). Please note that currently this text is can't be escaped so you can't write special characters but this functionality is planned in near future.

Make sure to add it in draw() function or else it might not work properly!
```C++
class ExampleScene : public tplay::Scene {
	public:
		// ...
		void update() {
			// ...
		}
		
		void draw() {
			// Player
			game->graphics.addToWorld(x, y, "@");
		}
};
```

If you try  the game now you should see a moving @ symbol which represents our player. You can also see that it starts in the 5th column from the left and 5th row from the bottom - this demonstrates how the camera works. Since we didn't move it it's at (0:0). One thing that we could do is to center the camera on player. If we add this right now it will seem like the player is just stuck in the middle and not moving. That is because we don't have anything else drawn on the screen! We'll take care of that in the upcoming part of this tutorial named 'fancy graphics'.

To center the camera we'll use three functions from `game->graphics`: `int getTerminalSizeX()`, `int getTerminalSizeY()` and `void setCameraCoordinates(int, int)`. These are pretty self-explanatory.

```C++
class ExampleScene : public tplay::Scene {
	public:
		// ...
		
		void draw() {
			// Centre camera on player
			game->graphics.setCameraCoordinates(x - (game->graphics.getTerminalSizeX() / 2), y - (game->graphics.getTerminalSizeY() / 2));
			
			// Player
			game->graphics.addToWorld(x, y, "@");
		}
};
```

Last thing that we will add is UI. It's pretty simple to do that by using `void addToScreen(int, int, std::string)` from `game->graphics`. It uses cameras coordinates rather than world's. This means that text at (0, 0) will always be drawn from the bottom left corner of the screen.

Here we also use `int getTerminalSizeX()` from `game->graphics` to get the width of our terminal so we can properly center our UI element. Of course there is also `int getTerminalSizeX()` to get the height.

```C++
class ExampleScene : public tplay::Scene {
	public:
		// ...
		
		void draw() {
			// ...
			
			// Player
			game->graphics.addToWorld(x, y, "@");
			
			// UI
			game->graphics.addToScreen(game->graphics.getTerminalSizeX() / 2 - 6, 0, "Health: 100%");
		}
};
```

Now try to walk around or resize the terminal while you play. UI stays in the bottom center of the terminal whatever we do!

### Fancy graphics

In this part of the tutorial we'll format the text that we add to screen. Tutorial will show you how to print XY axis around the (0:0) coordinates. If you're feeling creative you can try something a bit more interesting.

Things on screen are drawn in order they are added. That means that the last thing you add will always be on top of other things. We want the player to always show so we'll add the axis before we add player.

Let' start off by drawing two horizontal lines with arrow heads in their ends and a + where they meet.
```C++
class ExampleScene : public tplay::Scene {
	public:
		// ...
		
		void draw() {
			// Centre camera on player
			game->graphics.setCameraCoordinates(x - (game->graphics.getTerminalSizeX() / 2), y - (game->graphics.getTerminalSizeY() / 2));
			
			// Draw axis from (0, 0)
			// X axis
			for (int i = -39; i < 40; i++) {
				game->graphics.addToWorld(i, 0, "-");
			}
			game->graphics.addToWorld(40, 0, ">");
			
			// Y axis
			for (int i = -19; i < 20; i++) {
				game->graphics.addToWorld(0, i, "|");
			}
			game->graphics.addToWorld(0, 20, "^");
			
			// Middle point
			game->graphics.addToWorld(0, 0, " ");
			
			// Player
			game->graphics.addToWorld(x, y, "@");
			
			// UI
			game->graphics.addToScreen(game->graphics.getTerminalSizeX() / 2 - 6, 0, "Health: 100%");
		}
};

```

Now let's add some colors and effects! We will use function `void setFormat(tplay:::Format)` from `game->graphics` to set various formats and function `void resetFormat()` to clear it (also from `game->graphics`). Check out the [API reference](Reference) for more info and to see what formats you can use.

Don't worry that in the end we don't reset our format - it's done automatically for us!

```C++
class ExampleScene : public tplay::Scene {
	public:
		// ...
		
		void draw() {
			// Centre camera on player
			game->graphics.setCameraCoordinates(x - (game->graphics.getTerminalSizeX() / 2), y - (game->graphics.getTerminalSizeY() / 2));
			
			// Draw axis from (0, 0)
			// X axis
			game->graphics.setFormat(tplay::Format::FOREGROUND_BLUE);
			for (int i = -39; i < 40; i++) {
				game->graphics.addToWorld(i, 0, "-");
			}
			game->graphics.setFormat(tplay::Format::BOLD);
			game->graphics.addToWorld(40, 0, ">");
			game->graphics.resetFormat();
			
			// Y axis
			game->graphics.setFormat(tplay::Format::FOREGROUND_RED);
			for (int i = -19; i < 20; i++) {
				game->graphics.addToWorld(0, i, "|");
			}
			game->graphics.setFormat(tplay::Format::BOLD);
			game->graphics.addToWorld(0, 20, "^");
			game->graphics.resetFormat();
			
			// Middle point
			game->graphics.setFormat(tplay::Format::BACKGROUND_GREEN);
			game->graphics.addToWorld(0, 0, " ");
			game->graphics.resetFormat();
			
			// Player
			game->graphics.addToWorld(x, y, "@");
			
			// UI
			game->graphics.setFormat(tplay::Format::NEGATIVE);
			game->graphics.addToScreen(game->graphics.getTerminalSizeX() / 2 - 6, 0, "Health: 100%");
		}
};

```

Remember that  you can set multiple formats at once (like we did with the arrow heads). `void resetFormat()` will clear all of it. If you want to unset only one format use `void unsetFormat(tplay::Format)` (you can probably guess that it's from `game->graphics` too).

Lets  invert the background/foreground colors of the axis if they are in negative X or Y coordinates.

```C++
class ExampleScene : public tplay::Scene {
	public:
		// ...
		
		void draw() {
			// Centre camera on player
			game->graphics.setCameraCoordinates(x - (game->graphics.getTerminalSizeX() / 2), y - (game->graphics.getTerminalSizeY() / 2));
			
			// Draw axis from (0, 0)
			// X axis
			game->graphics.setFormat(tplay::Format::FOREGROUND_BLUE);
			for (int i = -39; i < 40; i++) {
				if (i < 0) game->graphics.setFormat(tplay::Format::NEGATIVE);
				game->graphics.addToWorld(i, 0, "-");
				if (i < 0) game->graphics.unsetFormat(tplay::Format::NEGATIVE);
			}
			game->graphics.setFormat(tplay::Format::BOLD);
			game->graphics.addToWorld(40, 0, ">");
			game->graphics.resetFormat();
			
			// Y axis
			game->graphics.setFormat(tplay::Format::FOREGROUND_RED);
			for (int i = -19; i < 20; i++) {
				if (i < 0) game->graphics.setFormat(tplay::Format::NEGATIVE);
				game->graphics.addToWorld(0, i, "|");
				if (i < 0) game->graphics.unsetFormat(tplay::Format::NEGATIVE);
			}
			game->graphics.setFormat(tplay::Format::BOLD);
			game->graphics.addToWorld(0, 20, "^");
			game->graphics.resetFormat();
			
			// Middle point
			game->graphics.setFormat(tplay::Format::BACKGROUND_GREEN);
			game->graphics.addToWorld(0, 0, " ");
			game->graphics.resetFormat();
			
			// Player
			game->graphics.addToWorld(x, y, "@");
			
			// UI
			game->graphics.setFormat(tplay::Format::NEGATIVE);
			game->graphics.addToScreen(game->graphics.getTerminalSizeX() / 2 - 6, 0, "Health: 100%");
		}
};

```

And that is how you format your text.

Last thing that should be mentioned in this tutorial (even if it's pretty obvious for experienced programmers) is that if this was a real project we have should put Scenes in their own files and have separate classes for things like player (or enemies). This concludes the tutorial.

Congratulations! You just finished Terminal Play's tutorial! This should have been enough to get you started. Have fun using Terminal Play!

Check out the [API reference](Reference) if you need information on specific Terminal Play features.