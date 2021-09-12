# Stay flexible: Write a description that changes based on the situation

> Stay committed to your decisions, but stay flexible in your approach.  
> &ndash; Tony Robbins

## Problem
If you want an item's or room's description to alter based on a change that's occurred, the temptation is to update the `desc` property directly:
```
// DON'T DO THIS!
pushMe: Button 'a button' 'button' @kitchen
  "A nondescript button.  "
  isOn = nil
  dobjFor(Push) {
    action() {
      isOn = !isOn;
      "You push the button.  ";
      desc = isOn ? "Pulsing." : "Lifeless.";
    }
  }
;
```
Unfortunately, what you'll get it this:
```
>push button
You push the button.  Pulsing.
```
The problem is that the `"Pulsing."` and `"Lifeless."` strings are both [[printed text|PrintedText]].  The moment they are encountered by the TADS parser, they are displayed as output, even if you're only assigning them to a property.

What you'd prefer is this:
```
Kitchen

You see a button here.

>examine button
Gray.  Lifeless.  Bereft of life.

>push button
You push the button.

>examine button
The button pulses with dancing, vibrant colors.

>push button
You push the button.

>examine button
Gray.  Lifeless.  Bereft of life.
```

## Solution #1
`desc` can be written as a function instead of a double-quoted string:
```
pushMe: Button 'a button' 'button' @kitchen
  desc {
    if (isOn)
      "The button pulses with dancing, vibrant colors.  ";
    else
      "Gray.  Lifeless.  Bereft of life.  ";
  }

  isOn = nil
  dobjFor(Push) {
    action() {
      isOn = !isOn;
      "You push the button.  ";
    }
  }
;
```
**Careful of the syntax: `desc {` instead of `desc =`.**

This technique may be used for any describing property, such as [[initSpecialDesc]] or `feelDesc`.  See [["property as function"|PropertyAsFunction]] for more information.

[Source](https://github.com/jimbonator/tads-cookbook/blob/main/src/MutableDesc/MutableDesc.t)

## Solution #2
Use a [string template](https://www.tads.org/t3doc/doc/sysman/strlit.htm#strtpl), which allows you to embed conditional statements into your string:
```
  desc = "<<if isOn>>The button pulses with dancing, vibrant colors.<<else>>Gray.  Lifeless.  Bereft of life.<<end>>"
```
Note that this solution doesn't require using a function (`desc =`, not `desc {`).

TADS string templates are quite powerful, and can be used to display random strings, strings in cyclical order, and more.  See the [TADS System Manual](https://www.tads.org/t3doc/doc/sysman/strlit.htm#strtpl) for more information.