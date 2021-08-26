# Leave nothing but footprints: Make an auto-closing door

## Problem
Sometimes you want a door to close behind the player as they pass through, whether it be for Star Trek-style doors which draw shut with a satisfying _shiiiick_, or more mundane reasons, such as a swinging door you might find in a kitchen:
```
Kitchen

You see an exit door here.

>x door
It's a swinging door leading out of the kitchen.  It's closed.

>out
(first opening the exit door)

Outside of kitchen

You see an entrance door here.

After you go through the exit door, it closes behind you.

>x door
It's a swinging door leading into the kitchen.  It's closed.

>enter
(first opening the entrance door)

Kitchen

You see an exit door here.

The swinging door closes behind you, leaving you with a mess of pots and pans.

>x door
It's a swinging door leading out of the kitchen.  It's closed.
```

## Solution
Use the `AutoClosingDoor` class.  It operates exactly like `Door` but will close after the player passes through it:
```
//
// in the kitchen
//

modify kitchen
  out = exitDoor
;

exitDoor: AutoClosingDoor 'door' 'exit door' @kitchen
  "It's a swinging door leading out of the kitchen.  "

  destination = outsideOfKitchen
  otherSide = entranceDoor

  // so it appears in the room description
  isListed = true
;

//
// outside the kitchen
//

outsideOfKitchen: Room 'Outside of kitchen'
  in = entranceDoor
;

entranceDoor: AutoClosingDoor 'door' 'entrance door' @outsideOfKitchen
  "It's a swinging door leading into the kitchen.  "

  destination = kitchen
  otherSide = exitDoor

  // so it appears in the room description
  isListed = true

  // customized message when entering
  reportAutoClose() {
    "<.p>The swinging door closes behind you, leaving you with a mess of pots and pans.  ";
  }
;
```
To customize the message when the door closes, override the `reportAutoClose()` method.  Note that it must be overridden on both sides of the door to see it in both directions of travel.

[Source](https://github.com/jimbonator/tads-cookbook/blob/main/src/AutoClosingDoor/AutoClosingDoor.t)