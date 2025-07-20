# List of Operators
Operators marked with "*" are not yet implemented.
| Member            | Description               |
|-------------------|---------------------------|
| `:`               | Property                  |
| `.`               | Member                    |
| `::`              | Static member*            |

| Arithmetic        | Description (secondary)   |
|-------------------|---------------------------|
| `+`               | Addition (identity)       |
| `-`               | Subtraction (negation)    |
| `*`               | Multiplication            |
| `/`               | Division                  |
| `%`               | Remainder                 |

| Logic             | Description               |
|-------------------|---------------------------|
| `&&`              | Logical AND               |
| `\|\|`            | Logical OR                |
| `!`               | Logical NOT*              |
| `\\`              | Logical XOR               |
| `<`               | Less than                 |
| `>`               | Greater than              |
| `<=`              | Less than or equal        |
| `>=`              | Greater than or equal     |
| `==`              | Equality                  |
| `!=`              | Inequality                |

| Access            | Description               |
|-------------------|---------------------------|
| `[...]`           | Subscript                 |
| `(...)`           | Call                      |
| `[a..b]`          | Slice*                    |
| `~>`              | Extract*                  |
| `<~`              | Insert*                   |
| `@`               | Dereference               |
| `&`               | Address-of                |

_Extract_ and _Insert_ are pseudo-operators. They are intended to be used by operator overloads for stream-based I/O.

In an expression such as `lhs[a..b]`:
- `a` may be omitted if `lhs` is a value of type array, slice or pointer.
- `b` may be omitted if `lhs` is a value of type array or slice.

In an expression such as `a[b]`:
- `a` is the _scriptee_.
- `b` is the _scripter_.

| Assignment        | Description               |
|-------------------|---------------------------|
| `=`               | Assignment                |
| `+=`              | Addition assignment       |
| `-=`              | Subtraction assignment    |
| `*=`              | Multiplication assignment |
| `/=`              | Division assignment       |
| `%=`              | Remainder assignment      |
| `~=`              | Concatenation assignment* |

| Other             | Description               |
|-------------------|---------------------------|
| `\T(...)`         | Explicit Cast             |
| `~`               | Concatenation*            |
| `<<`              | Leftshift*                |
| `>>`              | Rightshift*               |
| `?`               | Rethrow*                  |
| `??`              | Fallback*                 |

| Alternate         | Description               |
|-------------------|---------------------------|
| `` \|\|` ``       | Alternate OR*             |
| `` \\` ``         | Alternate XOR*            |
| `` &&` ``         | Alternate AND*            |
| `` !` ``          | Alternate NOT*            |

The alternate version of logical operators are used with integral types. They correspond to the appropriate bitwise operations

# Precedence

|    | Operator         |
|----|------------------|
| -  | `\T(...)` (cast is treated as a value)
| 1  | `::` `:` `.`<br>`(...)` `[...]` `[a..b]`
| 2  | `?`
| 3  | `+` `-` (unary)<br>`!` `@` `&`<br>`` !` ``
| 4  | `~`*
| 5  | `*` `/` `%`
| 6  | `+` `-`
| 7  | `<<`* `>>`*
| 8  | `<~`* `~>`*
| 9  | `<` `<=`<br>`>` `>=`
| 10 | `==` `!=`
| 11 | `` &&` ``
| 12 | `` \\` ``
| 13 | `` \|\|` ``
| 14 | `&&`
| 15 | `\\`
| 16 | `\|\|`
| 17 | `??`
| 18 | `=`<br>`+=` `-=`<br>`*=` `/=` `%=`<br>`~=`