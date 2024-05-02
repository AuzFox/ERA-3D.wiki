> [!WARNING]
> This page is still under construction.

# Table of Contents

- Introduction
- [ERA-C Syntax](https://github.com/AuzFox/ERA-3D/wiki/ERA-C-Overview#era-c-syntax)
  - Variables
  - Primitive Types
    - `int`
    - `float`
    - `vec2`
    - `vec3`
    - `string`
    - Arrays
    - Pointers
    - Structs
    - Function Pointers
  - Type Casting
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

Both local and global variables are declared using the pattern `<data type> <name> ;`.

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

Integer literal values can be given in decimal form, but they can also be represented in hexadecimal and binary form using the `0x` and `0b` prefixes.

Unlike C, leading zeros do not mean a number is in octal format.

```C
int a = 24; // positive value
int b = -24; // negative value
int hex = 0xFF; // hexadecimal value (255)
int binary = 0b10101010; // binary value (170)

// To make large numbers easier to read, underscores can be inserted between digits.
int big_number = 12_345_678;

// Character literals are also supported, and are interpreted as int values.
int letter_e = 'E';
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

To fetch a character from the string, or to change a character, use the following expression: `<variable> [ <index> ];`.

The characters of a string are zero-indexed, meaning that the first character is stored at index 0.

```C
string text = "hello world!";
int character = text[0]; // fetch a character
text[1] = 'E'; // set the second character in the string to 'E'
```

Internally, `string` is a struct (see the Structs section) that looks like this:

```C
struct string {
  int length;
  void* data;
};
```

### Arrays

Arrays are essentially blocks of memory used to store a list of elements all of a particular data type. For example, you might have an array containing 10 `int` values, or an array containing 5 `vec2` values.

Arrays are fixed in size, once they are declared the cannot be resized.

```C
int my_array[10]; // declare an array of 10 ints
```

Access array elements using the pattern `<array variable> [ <index> ]`, where `<index>` is an integer value.

Array values are zero-indexed; meaning the first element in the array is stored at index 0, the second at index 1, and so on.

```C
int my_array[10];
int x = my_array[0]; // get the first value stored in the array
my_array[1] = 99; // store a new value in the array at index 1
```

### Pointers

ERA-C supports pointers, which behave similarly to pointers in C. To declare a pointer to a type, put a `*` after the data type.

```C
int* int_pointer; // pointer to an int
```

To obtain the memory address of a variable, use the address-of operator. (`&`)

```C
int x = 42; // normal int variable
int* ptr = &x; // ptr now contains the memory address of x 
```

The unary dereference operator (`*`) can be used to fetch the value pointed to by a pointer.

```C
int x = 42;
int* ptr = &x;
int y = *ptr; // y now contains the same value as x
```

Like arrays, pointers can be used to access multiple contiguous values stored next to each other in memory.

```C
int* p = 0; // in this example, p points to memory address 0, which corresponds to general-purpose memory.
int first = p[0]; // get the first value stored at the address p points to
p[1] = 100; // store a new value at the address p points to plus an offset of 1 int. (which would be the address 4. 1 int = 4 bytes)
```

A pointer with the type `void*` is a special type of pointer that can point to any data type. Pointers of this type are called "void pointers".

Void pointers cannot be dereferenced, they are only used as a container for arbitrary memory addresses.

Any pointer type and be assigned the value of a void pointer, and vice versa.

```C
int i = 100;
float f = 32.2;
void* p = &i; // p points to i
int x = *p; // ERROR: cannot dereference void pointers!
p = &f; // p now points to f
```

Pointers can be assigned arbitrary integer values, and thus arbitrary memory addresses.

In C, this is dangerous and discouraged most of the time, but in ERA-C it is needed to access specific parts of memory.

```C
int* p = 0x00800000; // p now points to address 0x00800000, which is the beginning of the system's texture memory
```

> [!WARNING]
> Pointers in ERA-C must be aligned when dereferencing them, meaning the address they contain must be a multiple of the size of the type they point to (or address 0). If a pointer is misaligned when it is dereferenced, en error will be raised and the program will halt.

Pointers can be added to or subtracted from, changing the address they point to. This is referred to as "pointer arithmetic".

Adding a value of 1 to a pointer will increase its address by the size of the data type it points to.

For example, adding 1 to a `int*` will increase its address by 4, since `int`s are 4 bytes in size.

> [!NOTE]
> Void pointers do not support pointer arithmetic.

```C
int* p = 0;
p = p + 1; // p now points to the next int in memory
```

The `sizeof` operator will return the size of a given type in bytes.

```C
int size = sizeof(int); // size = 4
```

`null` is a special constant that represents an invalid memory address. Unlike C's `NULL`, it is not equal to the integer value 0.

Assign a pointer to `null` to signify that it does not currently point to a valid address.

```C
void* p = null;
```

### Structs

Structs are compound data types that are made up of other smaller types. They are useful for representing complex objects with many attributes.

```C
struct MyStruct {
  int a;
  float b;
  int c;
};
```

In the above example, the struct `MyStruct` is declared, and contains an `int` and `float` members.

> [!NOTE]
> Structs must be declared outside of any function, and before they are used as a variable type.

To create a struct instance variable, use the struct name as the variable type.

```C
MyStruct instance;
```

Struct instances are created using the pattern `( <struct name> ) { <member values...> }`

```C
Mystruct instance = (Mystruct){1, 2.5, 3}; // create a MyStruct instance with the value (a=1, b=2.5, c=3)
```

To access struct members, use the dot operator. (`.`)

```C
Mystruct instance = (MyStruct){1, 2.5, 3};
int x = instance.a; // x now contains 1
instance.b = 10.1; // set the b member of instance to a new value
```

When accessing a struct using a pointer, the arrow operator (`->`) must be used instead of the dot operator.

```C
Mystruct instance = (MyStruct){1, 2.5, 3};
MyInstance* p = &instance; // p points to instance
p -> a = 22; // access the a member of instance using the pointer p
```

### Function Pointers

Function pointers are special pointers that point to code, rather than data.

To declare a function pointer, use the pattern `<return type> ( <argument types...> ) <variable name> ;`

```C
void(int, float) func_ptr; // func_ptr points to a function that accepts an `int` and `float` argument and does not return a value.
```

Assign a function pointer by using the name of the function to point to.

```C
void my_function(int a, float b) {
  // ... function code here ...
}

void(int, float) func_ptr = my_function;
```

Function pointers do not support pointer arithmetic, and can only be cast to `void*`.

Function pointers can be assigned `null`.

## Type Casting

Type casting in ERA-C works much like C. To cast an expression to another type, use the pattern `( <type> ) <expression>`.

```C
float f = 2.5;
int i = (int)f; // cast the float value of f to an int
```

`float` to `int` casting discards the fractional component of the `float`. (The value is truncated)

In the above example, `i` would have the value 2 after the cast.

The following table lists all accepted casts:

Original Type | Target Type | Result
-|-|-
`int` | `float` | `float` equal to the original integer value.
`int` | Non-function pointer | Pointer with address equal to the original integer value.
`float` | `int` | `int` containing the truncated integer value of the `float`.
Non-function pointer | `int` | `int` containing the address of the original pointer value.
Function pointer | `void*` | `void*` containing the address of the original function pointer value.
`void*` | Function pointer | Function pointer containing the address of the original void pointer value.

## Enums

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