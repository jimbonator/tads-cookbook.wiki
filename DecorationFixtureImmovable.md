# Same-same, but different: The distinctions between Decoration, Fixture, and Immovable

## Problem
When users see the following, they are jolted from the reality of the game world (["mimesis"](https://www.ifwiki.org/index.php/Mimesis)):
```
Kitchen
Next to the kitchen sink is a vase on a cutting board.

>examine sink
You see no sink here.
```
It gives the game an "unfinished" feel.

The usual solution is to use the `Decoration` class.  However, if the user is expected to interact with the item (whether for purposes of memesis or to move the game forward), extending a `Decoration` is difficult:
```
sink: Decoration, OnOffControl 'kitchen sink' 'kitchen sink' @kitchen
  "It's a kitchen sink.  The water is <<isOn ? 'running' : 'not running'>>.  "
;
```
Results in this situation in-game:
```
>turn on sink
The kitchen sink isn't important.
```
It _is_ possible to override `Decoration` to make an object interactive, but it's usually more trouble than it's worth.

The solution here is to make the sink a `Fixture`, which is easier to extend for interactivity.  However, there's _another_ class which seems appropriate: `Immovable` and its subclasses, such as `Heavy`.

So, should the sink be a `Decoration`, a `Fixture`, or an `Immovable`?

## Solution
**Use `Decoration` for memesis purposes: To represent items which are purely for show and offer no utility to the player.**  Adding `Decoration` objects helps make the game feel finished (although, if overdone, will wear down the player with their "The [thing] isn't important" messages).  Decorations should offer little to no interactivity.  If you find yourself customizing a `Decoration` with anything more than a name, a location, and a description, consider using `Fixture` or `Immovable`.

**Use `Fixture` for items which are logically fixed into place _and_ the player is expected to interact with.**  `Fixture` can also be used to avoid "Decoration fatigue" of too many unimportant objects.  (And, by giving the object some distinctiveness, it can also mislead players into thinking it's part of a puzzle solution.)

**Use `Immovable` for items which are not bolted-down but cannot (or should not) be taken or moved by the player.**  Furniture is a good example.  Bulky items, like unfurled tarps or a deflated hot-air balloon, would also be good candidates for `Immovable`.  The library doesn't treat these objects as _logically_ fixed in place, but fixed in place for purposes of the game.  `Immovable` and its subclasses (`Heavy`, `CustomImmovable`, etc.) are good mix-in classes for other types (such as `Surface` or `Container`).

**A wall safe would be a `Fixture`.  A massive portrait hanging on the wall would be `Immovable`.  The wallpaper would be a `Decoration`.**

One key similarity: All three classes have `isListed = nil`, meaning the object will _not_ be included in the room description by default.

In this example, the vase is a `Decoration`, the sink is a `Fixture` which can be turned on and off, and the cutting board is an `Immovable Surface`.  The vase is set on the cutting board:
```
vase: Decoration 'vase' 'vase' @cuttingBoard
  "It's a vase.  "
;

sink: Fixture, OnOffControl 'kitchen sink' 'kitchen sink' @kitchen
  "It's a kitchen sink.  The water is <<isOn ? 'running' : 'not running'>>.  "
;

cuttingBoard: Surface, Immovable 'cutting board' 'cutting board' @kitchen
  "It's a cutting board.  "
;
```
Resulting in these interactions:
```
Kitchen
Beside the kitchen sink is a vase on a cutting board.

>get vase
The vase isn't important.

>touch vase
The vase isn't important.

>get sink
You can't take that.

>turn on sink
Okay, the kitchen sink is now on.

>get cutting board
You can't take that.

>touch cutting board
You feel nothing out of the ordinary.
```
[Source](https://github.com/jimbonator/tads-cookbook/blob/main/src/DecorationFixtureImmovable/DecorationFixtureImmovable.t)