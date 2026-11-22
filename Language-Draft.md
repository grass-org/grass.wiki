## 1. Naming & Defaults
- **Naming style:** Full descriptive words in `camelCase` throughout; avoid cryptic abbreviations and mixed casing conventions.
- **Type inference & defaults:** Infer local variable types where clear and use sensible literal defaults (`Signed64` and `Float64`) so explicit names stay lightweight in everyday code.
- **Correctness over implicit shrinkage:** Wider, safer defaults apply when unannotated; narrower or specialized types are opted into explicitly where layout, density, or raw speed matters.

---

## 2. Numerics
- **Arbitrary bit-width integers:** Concrete width-named types (such as `Signed7` or `Unsigned7`), with explicit rules for alignment/layout and conversions.
- **Architecture-sized integers:** `SignedWord` and `UnsignedWord` for pointer- or register-width values.
- **Type-level integer arithmetic modes:**
  - **Checked (`Signed64`, etc.):** Arithmetic operations return `Result` types rather than silently wrapping or panicking.
  - **Saturating (`SaturatingSigned64`, etc.):** Type-level saturating variants that clamp at min/max bounds rather than wrapping or failing.
  - **Unchecked (`UncheckedSigned64`, etc.):** Opt-in type for raw hardware/unchecked behavior on performance-sensitive paths.
- **Error types:** `NumericOverflowError` and `DivisionByZeroError` (error propagation ergonomics deferred for now).
- **Default / strict floats (`Float32`, `Float64`):** Built on hardware float bit layouts while enforcing stricter semantics—avoiding silent `NaN` surprises and keeping `-0.0` vs. `+0.0` quirks from leaking into normal comparisons, hashing, or formatting, with explicit checks or normalization at conversion boundaries.
- **Unchecked hardware floats (`UncheckedFloat32`, `UncheckedFloat64`):** Opt-in types exposing raw IEEE 754 semantics (`NaN`, `±Infinity`, `-0.0`) for direct FFI/interop and zero-overhead inner loops.

## Sample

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
    mutable point := Vector2.new({
        x: 3.0,
        y: 4.0,
    })

    point~~scale({ factor: 0.5 })
}
```