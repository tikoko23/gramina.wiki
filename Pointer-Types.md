# Syntax
A pointer to type `T` is expressed as `T&`. Multiple `&` can be chained together to signify nested indirection.
| Type     | Representation |
|----------|----------------|
| `int&`   | Pointer to integer
| `int&&`  | Pointer to an integer pointer
| ...      | ...

# Constness
The `const` keyword may act as a type modifier for the pointer itself.
Pointers to a constant type (`const int&` etc.) do not have special syntax. The language treats the `const` as a modifier for `int` and the pointed type is interpreted as `const int`. Please refer to the table below.

These examples are for the `int` type, but any other type (including pointer types) can be used instead of `int`.
| Type               | Pointer value is reassignable | Pointed value is modifiable |
|--------------------|-------------------------------|-----------------------------|
| `int&`             | Yes                           | Yes                         |
| `const int&`       | Yes                           | No                          |
| `int const&`       | No                            | Yes                         |
| `const int const&` | No                            | No                          |

# Conversions

A pointer of type `P&` may be implicitly converted to a pointer of type `Q&` if all of the following criteria are met:
- `P` is the samA pointer of type `P&` may be explicitly casted to an integral of type `I`.e type as `Q`.
- `P` and `Q` have the same constness, or `Q` is `const` and `P` is not.

The following pointer-to-integer and integer-from-pointer conversions are allowed:
- A pointer of type `P&` may be explicitly casted to an integral type `I`.
- An integral value of type `I` may be explicitly casted to a pointer type `P&`.

If the result does not fit into the casted type, regular integer truncation takes place.

# Operator Interactions
Applying the dereference operator (`@`) on a pointer type `T&` evaluates into an lvalue of type `T`.

Arithmetic `+` can be used between a pointer type `P&` and an integral type `I`. Such expressions are commutative and evaluate to an rvalue of type `P&`.
The expression `p + i`, where `p` is of type `P&` and `i` is of type `I`, evaluates to "`p` offset by `i`". Refer to the [Offset](#offset) section for more information.

Arithmetic `-` can be used between a pointer type `P&` and an integral type `I`. This is equivalent to `p + (-i)`, where `p` is of type `P&` and `i` is of type `I`.

Arithmetic `-` can be used between two values of type `P&`. Such expressions evaluate to an rvalue of type `long`.
The expression `p1 - p2`, where `p1` and `p2` are values of type `P&`, evaluates to `p1`'s offset to `p2`. Refer to the [Offset](#offset) section for more information.

The subscript operator (`[]`) can be used on a scriptee of type `P&` if the scripter is of an integral type.
The expression `p[i]`, where `p` is of type `P&` and `i` is of type `I`, is equivalent to `@(p + i)`.

# Offset
To calculate `p + i`, where `p` is of pointer type `P&` and `i` is of integral type `I`, the following operations take place:
- Size of `P` with padding is calculated
- The calculated size is multiplied by `i`
- The product is added to `p`, as if `p` was an unsigned integer of pointer width.
- The result is interpreted as `P&`