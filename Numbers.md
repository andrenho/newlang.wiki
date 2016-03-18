## Checking if a string is a valid number

```
const f = try { 
   to_num(mystr);
} except {
   print('is not a decimal number\n');
}

const f = try { 
   to_int(mystr);
} except {
   print('is not an integer\n');
}
```

## Compare floating-point number

```
const a = 3;
const b = 3.000000000000001;
if a.eq(b, 6) {
   print('a and b are equals\n');
} else {
   print('a and b are different\n');
}
```

## Ronding float-point numbers
```
const a = 0.255;
const b = a.round(2);
print('a = %f, b = %f\n' % [a, b]);
```

## Convert between binary and decimal
```
const a = '11110000';
print('a = %d', to_int(a, 2));

const b = '0b11110000';
print('b = %d', to_int(a));
```

## Operating on a series of integers
```
for i = x,y {
   // i is set to every integer from x to y, inclusive
}

for i = x,y,7 {
   // i is set to every integer from x to y, stepsize = 7
}

print('Infancy is: ');
for i = 0,2 {
   print('%d ' % i);
}
print('\n');
```

## Working with roman numerals
```
const romanlinst = [ [ 'M',  1000 ],
                     [ 'CM',  900 ],
                     [ 'D',   500 ],
		     [ 'CD',  400 ],
		     [ 'C',   100 ],
		     [ 'XC',   90 ],
		     [ 'L',    50 ],
		     [ 'XL',   40 ],
		     [ 'X',    10 ],
		     [ 'IX',    9 ],
		     [ 'V',     5 ],
		     [ 'IV',    4 ],
		     [ 'I',     1 ] ];

fn to_roman(v: int)
   let remains = v;
   let roman = '';
   for [sym, num] in romanlist {
      while remains >= num {
         remains -= num;
	 roman ..= sym;
      }
   }
   roman;
}

fn from_roman(roman: string) {
   let ustr = roman.upper;
   let sum = 0;
   for entry in romanlist {
      const [sym, num] = entry;
      while sym == ustr[0..#sym] {
         sum += num;
	 ustr = ustr[0..#sym];
      }
   }
   sum;
}

const roman_fifteen = to_roman(15);
print('Roman for fifteen is ${roman_fifteen}\n');
const i = from_roman(roman_fifteen);
print('Converted back, ${roman_fifteen} is ${i}\n');
```

## Generating random numbers

```

```
