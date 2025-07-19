# List of Types
| Type      | Size (bytes) | Kind
|-----------|--------------|------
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

# Implicit Coercion Rules
Implicit coercion between primitive types `P` and `Q` is possible if any of the following criteria are met:
- `P` and `Q` are both integer types of the same signedness
- `P` and `Q` are both floating point types.
- One of `P` and `Q` is a floating point type and the other is an integer type.

During coercion:
- If `P` and `Q` are the same type, nothing is done.
- If `P` and `Q` are integer types of the same signedness, the narrower type is promoted to the wider type.
- If `P` and `Q` are floating point types, the narrower type is promoted to the wider type.
- If one of `P` and `Q` is a floating point type and the other is an integer type, the integer type is promoted to the aforementioned floating type.
