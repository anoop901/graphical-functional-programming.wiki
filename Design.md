**Graphical Functional Programming** allows the user to create computer programs by putting together blocks (as opposed to by typing code). Graphical Functional Programming is capable of creating programs for processing data that would traditionally be written in a code-based programming language. These programs are structured using the principles of [functional programming](https://en.wikipedia.org/wiki/Functional_programming).

# Behavior

A program consists of multiple connected blocks.

## Flow of data

Blocks can accept values as input and produce values as output. The connections between blocks move these values from block to block. Every block produces exactly one value as output. Some blocks accept zero or more values as input, depending on the type of block.

## Connections

Blocks can be connected in 2 ways: by nesting, or by a line.

### Unconnected block

Blocks that can accept input values start out with empty terminals indicating where another block can connect. These are represented by empty circles.

![unconnected-block](https://github.com/anoop901/graphical-functional-programming/assets/4141909/9f969259-4bc2-4dea-b3a5-99025e21e594)


### Nesting

When one block is nested inside another block, the value produced by the inner block is passed to the outer block. In this example, the value produced by Block A and the value produced by Block B are both accepted as inputs by Block C.

![nested-blocks@2x](https://github.com/anoop901/graphical-functional-programming/assets/4141909/306d1462-1772-4a55-bbe5-e081021d9df0)

With nesting, the value produced by a block can only be passed to one other block.

### Line connection

Alternatively, a line can be used to connect two blocks. A line connection starts from the bottom edge of the block producing the value as its output, and ends at a solid circle within the block accepting the value as its input. In this example, as before, the value produced by Block A and the value produced by Block B are both accepted as inputs by Block C.

![line-connected-blocks (1)](https://github.com/anoop901/graphical-functional-programming/assets/4141909/6f83c5a2-12f2-45d8-8aa4-e364ecb423f7)

But line connections also allow the possibility of a value produced by a single block to be passed to multiple other blocks. Here, the value produced by Block B is passed to both Block C and Block D.

# Implementation