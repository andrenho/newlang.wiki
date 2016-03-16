## Introduction

[](http://pleac.sourceforge.net/pleac_ruby/strings.html)

```
// ---
string = '\n';                       -> '\n'
string = 'John \'Maddog\' Orwant';   -> 'John \'Maddog\' Orwant'
// ---
string = [[
This is a multiline document
terminated by ]] on a line by itself
]];
// ---
```

## Accessing substrings

```
// ---
value = string[offset..final];
value = string[offset..];

string[offset..final] = newstring;
string[offset..] = newtail;
// ---

s = 'Test'
s[0]    ->  'T'
s[-1]   ->  't'
s[1..2] ->  'es'
s[1..]  ->  'est'

s[1..2] = 'aun';   -> Taunt
```

## Establish default value

```
// use b if b is true, else c
a = b || c;

// set x to y unless x is already trye
x ||= y;

// use b if b is not null, else c
a = b || c;
foo = bar || 'DEFAULT VALUE';
```

## Exchange values without temporaries
```
a, b = [b, a];
```

## Convert ASCII between char and values
```
num = char.dec;
char = num.ascii;

char = '%c' % [num];
print('Number %d is character %c\n' % [num, num]);
```

## Process a string, one char at a time

```
// transform string in array
array = string.split;

// do something with each char
for c in string {
   // do something
}

// find unique chars
s = 'an apple a day';
print('Unique chars are %s', % [s.split.unique.sort.join]);

// checksum
print(s.map(&c => c.dec).sum % (2 ** 16) - 1);

// emulate a  s l o w  line printer
for c in $$ARG[1] {
   print(c);
   os.sleep_(100);
}
```

## Reverse a string by word or character

```
// reverse char
s = string.reverse;

// reverse words
s = string.split(' ').reverse.join(' ');

// is palindrome?
is_palindrome = (string == string.reverse);
```

## Expanding and compressing tabs

```
string.gsub('\t', '    ');
```

## Expanding variables in user input

```
print('I am %{rows} high and %{cols} long' % { rows: 24, cols: 80 });

const rows, cols = [80, 24];
print('I am ${rows} high and ${cols} long.');
```

## Controlling case

```
mystr = 'bo peep'.upper;
mystr = mystr.lower;

// random case
mystr.split.map(&e => random.int(0,1) == 0 ? e : e.upper).join;
```

## Interpolating functions and expressions within strings

```
s = 'I have ${n+1} guanacos.';
```

## Reformatting paragraphs

```
long_text.wrap;
```

## Trimming strings

```
'  abc  '.ltrim;	-> 'abc  '
'  abc  '.rtrim;	-> '  abc'
'  abc  '.trim;		-> 'abc'
```
