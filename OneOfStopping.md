# You never get a second chance: Make a unique room or item introduction

## Problem
You want a room to have a unique description when the player first enters it, but thereafter to see a more brief description.  This offers the ability to make a first impression with more striking prose, but not dull the effect by repeating it every time the player enters.

The temptation is to take advantage of [[useInitSpecialDesc]] the way it can be used for regular items:
```
kitchen: Room
  desc = "Normal description.  "
  useInitSpecialDesc = !seen
  initSpecialDesc = "First-time description.  "
;
```
While that works for items when they're listed in the room inventory, it doesn't work for room descriptions quite the way one would expect:
```
Kitchen
Normal description.

First-time description.

>look
Kitchen
Normal description.
```
_Both_ descriptions are printed the first time the room is encountered.

## Solution
TADS 3 offers a a powerful feature called [embedded string templates](http://www.tads.org/t3doc/doc/sysman/strlit.htm#strtpl).  They can be used to select what elements in the string are printed.  There is conditional handling, random strings, shuffled strings, and more.

In particular, one group of string templates start with `<<one of>>` in the printed text with each alternative string added with `<<or>>`:
```
  desc = "
  <<one of>>
    You're in kitchen stocked with all the modern conveniences.
  <<or>>
    You're in a kitchen.
  <<stopping>>
  "
```
The `<<stopping>>` field closes the template.  It means "print all the alternatives in order, and print the last one thereafter."  Since there's only two alternatives, it will print the first line the first time the string used, and the second line thereafter:
```
Kitchen
You're in kitchen stocked with all the modern conveniences.

>look
Kitchen
You're in a kitchen.

>look
Kitchen
You're in a kitchen.
```
The nice thing about embedded string templates is that they can be used in places where the only sane alternative is to use classes like `RandomEventList` or `StopEventList`.  Worse, you might resort to hand-coding string arrays with position counters or random-number generators.  String templates reduce code in the one activity a text adventure does a lot of: printing strings.

Note that string templates can be used _anywhere_ you use a double-quoted string.  This includes item descriptions as well as fields like `feelDesc` or `smellDesc`.  Here, the cooking pot has three descriptions, printed in order until the last is reached:
```
+ Thing 'a cooking pot' 'cooking pot'
  desc = "
  <<one of>>
    It's a stainless-steel cooking pot, well-seasoned by use and time.
  <<or>>
    It's a stainless-steel cooking pot.
  <<or>>
    It's a cooking pot.
  <<stopping>>
  "
;
```
Produces this in-game:
```
>examine pot
It's a stainless-steel cooking pot, well-seasoned by use and time.

>examine pot
It's a stainless-steel cooking pot.

>examine pot
It's a cooking pot.

>examine pot
It's a cooking pot.
```
[Source](https://github.com/jimbonator/tads-cookbook/blob/main/src/OneOfStopping/OneOfStopping.t)
## See also
* [[PrintedText]]
* [[useInitSpecialDesc]]