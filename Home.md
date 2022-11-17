# Summary

*The Y Programming Language* is an **efficient**, **transpiled/compiled**, **general purpose** programming language.

Its syntax is a mix of mutiple other languages, trying to keep the best of each of them with some additional features.

# Datatypes

## Integer (`int`)
The int type is the default basic integer type.

Possible values :
- Minimum : `-(2^63)` or `-9,223,372,036,854,775,807`
- Maximum : `(2^63) - 1` or `9,223,372,036,854,775,806`

Declaration + assignation :

`let int myInt << 12;`

## Double (`double`)
Floating-point types provide an approximation of fractional values over a wide range of magnitudes.

Possible values :
- Minimum : `-(2^96)` or `-79,228,162,514,264,337,593,543,950,336‬`
- Maximum : `(2^96) - 1` or `79,228,162,514,264,337,593,543,950,335‬`

Declaration + assignation :

`let double myDouble << 12.3;`

## Character (`char`)
The char type is a character representation type that efficiently encodes members of the basic execution character set. 

Possible values :
- Any string of length 1

Declaration + assignation :

`let char myChar << 'Y';`

## String (`str`)
Strings represent sequences of characters.

- Any string

Declaration + assignation :

`let str myStr << "The Y Programming Language";`

## Boolean (`bool`)
Type for booleans

Possible values :
- true
- false

Declaration + assignation :

`let bool myBool << true;`

## Mutable (`mut`)
Special type for mutable variables (can be of any type)

Declaration + assignation :

`let mut myMut << "This is mutable";`

> You can also do this later if you want : `myMut << true;`

# Variables

## Declaration

General : `let <type> <name>;`

Example : `let int myInt;`

## Assignation

General : `<name> << <value>;`

Example : `myInt << 12;`

## Declaration & Assignation

General : `let <type> <name> << <value>;`

Example : `let int myInt << 12;`

# Functions

## Declaration

General : 
```
fn <type> <name>([args]) { 
	// Content
}
```

Example :
```
fn int add(int a, int b) { 
	return a + b;
}
```

### Prototypes