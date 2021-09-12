# The bloom is off the rose: Give an item a unique introduction when it's first seen

_For a potentially easier solution to this problem, see [[OneOfStopping]]._

## Problem
You want an item to have a "magical" introduction when it's first seen, and fall back to a less flashy description when it's seen later:
```
Kitchen

Wow!  On the floor is a dual-overhead oscillating fnortiner!

>examine fnortiner
It's an everyday, run-of-the-null fnortiner.

>look
Kitchen

Meh.  A fnortiner is here.

>get fnortiner
Taken.

>look
Kitchen

>inventory
You are carrying a fnortiner.
```

## Solution
`useInitSpecialDesc` may be used in conjunction with [[initSpecialDesc]] and `specialDesc` to dial down verbiage as the player becomes more accustomed to its presence:
```
fnortiner: Thing 'a fnortiner' 'fnortiner' @kitchen
  "It's an everyday, run-of-the-null fnortiner.  "

  // introduction initSpecialDesc, printed only the first time the item is listed
  // in the room's inventory
  useInitSpecialDesc = !seen
  initSpecialDesc = "Wow!  On the floor is a dual-overhead oscillating fnortiner!  "

  // custom description printed thereafter
  specialDesc = "Meh.  A fnortiner is here.  "
;
```
Here the standard `seen` property is used to indicate if the item has been seen by the player yet.  By setting `useInitSpecialDesc` to its inverse, the `initSpecialDesc` property is only used the first time.  Thereafter, TADS will display the `specialDesc` property when including the item in inventory.

[Source](https://github.com/jimbonator/tads-cookbook/blob/main/src/useInitSpecialDesc/useInitSpecialDesc.t)

## See also
* [[oneOfStopping]]
* [[specialDesc]]
* [[initSpecialDesc]]