This page specifies all the functions in Catholicon, and what arguments they take. Inputs are automatically coerced to the required type if possible, but output types are strict. **x** specifies the first argument to a function, **y** the second. Valid types are: any, str, num, int, flt, bool, atom, list[], tuple[], stream[], fun(), escape(), vec[], two_char()

vec[] means something is vectorisable.

The difference between `fun()` and `escape()` is that `fun()` is an Elixir anonymous function, and `escape()` is a function represented by the code. two_char() means the function uses the next character in the code.

| Name | Spec | Function |
|-------|------|----------|
| `Ȧ` | `vec[str, str -> str]` | Concatenate **x** with **y**.
| `Ḃ` | `any, any -> list[any, any]` | Yields a list with the two arguments as its contents
| `Ċ` | `-> any` | Retrieves and evaluates a line of input.
| `Ḋ` | `vec[num -> flt]` | Increment.
| `Ė` | `vec[str, int]` | Convert **x** from base **y** to base 10.
| `Ḟ` | `vec[int, int]` | Convert **x** from base 10 to base **y**.
| `Ġ` | `vec[str -> str]` | Removes the first character of **x**.
| `Ḣ` | `int -> list[int]` | 0..**x**
| `İ` | `int -> list[int]` | 1..**x**
| `J̇` | `int, int -> list[int]` | **x**..**y**
| `K̇` | `list[any] -> any` | Picks a random element from **x**.
| `L̇` | `int -> list[int]` | Digits.
| `Ṁ` | `list[int] -> int` | Undigits.
| `Ṅ` | `list[num] -> num` | Sum.
| `Ȯ` | `list[num] -> num` | Product.
| `Ṗ` | `vec[str -> int]` | Convert **x** from base 2 to base 10.
| `Q̇` | `vec[int -> str]` | Convert **x** from base 10 to base 2.
| `Ṙ` | `vec[int -> bool]` | Is even?
| `Ṡ` | `vec[int -> bool]` | Is odd?
| `Ṫ` | `vec[num -> num]` | Decrement.
| `U̇` | `vec[int -> int]` | Bit count; count the number of one bits in the binary representation of **x**.
| `V̇` | `vec[int, int -> int]` | GCD.
| `Ẇ` | `vec[num -> num]` | Absolute.
| `Ẋ` | `vec[num -> int]` | Ceil.
| `Ẏ` | `vec[num -> int]` | Floor.
| `Ż` | `vec[num -> int]` | Round.
| `ȧ` | `vec[str -> str]` | Upcase.
| `ḃ` | `vec[str -> str]` | Downcase.
| `ċ` | `vec[str -> str]` | Trim; remove leading and trailing whitespace.
| `ḋ` | `vec[flt -> str]` | Returns a fraction in its most simplified form as a string, ie `ḋ"0.8"` is `4/5`.
| `ė` | `vec[str -> flt]` | Split by `/` and divide. Example: `ė"4/5"` is `0.8`.
| `A` | `any -> any` | Assign **x** to the variable A.
| `B` | `-> any` | Read variable A (default: 2)
| `C` | `-> int` | Read the last literal integer created. Example: `+10C` is `20` (default: 0)
| `D` | `-> any` | Read the current value in a loop (default: 1)
| `E` | `-> int` | 10
| `F` | `-> int` | 100
| `G` | `-> int` | 1000
| `H` | `-> any` | The first input
| `I` | `-> int` | 500.
| `a` | `num -> num` | 1 - **x**
| `b` | `-> flt` | Returns a uniformly random number **[0, 1)**
| `c` | `-> flt` | Returns a normal deviate float - that is, the mean is 0 and the standard deviation is 1.
| `d` | `vec[str -> bool]` | Is empty?
| `e` | `str -> any` | Evaluate.
| ` ` | `any -> any` | Yield; return **x**. Can be used to separate arguments (ie `Ȧ1 2` is `12`)
| `!` | `escape(-> any) -> any` | Execute **x** until it returns the same value twice in a row. In replacement for the lack of a value, uses the previous value or the input for the first exeuction.
| `#` | `any -> fun` | Convert **x** into a function.
| `$` | `fun -> any` | Run the function **x**.
| `&` | `escape(-> any) -> fun(-> any)` | Escape. Example: `$%1` returns 1, as `%1` returns `fn -> 1` and `$` evaluatates it. This is different to `#` as does not evaluate the code, and instead escapes it. It is then evaluated when the method is called.
| `%` | `vec[int, int -> int]` | Modulo.
| `'` | `escape(-> any) -> str` | Convert to a string.
| `(` | `any -> any` | Print with newline.
| `)` | `any -> any` | Print without newline.
| `*` | `vec[num, num -> num]` | Multiply.
| `+` | `vec[num, num -> num]` | Add.
| `,` | `num -> num` | Multiply by 1000.
| `-` | `vec[num, num -> num]` | Subtract.
| `.` | `num -> num` | Divide by 100.
| `)` | `any -> any` | Print without newline.
| `/` | `vec[num, num -> num]` | Divide.
| `:` | `list[any], list[any] -> list[any]` | List concatenate.
| `;` | `list[any], list[any] -> list[any]` | List subtraction; removes the first occurrence of an item in **x** for each item in **y**.
| `<` | `vec[num, num -> bool]` | Less than?
| `=` | `vec[any, any -> bool]` | **x** == **y**
| `>` | `vec[num, num -> bool]` | Greater than?
| `?` | `two_char() -> str` | Get the next character literally.
| `@` | `escape(-> any) -> str` | Codepoints.
| `_` | `vec[to_char(any) -> any]` | Two character monads - see below.
| <code>`</code> | `two_char() -> any` | Two character nilads - see below.
| `{` | `vec[num, num -> bool]` | Less than or equal to?
| `\|` | `vec[any, any -> bool]` | **x** === **y**
| `}` | `vec[num, num -> bool]` | Less Greater or equal to?
| `ḟ` | `vec[str, str -> list[str]]` | Split **x** on **y**.
| `ġ` | `vec[str, str -> int]` | Count the amount of times **y** appears in **x**.
| `ḣ` | `vec[str, int -> str]` | Get the character at element **y** modulo the length of **x** in **x**.
| `i̇ ` | `vec[list -> int]` |  Length. Works on strings and integers too.
| `j̇` | `num, escape(num -> bool) -> list[num]` | Decompose **x** into the largest values matching **y**. Example: `j̇35k̇√` -> `decompose(35, num -> is_whole_num(sqrt(num)))` decomposes into square numbers and returns `[25, 9, 1]`
| `k̇` | `vec[num -> bool]` | Is whole number?
| `l̇` | `list[any], escape(any -> any) -> list[any]` | Map each element of the **x** by **y**.
| `ṁ` | `vec[str, int -> str]` | Pad **x** by leading spaces to length **y**.
| `ṅ` | `vec[str, int -> str]` | Pad **x** by trailing spaces to length **y**.
| `ȯ` | `vec[int -> int]` | Factorial.
| `ṗ` | `vec[num, num -> num]` | Maximum.
| `q̇` | `vec[num, num -> num]` | Minimum.
| `ṙ` | `vec[num, num -> num]` | Power.
| `ṡ` | `vec[num -> int]` | Square root, then floor.
| `ṫ` | `vec[int, int -> int]` | LCM.
| `u̇` | `vec[str -> str]` | Decode from base 16.
| `v̇` | `vec[str -> str]` | Encode into base 16.
| `ẇ` | `vec[str -> str]` | Decode from base 32. 
| `ẋ` | `vec[str -> str]` | Encode into base 32.
| `ẏ` | `vec[str -> str]` | Decode from base 64.
| `ż` | `vec[str -> str]` | Encode into base 64.
| `Ạ` | `vec[num -> num]` | Halve.
| `Ḅ` | `vec[num -> num]` | Double.
| `C̣` | `vec[int], list[any] -> vec[any]` | Get the element **x** in the list **y**. Can vectorise to getting multiple elements in a list.
| `Ḍ` | `any -> list[any]` | Group by consecutive elements.
| `Ẹ` | `list[num] -> list[num]` | Cumulative sum.
| `F̣` | `list[any] -> list[any]` | Flattens a list of nested lists.
| `G̣` | `list[any] -> escape(any -> any)` | Reduce by the implicit variable and the loop variable.
| `Ḥ` | `vec[int -> list[int]]` | Prime factors.
| `Ị` | `list[any] -> any` | Head; get the first element
| `J̣` | `list[any] -> list[any]` | Tail; get everything but the first element.
| `Ḳ` | `list[num] -> list[num]` | Deltas; differences between elements.
| `Ḷ` | `list[any] -> any` | Maximum.
| `Ṃ` | `list[any] -> any` | Minimum.
| `Ṇ` | `two_char(), list[any] -> list[any]` | Map over the next character. `Ṇi̇` finds the length of each element in **y** (but you can also use `P̣`)
| `Ọ` | `list[any], int` | Duplicate each element of **x**, **y** times.
| `P̣` | `list[list[any]]` | Length of each for each in **x**.
| `Q̣` | `list[any], vec[any] -> vec[any]` | Count the amount of **y** in **x**.
| `~` | n/a | Close escaped code. Example: `='a~?a` -> `=('a~, ?a)` results in `true`.
| `²` | `vec[num -> flt]` | **x** * **x**
| `√` | `vec[num -> flt]` | Square root.
| `≠` | `vec[any, any -> bool]` | **x** != **y**
| `½` | `-> flt` | 0.5

# ` nilads

