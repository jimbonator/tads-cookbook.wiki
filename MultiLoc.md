# Ubiquity: Put an item in multiple locations

**_This recipe is only for TADS games using the [[adv3Lite]] library._**

> [UBIQUITY](http://www.thedevilsdictionary.com/u.html#UBIQ_), n.  The gift or power of being in all places at one time, but not in all places at all times, which is omnipresence, an attribute of God and the luminiferous ether only.  
> &ndash; Ambrose Bierce, _The Devil's Dictionary_

## Problem
In TADS, every `Thing` has a single `location` property, meaning each item may be present in no more than one place at a time (or `nil` if it's inaccessible to the player).

Sometimes you need an item to be available in multiple locations, but it's either onerous or erroneous to construct a new instance for each location.

For example, you might want a far-off building or the moon to be visible from several locations on the map.  Or, your map might divide a spacious location into several quadrants, but you want an item to be present in all quadrants (such as a fence running around the perimeter of a field).

Here, the house is filled with smoke, but only the nice rooms are wallpapered:
```
Kitchen

>smell smoke
It's the distinct smell of blackened catfish.

>examine wallpaper
You see no wallpaper here.

>north
Dining room

>smell smoke
It's the distinct smell of blackened catfish.

>examine wallpaper
The wallpaper is a maddening shade of yellow.

>north
Living room

>smell smoke
It's the distinct smell of blackened catfish.

>examine wallpaper
The wallpaper is a maddening shade of yellow.
```

## Solution
In adv3Lite, use a `MultiLoc`.  This object defines all locations an item is present in:
```
// smoke is present in the kitchen and the rooms near it
smoke: MultiLoc, Odor 'a smell of smoke'
  "It's the distinct smell of blackened catfish.  "
  locationList = [ kitchen, livingRoom, diningRoom ]
;

// wallpaper is present only in the NiceRooms of the house
wallpaper: MultiLoc, Decoration 'yellow wallpaper'
  "The wallpaper is a maddening shade of yellow.  "
  initialLocationClass = NiceRoom
;
```
Note that `MultiLoc` doesn't make copies of the item.  If the player writes with crayon on the the wallpaper in the living room, the markings will be visible on the wallpaper in the dining room as well.

[Source](https://github.com/jimbonator/tads-cookbook/blob/main/src/MultiLoc/MultiLoc.t)