# "Who you are": Making a keyboard

> "At the typewriter you find out who you are." &ndash; Tom Robbins

## Problem
Encountering a keyboard is a special kind of moment in interactive fiction: Unlike knobs, dials, levers, and combination locks, the player has an opportunity to enter just about anything they want into the game and expect a semi-intelligent reply.

However, as a game designer you want the player to type *something*.  You don't want the game to react merely because the player made a halfhearted attempt:
```
Kitchen

You see a keyboard here.

>type on keyboard
What do you want to type?

>xyzzy
You type "xyzzy" on the keyboard.

>type underground empire on keyboard
You type "underground empire" on the keyboard.
```

## Solution
Override the `dobjFor(Type)` and `dobjFor(TypeOn)` direct verb handlers on the object:
```
/*
 * Keyboard
 * Jim Nelson
 */

#include <kitchen.t>

Keyboard: Thing 'a keyboard' 'keyboard' @kitchen
  "A keyboard.  "
  // permit typing on the keyboard, but ask what the player wishes to type
  dobjFor(TypeOn) {
    verify() {}
  }
  // accept string literals
  dobjFor(TypeLiteralOn) {
    verify() {}
    action() {
      local typed = gLiteral;
      "You type <q><<typed>></q> on the keyboard.  ";
    }
  }
;
```
[Source](https://github.com/jimbonator/tads-cookbook/blob/main/src/Keyboard/Keyboard.t)