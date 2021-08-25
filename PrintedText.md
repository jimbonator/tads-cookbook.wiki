The TADS library defines some properties to hold double-quoted strings.  These are strings which print text when they are used in a line of code:
```
item: Thing
  name = 'Single-quoted string'
  desc = "Double-quoted string"
;

// ... in code function ...
item.name; // does nothing
item.desc; // prints "Double-quoted string" to output
"<<item.name>>"; // prints "Single-quoted string" to output (because name is used within a double-quoted string)
```

Knowing which properties are expected to hold single-quoted strings and double-quoted strings is important.