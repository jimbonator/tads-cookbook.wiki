TADS programmers are used to seeing properties listed as values:
```
cat: Thing
  fur = 'soft'
  legs = 4
;
```
It's important to know that the same properties may be implemented as functions:
```
cat: Thing
  fur { 
    return 'soft'; 
  }
  legs { 
    return 4; 
  }
```
**Careful of the syntax: `fur {` instead of `fur =`.**

For the above example, writing functions is verbose and only means extra typing.  This technique is useful whenever you want the property value to change based on some other element, such as the state of an object:
```
  fur {
    return isIn(backyardPool) ? 'wet' ? 'soft';
  }
```
See [[MutableDesc]] for another working example.