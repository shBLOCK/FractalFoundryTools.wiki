Shapes in FF have a few interesting properties that make them good carriers for data, state, and signals.

# Representing data
There are many ways to represent data with shapes in FF.
Two of the most obvious and commonly used strategies here are:
- Color of a single atom: there are 4 types of atoms in FF currently which can be used to represent 4 different states. Most notably, I use blue and yellow to represent false and true or binary 0 and 1.
- Size (width, height, etc.) of a shape: the size properties of a shape can be used to represent a number. When representing numbers this way, addition between two numbers is trivial (just assemble two "number shapes" together).

# Packing data
A very important property of shapes in FF is that you can assemble any two shapes together with assemblers. This can be used to pack multiple "data shapes" into a data structure, or associating one data with another.

# Marking data (with other data)
Since shapes have multiple properties that can be inspected by splitters, you could use marker shapes to mark another data-carrying shape in a way that is detectable without disassembling the two shapes.
e.g. A X-axis rod made of blue and yellow atoms representing a binary number can be "marked" with Y-axis rods of varying height. Then with splitters you could detect the marking with the biggest height, or if the shape is marked or not.