Hello! In this tutorial we will be creating a simple game with Terminal Play. Ready? Lets go!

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
	tplay::Game *game;
	// ...
}
```

After that we have an empty constructor.
```C++
class EmptyScene : public tplay::Scene {
	// ...
	EmptyScene(tplay::Game &game) : game(&game) {}
	// ...
}
```

And last members are two functions: 'update' and 'draw'. You'll see how these are used when we start writing code.
```C++
class EmptyScene : public tplay::Scene {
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

coming soon...