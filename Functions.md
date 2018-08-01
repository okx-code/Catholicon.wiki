This page specifies all the functions in Catholicon, and what arguments they take. Inputs are automatically coerced to the required type if possible, but output types are strict. **x** specifies the first argument to a function, **y** the second. Valid types are: any, str, fun, num, int, flt, bool, list[], tuple[], stream[]

| Name | Spec | Function |
|-------|------|----------|
| ` ` | `any -> any` | Yield; return **x**. Can be used to separate arguments (ie `Ȧ1 2` is `12`)
| `#` | `any -> fun` | Convert **x** into a function.
| `$` | `fun -> any` | Run the function **x**.
| `%` | `any -> fun(-> any)` | Escape. Example: `$%1` returns 1, as `%1` returns `fn -> 1` and `$` evaluatates it. This is different to `#` as does not evaluate the code, and instead escapes it. It is then evaluated when the method is called.
| `Ȧ` | `str, str -> str` | Concatenate **x** with **y**.
| `Ḃ` | `any, any, list[any, any]` | Yields a list with the two arguments as its contents
| `Ċ` | `-> any` | Retrieves and evaluates a line of input.
| `Ḋ` | `num -> flt` | Increment.
| `Ė` | `str, int` | Convert **x** from base **y** to base 10.
| `Ḟ` | `int, int` | Convert **x** from base 10 to base **y**.
| `Ġ` | `str -> str` | Returns the first characters of **x**.
| `Ḣ` | `int -> list[int]` | 0..**x**
| `İ` | `int -> list[int]` | 1..**x**
| `J̇` | `int, int -> list[int]` | **x**..**y**
| `=` | `any, any -> bool` | **x** == **y**
| `²` | `num -> flt` | **x** × **x**
| `√` | `num -> flt` | Square root.
| `≠` | `any, any -> bool` | **x** != **y**
| `½` | `-> flt` | 0.5.

# Special

You can also represent positive integers by typing them in normally. `Ḋ99` is `100`.
Strings can be represented with double quote marks: `Ȧ"a""b"` is `ab`.