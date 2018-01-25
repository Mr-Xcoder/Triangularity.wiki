## 1. Map

"Map" is the operator that helps you iterate over an object (either a list or a string), and apply a function to it.

**Syntax:** It is represented by the character `M` and it is bounded (ended) using the character `}`. It applies the code between `M` and `}` for each element of the object you iterate on.

**Example:** Let's say you have a list of integers given as input, and you want to increment each of them by **1**. Then this code should do it:

```
..)..
.IEM.
@}...
```

[Try it online!](https://tio.run/##KynKTMxLL81JLMosqfz/X09PU0@PS8/T1VePy6FWT0/v//9oUx0FIx0F81gA "Triangularity – Try It Online")

**Details:** For each element in the given object, create a separate stack containing that element only and apply the given code. Once the execution finished, it appends the top of the created stack to a list. After each element is handled, the list is appended to the main stack.