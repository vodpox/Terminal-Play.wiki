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

### Adding player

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

If you would build and run the project now (by running `make` and then `./game`) you could use q to quit but wouldn't see the player. This is because we didn't draw anything yet with the  coordinates that we have. Let's do that just now by using `void addToScreen(int, int, std::string)` function from `game->graphics`.

The first two parameters are world coordinates (not screen!) where first letter of our text will be placed. Third parameter is the text (single character in our case). Please note that currently this text is can't be escaped so you can't write special characters but this functionality is planned in near future.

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
			game->graphics.addToScreen(x, y, "@");
		}
};
```

If you try  the game now you should see a moving @ symbol which represents our player. One more thing that we could do is to center the camera on player. If we add this right now it will seem like the player is just stuck in the middle and not moving. That is because we don't have anything else drawn on the screen! We'll take care of that in the upcoming part of this tutorial named 'fancy graphics'.

To center the camera we'll use three functions from `game->graphics`: `int getTerminalSizeX()`, `int getTerminalSizeY()` and `void setCameraCoordinates(int, int)`. These are pretty self-explanatory.

```C++
class ExampleScene : public tplay::Scene {
	public:
		// ...
		
		void draw() {
			// Centre camera on player
			game->graphics.setCameraCoordinates(x - (game->graphics.getTerminalSizeX() / 2), y - (game->graphics.getTerminalSizeY() / 2));
			
			// Player
			game->graphics.addToScreen(x, y, "@");
		}
};
```

### Fancy graphics

*this part of tutorial is coming soon...*

Last thing that should be mentioned is that if this was a real project we have should put Scenes in their own files and have classes for things like player. This concludes the tutorial.

Congratulations! You just finished Terminal Play's tutorial! This should have been enough to get you started. Have fun using Terminal Play!

Check out the [API reference](Reference) if need information on specific Terminal Play features (eg. what keyboard input can you use).