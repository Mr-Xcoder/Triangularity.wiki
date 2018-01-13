Note that **n** represents the only argument of a function of arity 1, **a** and **b** represent the arguments of function of arity 2. Here is a list of Triangularity commands:

Symbol|Function|Notes / Usage Rules
------|--------|---------------------
`"`|Begin and end a string literal.|The whole string must be on the same line. There cannot be any `"`s in a string literal.
`)`|Push a **0** onto the stack.|Precedes an integer literal.
`@`|Increment. Return **n + 1**.| –
`P`|Pop. Discard **n**.| –
`!`|Logical negation of **n**.| –
`r`|List the integers in the range **[b, a)**.| –
`E`|Evaluate **n**. `eval()` in Python. | –
`I`|Input at index **n**.| Modular, 0-based.
`S`|Switch to the other stack.| –
`>`|Check whether **b > a**.| –
`<`|Check whether **b < a**.| –
`=`|Check whether **b** equals **a**.| –
`+`|Addition. Return **a + b**.| –
`_`|Negative. Return **- n**.| –
`/`|Division. Return **b / a**.| –
`i`|Cast to int. Return **int(n)**.| –
<code>`</code>|Cast to string. Return **str(n)**.| –
`L`|Length. Return **len(n)**.| –
`W`|Wrap stack to an array. Return **[stack]**.| –
`w`|Wrap into an array. Return **[n]**.| –
`a`|Append the top of the active stack to the other stack.| –
`s`|Swap. Push **b, a**.| –
`R`|Reverse. Push **n** reversed.| –
`^`|Exponentiation. Push **b<sup>a</sup>**.| –
`h`|Head. Return `b[:a % len(b)]`.| Modular, 0-based.
`t`|Tail. Return `b[a % len(b):]`.| Modular, 0-based.
`u`|Sum. Return the sum of **n**.| –
`O`|Sort. Return an ordered version of **n**.| –
`m`|Indexing. Return `b[a % len(b)]`.| Modular, 0-based.
`l`|Return the indices of **b** where **a** occurs. | 0-based.
`D`|Duplicate. Push **n, n**.| –
`d`|Divisors.| Only includes positive divisors.
`p`|Check whether **n** is prime.| –
`J`|Join **a** with separator **b**.| –
`C`|Count the occurrences of **b** in **a**.| –
`c`|Chr (from ASCII value to character). Push **chr(n)**.| Uses Python's built-in.
`o`|Ord (from character to ASCII value). Push **ord(n)**.| Uses Python's built-in.