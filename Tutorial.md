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

If your terminal becomes blank, congratulations! You just set up your first Terminal Play project.

###the part where we create a simple game will come soon.