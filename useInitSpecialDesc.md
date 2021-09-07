# The bloom is off the rose: Give an item a unique introduction when it's first seen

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
  introduced = nil
  useInitSpecialDesc = !introduced
  initSpecialDesc {
    "Wow!  You found a dual-overhead oscillating fnortiner!  ";
    introduced = true;
  }

  // custom description printed thereafter
  specialDesc = "Meh.  A fnortiner is here.  "
;
```
Here a custom `introduced` property is added to the object.  By setting `useInitSpecialDesc` to its inverse, the `initSpecialDesc` property is only used the first time.  Thereafter, TADS will display the `specialDesc` property when including the item in inventory.

[Source](https://github.com/jimbonator/tads-cookbook/blob/main/src/useInitSpecialDesc/useInitSpecialDesc.t)

## See also
* [[specialDesc]]
* [[initSpecialDesc]]