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
