## 1. Core Design Pillars

* **Zero hidden magic:** Explicit borrows (`~` / `~~`), explicit closures for callables, and no implicit property-to-`Fn` coercion.

* **Zero or one parameter:** Functions accept at most one parameter (often a single record `{ ... }`).

* **Rust-aligned mutability:** All-or-nothing mutability controlled by ownership and borrows (`~` shared, `~~` exclusive), avoiding split container types like `List` vs. `ReadOnlyList`.

* **Explicit numerics & equality:** Type-level distinction between checked, saturating, and unchecked numeric behavior; `=` is equality (returning `Binary`), `:=` is assignment (`*=` also permitted in compound updates), and floating-point comparisons use explicit bounds/tolerances rather than exact equality traps.

## 2. Syntax & Type Rules

### Assignment, Equality, and Logic

* **Equality:** `=` (and inequality `!=`), yielding `Binary` (`Yea` / `Nay`).

* **Assignment:** `:=` for binding/reassignment; compound operators include `*=` (as settled).

* **Logical operators:** `&` and `|` for boolean / `Binary` conditions.

* **Block outputs:** `out` yields a value from blocks and functions.

### Numeric Types & Overflow/Error Semantics

* **Checked vs. saturating vs. unchecked types:** Numeric behavior is surfaced explicitly at the type level (such as `Signed64` and `Float64` / `UncheckedFloat64` or saturating/checked variants) rather than hiding overflow or division edge cases behind silent defaults.

* **Explicit error types:** Fallible arithmetic operations can surface typed error outcomes (such as `NumericOverflowError` and `DivisionByZeroError`) instead of silently wrapping or panicking unexpectedly.

* **Float threshold discipline:** Prefer explicit tolerance/bound checks (such as `<=` / `>=` within an epsilon) over exact equality on floating-point values.

### Borrowing & Callables

* **Shared borrow:** `~`

* **Exclusive borrow:** `~~`

* **Member access with borrow:** Postfix receiver borrow with omitted dot where applicable (e.g., `receiver~property`, `receiver~~method(...)`).

* **Functions & closures:** Zero or one parameter. Passing a property as `Fn(...)` requires an explicit closure rather than silent coercion.

### Types, Visibility, and Derives

* **Fields:** Private by default; `public` fields expose properties.

* **Derives:** `[derive(New, Copy, Clone, Debug)]` generates constructors (`Type.new({...})`) and standard traits.

* **Booleans:** `Binary` (`Yea` / `Nay`). Standalone types can be declared and composed into sum types.

## 3. Reference Example

```
[derive(New, Copy, Clone, Debug)]
public type Vector2 {
    public x: Float64,
    public y: Float64,
}

public property Vector2.distance -> Float64 {
    out (x.square() + y.square()).squareRoot()
}

public function Vector2.isNearOrigin({ tolerance: Float64 }) -> Binary {
    let withinX := x.absolute() <= tolerance
    let withinY := y.absolute() <= tolerance
    out withinX & withinY
}

public function Vector2~~scale({ factor: Float64 }) {
    ~~x *= factor
    ~~y *= factor
}

function main() {
    let point := Vector2.new({
        x: 3.0,
        y: 4.0,
    })

    point~~scale({ factor: 0.5 })
}
```

## 4. Open Questions to Pin Down

* **Numeric type naming & error returns:** What are the exact type names for checked, saturating, and unchecked integers/floats, and how do fallible operations return `NumericOverflowError` / `DivisionByZeroError` (sum type, result wrapper, etc.)?

* **External variant types in sum types:** When standalone types (such as `Yea` and `Nay` in `Binary`) compose into sum types, what are the rules for explicit vs. implicit widening and name resolution across scopes?

* **Closure syntax & `out`:** How are zero-arg and single-arg closures written (`() -> ...` / `(arg) -> ...`), and is `out` always required inside closure bodies?