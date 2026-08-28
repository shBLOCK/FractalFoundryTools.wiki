# Stack
Assembled shapes in FF act like a stack (LIFO, last-in-first-out) data structure, since disassembling always gives you the last shape you assembled to it (and the rest of the shape of course).

# Array
Many shapes assembled together in the same axis can be used as an "array".<br>
Really it is no different from a stack, and you can only access such an "array" like a stack.
But just note that I like to refer to these shapes as arrays when appropriate,
and I consider the first item you can disassemble off the array shape as the first element,
which is confusingly the last item you assemble to the array shape due to the LIFO behavior.<br>
Also note that some operations that seem trivial are actually not. e.g. You may think concatenating two arrays is as simple as assembling them together, but that's actually not the case since when disassembling that you get the two arrays back, not the first element of the new array that we want to make. Btw, I did make a suggestion post on Discord about adding new advanced modes to the disassembler which would make arrays a lot easier to work with if implemented.

# Stream (iterating arrays)
To process each item in an "array shape", we need a way to iterate through it.<br>
A simple mechanism like this can be used to iterate through an array.
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/502bdeac-beca-4130-aa50-df52e9ab94c8" />
But a problem arises when we want to collect (assemble) all the processed shapes back into an array: we don't know where the start and the end are.<br>

So, I came up with the concept of "streams" to solve this problem. A stream is a "start marker shape", followed by some number (at least one) arbitrary shape, then followed by an "end marker shape". By detecting the start and end markers we can assemble an array from a stream of shapes without issue.<br>
I like to use 2-atom Y-rods as start markers and 3-atom Y-rods as end markers, you may see me referring to this protocol as `S=Y2,E=Y3`.<br>
Streams are not the most intuitive to think about, but they are very powerful.

If you are familiar with programming languages, iterators in different programming languages are a good analogue for streams.
Most operations that you could do to iterators (e.g. concat, zipping, flatten, etc.) you could also do with streams.

Here is a basic NF design to iterate an array shape and output a stream:
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/123f6404-5f94-49ae-a36a-2db88ab3d807" />
It's made of 3 parts:
1. Sync the input array with start marker, start marker goes straight to the output and the array goes to part 2.
2. Iterate (repeatedly disassemble elements from the array), when there's only a single element remaining, go to part 3.
3. Sync the end marker with the last element and output them both in sequence.
Note that I added some extra length to belt connection part 3 to output to increase timing tolerance to avoid the end marker arriving earlier than the start marker (race condition).