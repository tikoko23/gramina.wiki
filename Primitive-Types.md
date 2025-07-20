# List of Primitive Types
| Type      | Size (bytes) | Kind
|-----------|--------------|------
| `bool`    | 1            | Single bit unsigned integer
| `byte`    | 1            | Signed integer
| `ubyte`   | 1            | Unsigned integer
| `short`   | 2            | Signed integer
| `ushort`  | 2            | Unsigned integer
| `int`     | 4            | Signed integer
| `uint`    | 4            | Unsigned integer
| `long`    | 8            | Signed integer
| `ulong`   | 8            | Unsigned integer
| `float`   | 4            | Single-precision floating point number
| `double`  | 8            | Double-precision floating point number

# Implicit Conversion Rules
Implicit conversion between primitive types `P` and `Q` is possible if any of the following criteria are met:
- `P` and `Q` are both integer types of the same signedness
- `P` and `Q` are both floating point types.
- One of `P` and `Q` is a floating point type and the other is an integer type.

During coercion:
- If `P` and `Q` are the same type, nothing is done.
- If `P` and `Q` are integer types of the same signedness, the narrower type is promoted to the wider type.
- If `P` and `Q` are floating point types, the narrower type is promoted to the wider type.
- If one of `P` and `Q` is a floating point type and the other is an integer type, the integer type is promoted to the aforementioned floating type.

# Explicit Conversion Rules
Any primitive type may be explicitly converted into another primitive type.
When a primitive type `P` is explicitly casted to `Q`:
- If `P` can implicitly convert to `Q`, implicit conversion rules apply.
- If `Q` is the `bool` type, the result is equivalent to `p != \P(0)`, where `p` is a value of type `P`.
- If `P` cannot be implicitly converted to `Q` and `Q` is not the `bool` type, the value is truncated to fit `Q`.