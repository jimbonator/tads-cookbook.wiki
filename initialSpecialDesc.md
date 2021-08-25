# Give an item a different description until it's moved or picked up

## Problem
Say you have an item in a room.  You want the item to have a different description when the player sees it.  Once the item is moved or picked up, you want to have the description revert to a standard text.

This can be used for several effects.  Say, if it's out-of-place, or something the character desires or needs.

## Solution
Use the `initialSpecialDesc` [[printed text|PrintedText]] property.  TADS will display this text as part of a room's description until the item has been moved or picked up:
```
>north
This is the north room.

A gleaming magic wand is here.

>get wand
Taken.

>examine wand
It's a boring magic wand.

>drop wand
Dropped.

>look
This is the north room.

A boring magic wand is here.
```

## Implementation
_(Implementation examples use the [[test harness]].)_
```
MagicWand: Thing
  location = northRoom
  desc = "A boring magic wand.  "
  initialSpecDesc = "A gleaming magic wand is here.  "
;
```