| Name | Value |
| ---- | ----- |
| <code>`Ȧ</code> | 16
| <code>`Ḃ</code> | 32
| <code>`Ċ</code> | 64
| <code>`Ḋ</code> | abcdefghijklmnopqrstuvwxyz
| <code>`Ė</code> | 3.141592653589793
| <code>`Ġ</code> | 1.618033988749895
| <code>`Ḟ</code> | 6.283185307179586
| <code>`Ḣ</code> | 2<sup>7
| <code>`İ</code> | 2<sup>8</sup> - 1
| <code>`J̇</code> | 2<sup>8
| <code>`K̇</code> | 2<sup>9
| <code>`L̇</code> | 2<sup>10
| <code>`Ṁ</code> | 2<sup>11
| <code>`Ṅ</code> | 2<sup>15
| <code>`Ȯ</code> | 2<sup>16
| <code>`Ṗ</code> | 2<sup>31
| <code>`Q̇</code> | 2<sup>32
| <code>`Ṙ</code> | 2<sup>63
| <code>`Ṡ</code> | 2<sup>64
| <code>`Ṫ</code> | 1/3
| <code>`U̇</code> | 1/4
| <code>`V̇</code> | 1/5
| <code>`Ẇ</code> | 2/3
| <code>`Ẋ</code> | 3/4
| <code>`Ẏ</code> | 2/5
| <code>`Ż</code> | 3/5
| <code>`ȧ</code> | 4/5
| <code>`ḃ</code> | 16

