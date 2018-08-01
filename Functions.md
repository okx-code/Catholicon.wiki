This page specifies all the functions in Catholicon, and what arguments they take. Inputs are automatically coerced to the required type if possible, but output types are strict. **x** specifies the first argument to a function, **y** the second. Valid types are: any, str, num, int, flt, bool, list[], tuple[], stream[], fun(), escape(), vec[]

vec[] means something is vectorisable.

The difference between `fun()` and `escape()` is that `fun()` is an Elixir anonymous function, and `escape()` is a function represented by the code.

| Name | Spec | Function |
|-------|------|----------|
| `Ȧ` | `vec[str, str -> str]` | Concatenate **x** with **y**.
| `Ḃ` | `any, any -> list[any, any]` | Yields a list with the two arguments as its contents
| `Ċ` | `-> any` | Retrieves and evaluates a line of input.
| `Ḋ` | `vec[num -> flt]` | Increment.
| `Ė` | `vec[str, int]` | Convert **x** from base **y** to base 10.
| `Ḟ` | `vec[int, int]` | Convert **x** from base 10 to base **y**.
| `Ġ` | `vec[str -> str]` | Returns the first character of **x**.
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
| `A` | `any -> any` | Assign **x** to the variable A.
| `B` | `-> any` | Read variable A.
| `C` | `-> int` | Read the last literal integer created. Example: `+10C` is `20`.
| ` ` | `any -> any` | Yield; return **x**. Can be used to separate arguments (ie `Ȧ1 2` is `12`)
| `!` | `escape(-> any) -> any` | Execute **x** until it returns the same value twice in a row. In replacement for the lack of a value, uses the previous value or the input for the first exeuction.
| `#` | `any -> fun` | Convert **x** into a function.
| `$` | `fun -> any` | Run the function **x**.
| `&` | `escape(-> any) -> fun(-> any)` | Escape. Example: `$%1` returns 1, as `%1` returns `fn -> 1` and `$` evaluatates it. This is different to `#` as does not evaluate the code, and instead escapes it. It is then evaluated when the method is called.
| `%` | `vec[int, int -> int]` | Modulo.
| `'` | `escape(-> any) -> str` | Convert to a string.
| `*` | `vec[num, num -> num]` | Multiply.
| `+` | `vec[num, num -> num]` | Add.
| `,` | `any -> any` | Print with newline.
| `-` | `vec[num, num -> num]` | Subtract.
| `.` | `any -> any` | Print without newline.
| `/` | `vec[num, num -> num]` | Divide.
| `:` | `list[any], list[any] -> list[any]` | List concatenate.
| `;` | `list[any], list[any] -> list[any]` | List subtraction; removes the first occurrence of an item in **x** for each item in **y**.
| `<` | `vec[num, num -> bool]` | Less than?
| `=` | `vec[any, any -> bool]` | **x** == **y**
| `>` | `vec[num, num -> bool]` | Greater than?
| `{` | `vec[num, num -> bool]` | Less than or equal to?
| `\|` | `vec[any, any -> bool]` | **x** === **y**
| `}` | `vec[num, num -> bool]` | Less Greater or equal to?
| `~` | n/a | Close escaped code. Example: `='a~"a"` > `=('a~, "a")` > `true`.
| `²` | `vec[num -> flt]` | **x** * **x**
| `√` | `vec[num -> flt]` | Square root.
| `≠` | `vec[any, any -> bool]` | **x** != **y**
| `½` | `-> flt` | 0.5

# Special

You can also represent positive integers by typing them in normally. `Ḋ99` is `100`.
Strings can be represented with double quote marks: `Ȧ"a""b"` is `ab`.