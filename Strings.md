## Introduction

[](http://pleac.sourceforge.net/pleac_ruby/strings.html)

```
// ---
string = '\n';                       -> "\\n" (2 characters)
string = 'John \'Maddog\' Orwant';   -> "John 'Maddog' Orwant"
// ---
string = "\n";                       -> "\n" (1 character)
string = "John \"Maddog\" Orwant";   -> "John \"Maddog\" Orwant"
// ---
string = [[
This is a multiline document
terminated by ]] on a line by itself
]]
// ---
```

## Accessing substrings

```
// ---
value = string[offset..final];
value = string[offset..];

string[offset..final] = newstring
string[offset..] = newtail
// ---

s = 'Test'
s[0]    ->  "T"
s[-1]   ->  "t"
s[1..2] ->  "es"
s[1..]  ->  "est"

s[1..2] = 'aun'   -> Taunt



```
