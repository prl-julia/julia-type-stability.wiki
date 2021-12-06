Often times you need to analyze a Julia type (like `Int64` or `Vector{T} where T`). There's a bunch of properties you may be interested in, for which Julia supplies a number of query functions. Julia docs have a useful section on those functions:

* https://docs.julialang.org/en/v1.6/base/base/#Properties-of-Types

Some of more useful ones.

* Abstractness / concreteness: `isabstracttype` / `isconcretetype`.

* Struct-types: `isstructtype`.

  * Singleton types: `issingletontype`.

    > Determine whether type T has exactly one possible instance; for example, a struct type with no fields.

  * Field names: `fieldnames` (luckily, works on types, not instances).

* Primitive / bitstypes: `isprimitivetype` / `isbitstype`.

* Mutability -- only on instances: `ismutable`.

* Union-All: `typeof(yourtype) == UnionAll`.

#### Subtype Hierarchy

* `supertype(s)`

* `subtypes` (for some reason, in the `InteractiveUtils`, not `Base)