# _ monads

| Name | Spec | Value |
| ---- | ---- | ----- |
| `_Ȧ` | `num -> num` | **x** * 10
| `_Ḃ` | `num -> num` | acos(**x**)
| `_Ċ` | `num -> num` | acosh(**x**)
| `_Ḋ` | `num -> num` | asin(**x**)
| `_Ė` | `num -> num` | asinh(**x**)
| `_Ḟ` | `num -> num` | atan(**x**)
| `_Ġ` | `num -> num` | atanh(**x**)
| `_Ḣ` | `num -> num` | cos(**x**)
| `_İ` | `num -> num` | cosh(**x**)
| `_J̇` | `num -> num` | erf(**x**) - error function
| `_K̇` | `num -> num` | erfc(**x**) - 1-erf(**x**)
| `_L̇` | `num -> num` | exp(**x**)
| `_Ṁ` | `num -> num` | log(**x**)
| `_Ṅ` | `num -> num` | log10(**x**)
| `_Ȯ` | `num -> num` | log2(**x**)
| `_Ṗ` | `num -> num` | sin(**x**)
| `_Q̇` | `num -> num` | sinh(**x**)
| `_Ṙ` | `num -> num` | tan(**x**)
| `_Ṡ` | `num -> num` | tanh(**x**)
| `_Ṫ` | `str -> atom` | Convert to an atom.

# Special

You can also represent positive integers by typing them in normally. `Ḋ99` is `100`.
Strings can be represented with double quote marks: `Ȧ"a""b"` is `ab`.