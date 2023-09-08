**Graphical Functional Programming** allows the user to create computer programs by putting together blocks (as opposed to by typing code). Graphical Functional Programming is capable of creating programs for processing data that would traditionally be written in a code-based programming language. These programs are structured using the principles of [functional programming](https://en.wikipedia.org/wiki/Functional_programming).

# Program representation

A program consists of multiple connected blocks.

## Flow of data

Blocks can accept values as input and produce values as output. The connections between blocks move these values from block to block. Every block produces exactly one value as output. Some blocks accept zero or more values as input, depending on the type of block.

## Connections

Blocks can be connected in 2 ways: by nesting, or by a line.

### Unconnected block

Blocks that can accept input values start out with empty terminals indicating where another block can connect. These are represented by empty circles.

![unconnected-block (2)](https://github.com/anoop901/graphical-functional-programming/assets/4141909/353b8a65-70bf-462a-abf3-fc0b25a7f22e)

### Nesting

When one block is nested inside another block, the value produced by the inner block is passed to the outer block. In this example, the value produced by Block A and the value produced by Block B are both accepted as inputs by Block C.

![nested-blocks (3)](https://github.com/anoop901/graphical-functional-programming/assets/4141909/d46b01ca-51c6-4b5b-bcc4-85145a4e36a1)

With nesting, the value produced by a block can only be passed to one other block.

### Line connection

Alternatively, a line can be used to connect two blocks. A line connection starts from the bottom edge of the block producing the value as its output, and ends at a solid circle within the block accepting the value as its input. In this example, as before, the value produced by Block A and the value produced by Block B are both accepted as inputs by Block C.

![line-connected-blocks (3)](https://github.com/anoop901/graphical-functional-programming/assets/4141909/aa41101c-15a6-4a76-9a89-f56a291f01dc)

But line connections also allow the possibility of a value produced by a single block to be passed to multiple other blocks. Here, the value produced by Block B is passed to both Block C and Block D.

## Types

Every value has a type. These are the supported types.

### Primitive types

- **integer**: any integer (no limits). Example values: `3`, `52`, `-18`, `123456789`
- **boolean**: `true` or `false`
- **string**: a unicode string. Example values: `Hello`, `Hello world!`, `español`, `తెలుగు`
- **character**: a unicode code point. Example values: `n`, `ñ`, `త`
- **null**: This type is used when a data type needs to be specified but no actual value needs to be communicated. For example, an enum (described below) that represents a simple choice between multiple options, with no associated data with each. `null` is the only value of this type.

### Data structures

These types are built out of other types.

- **array[T]**: multiple values of type T in a specific order. Example values of array[int]: `[30, 5]`, `[30]`, `[5, 30, 29]`, `[]`
- **struct[field1: T1, field2: T2, ... ]**: a value consisting of one value from each of the types T1, T2, ... . Example values of struct[foo: int, bar: string]: `[foo: 3, bar: hello]`, `[foo: 50, bar: world]`
- **enum[case1:T1 / case2:T2 / ... ]**: a value that could be any one of the types T1, T2, ... . (If all the types are null, this represents a simple choice between multiple cases.) Example values of enum[foo: int, bar: string, baz: null]: `foo:30`, `bar:hello`, `baz:null` To clarify, each of these 3 examples is a different value of type enum[foo: int, bar: string, baz: null].

Each of these is not just one type, but a whole category of types. array[integer] is a different type than array[string]. Also data structures can be built out of other data structures, like struct[foo: enum[bar: integer / baz: boolean], qux: array[array[string]]]. One example value of this type would be `[foo: baz:true, qux: [['the', 'quick'], ['brown', 'fox', 'jumps']]]`.

## Blocks

- _primitive literals_
  - integer literal ✅
  - boolean literal
  - string literal
  - character literal
- _data structure literals_
  - array literal ✅
  - struct literal
  - enum literal
- struct field getter
- function call ✅
- function literal
- _for use inside function literals_
  - argument
  - return
- definition
- reference ✅


# Implementation