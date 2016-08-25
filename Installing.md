These instructions will guide you trough building Terminal play and running an example project to test it. They are written with Unix like system in mind but tutorial for Windows should be written when the project switches to `cmake`.

### Prerequisites

All you need to use this framework is `g++` and `make`. Even if you don't have these already it shouldn't be too hard to install them on your OS.

### Installing

Download and build the framework.
```
$ git clone https://github.com/edve98/Terminal-Play.git
$ cd Terminal-Play/
$ make
```

### Building example project

cd into example project's directory and then build it.
```
$ cd examples/simple\ demo/
$ make
```

Now run the example to test it.
```
$ ./game
```

Use arrow buttons to move player around or q to exit.

Congratulations! You have a working copy of Terminal Play installed. Now you'll probably want to check out the [basic usage tutorial](Tutorial).