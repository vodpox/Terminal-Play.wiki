Input class helps you to easily respond to user's keyboard inputs.

### Should Keyboard be in another page? (look, reference is not done yet. please wait day or two)

- `enum Keyboard`

This enum represents all the keystrokes that can be  interpreted by Terminal Play. Expect this list to expand in the future. Current list is:

A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T, U, V, W, X, Y, Z,  
NUM_0, NUM_1, NUM_2, NUM_3, NUM_4, NUM_5, NUM_6, NUM_7, NUM_8, NUM_9,  
SPACEBAR, TAB, ESCAPE, BACKSPACE, ENTER, UP_ARROW, DOWN_ARROW, RIGHT_ARROW, LEFT_ARROW


### Functions

- `bool isButtonDown(Keyboard key)`

used to see if player has pressed given key. Return `true` if yes, otherwise `false`.