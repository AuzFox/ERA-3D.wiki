> [!WARNING]
> This page is still under construction.

# Table of Contents

- Introduction
- ERA-C Syntax
  - Variables
  - Primitive Types
    - `int`
    - `float`
    - `vec2`
    - `vec3`
    - `string`
    - Pointers
    - Arrays
    - Structs
    - Function Pointers
  - Enums
  - Operators
  - Control Flow
  - Loops
  - Functions
    - Vararg Functions
  - Hook Functions
    - `init()`
    - `update()`
    - `draw()`
- Built-in Structs
  - `matrix`
  - `vertex`
  - Collision Objects
    - `colsphere`
    - `colaabb`
    - `colcylinder`
    - `coltriangle`
- Differences From C

# Introduction

> [!NOTE]
> This page assumes you are already familiar with basic programming concepts and data types.

ERA-3D games are programmed in a scripting language called ERA-C. ERA-C is similar to C in many ways, but has a few key differences that are worth noting.

If you are already familiar with C, see the Differences From C section.

# ERA-C Syntax

## Variables

Both local and global variables are declared using the pattern `<type> <name>;`.

Variable names must start with a letter and can contain the characters `a-z, A-Z, 0-9, _`

```C
int my_int; // an int variable
float my_float; // a float variable
```

Local variables (variables declared inside a function or loop scope) can be assigned a value when they are declared.

```C
int foo = 42;
```

Global variables must be initialized inside of a function.

The `init()` function is a good place for that. (See the Hook Functions section)

## Primitive Types

Primitive types are data types built into the ERA-C compiler.

### `int`

`int` is a data type that is capable of storing positive and negative whole numbers.

Specifically, they are 32-bit integers. Most operations treat them as signed integers, but some operators treat `int` values as unsigned.

Integer literal values can be given in decimal form, but they can also be represented in hexidecimal and binary form using the `0x` and `0b` prefixes.

Unlike C, leading zeros do not mean a number is in octal format.

```C
int a = 24; // positive value
int b = -24; // negative value
int hex = 0xFF; // hexidecimal value (255)
int binary = 0b10101010; // binary value (170)

// To make large numbers easier to read, underscores can be inserted between digits.
int big_number = 12_345_678;
```

### `float`

`float`s are 32-bit floating point values, meaning they are numbers with a fractional component.

```C
float my_float = 2.5;
```

### `vec2`

`vec2` represents a 2D vector with `x` and `y` components.

`x` and `y` both have the `float` data type.

```C
vec2 v = (vec2){1.0, 2.0}; // 2D vector with the value (x=1.0, y=2.0)

v.x = 9.0; // assigning a new x value
v.y = 0.25; // assigning a new y value
```

### `vec3`

`vec3` represents a 3D vector with `x`, `y`, and `z` components.

`x`, `y`, and `z` all have the `float` data type.

```C
vec3 v = (vec3){1.0, 2.0, 3.0}; // 3D vector with the value (x=1.0, y=2.0, z=3.0)

v.x = 7.5; // assigning a new x value
v.y = 0.75; // assigning a new y value
v.z = 4.9; // assigning a new z value
```

### `string`

The `string` data type is used to hold text.

`string` literals must be enclosed within double-quotes (`"`).

```C
string text = "hello world!";
```

Internally, `string` is a struct (see the Structs section) that looks like this:

```C
struct string {
  int length;
  void* data;
};
```

### Pointers
### Arrays
### Structs
### Function Pointers

## Operators

ERA-C has the following operators:

Operator | Description
-|-
`+` | Addition
`-` | Subtraction
`*` | Multiplication
`/` | Division
`%` | Modulus
`~` | Bitwise Not (Unary)