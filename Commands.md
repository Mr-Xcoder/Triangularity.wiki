Note that **n** represents the only argument of a function of arity 1, **a** and **b** represent the arguments of function of arity 2. Here is a list of Triangularity commands (there are still some to be added, WIP):

Symbol|Function|Notes / Usage Rules
------|--------|---------------------
`"`|Begin and end a string literal.|The whole string must be on the same line. There cannot be any `"`s in a string literal.
`)`|Push a **0** onto the stack.|Precedes an integer literal.
`@`|Increment. Return **n + 1**.| –
`P`|Pop. Discard **n**.| –
`!`|Logical negation of **n**.| –
`r`|List the integers in the range **[b, a)**.| –
`E`|Evaluate **n**. `eval()` in Python. | –
`I`|Input at index **n**.|0-based, modular.
`S`|Switch to the other stack.| –
`>`|**1** if **b > a**, else **0**.| –
`<`|**1** if **b < a**, else **0**.| –
`=`|**1** if **b = a**, else **0**.| –
`+`|Addition. Return **a + b**.| –
`_`|Negative. Return **- n**.| –
`/`|Division. Return **b / a**.| –
`i`|Cast to int. Return **int(n)**.| –
<code>`</code>|Cast to string. Return **str(n)**.| –
`L`|Length. Return **len(n)**.| –
`W`|Wrap stack to an array. Return **[stack]**.| –
`a`|Append the top of the active stack to the other stack.| –
`s`|Swap. Push **b, a**.| –
`R`|Reverse. Push **n** reversed.| –

