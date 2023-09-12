Every value in Graphical Functional Programming has a type.

## Primitive types

- **integer**: any integer (no limits). Example values: `3`, `52`, `-18`, `123456789`
- **boolean**: `true` or `false`
- **string**: a unicode string. Example values: `Hello`, `Hello world!`, `español`, `తెలుగు`
- **character**: a unicode code point. Example values: `n`, `ñ`, `త`
- **null**: This type is used when a data type needs to be specified but no actual value needs to be communicated. For example, an enum (described below) that represents a simple choice between multiple options, with no associated data with each. `null` is the only value of this type.

## Data structures

These types are built out of other types.

- **array[T]**: multiple values of type T in a specific order. Example values of array[int]: `[30, 5]`, `[30]`, `[5, 30, 29]`, `[]`
- **struct[field1: T1, field2: T2, ... ]**: a value consisting of one value from each of the types T1, T2, ... . Example values of struct[foo: int, bar: string]: `[foo: 3, bar: hello]`, `[foo: 50, bar: world]`
- **enum[case1:T1 / case2:T2 / ... ]**: a value that could be any one of the types T1, T2, ... . (If all the types are null, this represents a simple choice between multiple cases.) Example values of enum[foo: int, bar: string, baz: null]: `foo:30`, `bar:hello`, `baz:null` To clarify, each of these 3 examples is a different value of type enum[foo: int, bar: string, baz: null].

Each of these is not just one type, but a whole category of types. array[integer] is a different type than array[string]. Also data structures can be built out of other data structures, like struct[foo: enum[bar: integer / baz: boolean], qux: array[array[string]]]. One example value of this type would be `[foo: baz:true, qux: [['the', 'quick'], ['brown', 'fox', 'jumps']]]`.
