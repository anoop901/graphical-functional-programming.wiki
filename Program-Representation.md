A program consists of multiple connected blocks. There is a variety of different [types of blocks](Types-of-Blocks) available in Graphical Functional Programming.

# Flow of data

Blocks can accept values as input and produce values as output. Every value has one of various [value types](Value-Types). The connections between blocks move these values from block to block. Every block produces exactly one value as output. Some blocks accept zero or more values as input, depending on the [type of block](Types-of-Blocks).

# Connections

Blocks can be connected in 2 ways: by nesting, or by a line.

## Unconnected block

Blocks that can accept input values start out with empty terminals indicating where another block can connect. These are represented by empty circles.

![unconnected-block (2)](https://github.com/anoop901/graphical-functional-programming/assets/4141909/353b8a65-70bf-462a-abf3-fc0b25a7f22e)

## Nesting

When one block is nested inside another block, the value produced by the inner block is passed to the outer block. In this example, the value produced by Block A and the value produced by Block B are both accepted as inputs by Block C.

![nested-blocks (3)](https://github.com/anoop901/graphical-functional-programming/assets/4141909/d46b01ca-51c6-4b5b-bcc4-85145a4e36a1)

With nesting, the value produced by a block can only be passed to one other block.

## Line connection

Alternatively, a line can be used to connect two blocks. A line connection starts from the bottom edge of the block producing the value as its output, and ends at a solid circle within the block accepting the value as its input. In this example, as before, the value produced by Block A and the value produced by Block B are both accepted as inputs by Block C.

![line-connected-blocks (3)](https://github.com/anoop901/graphical-functional-programming/assets/4141909/aa41101c-15a6-4a76-9a89-f56a291f01dc)

But line connections also allow the possibility of a value produced by a single block to be passed to multiple other blocks. Here, the value produced by Block B is passed to both Block C and Block D.
