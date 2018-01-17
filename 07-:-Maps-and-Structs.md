#### <u>[Maps](https://play.golang.org/p/Cxcmy1OvN9)</u>

   * Collection of value types that are accessed via keys.
   * Created via `literals` or via `make` function.
   * Members accessed via [`key`] syntax.
       
       > myMap[`key`] = `value`
   * Check for presence with `value`, `ok` from default.
   * Multiple assignments refer to same underlying data.

#### <u>[Structs](https://play.golang.org/p/Hl5JGKoRZV)</u>

   *  Collection of `disparate` da<u>tatypes that describe single concept.
   *  Keyed by named fields
   *  Normally created as `types` but anonymous structs are allowed.
   *  Structs are value types. 
   *  [No `inheritance`, but can use `composition` via embedding.](https://play.golang.org/p/GzGlBCWnhY)
   *  [`Tags` can be added to structs fields to describe fields](https://play.golang.org/p/t0TS7uk012)