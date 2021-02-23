# Feb 2020

## 2021-02-23

Things I'd like to try at the moment:

* generate graphs of possible correlations with stability programmatically

* learn to count jumps to test the control-flow vs. stability conjecture

* cleanup latex so that we don't have garbage in metadata

* work on formalism

## 2021-02-16

* Fixed constructors issue (again) 6fec7a2

* The `source` field in the `Method` is a compressed Julia IR, see [`@code_lowered`](https://github.com/JuliaLang/julia/blob/788b2c77c10c2160f4794a4d4b6b81a95a90940c/base/reflection.jl#L815).
  * Need to find a way to get to Julia's internal `uncompressed_ir`. This'd allow access to IR for subsequent control-flow analysis (should amount to computing the number of `goto`s).

## 2021-02-03

* [**Getting more detailed data**] CSV package conflicted with some packages under analysis, so I had to set up a (yet another) fresh sandbox.

* [**Looking into data more closely**] What stands behind those numbers?

  Take Pluto.jl with 80K+ instances. Those came from ~7.5K methods, but only a handful of them were defined inside Pluto itself (most are just standard).

## 2021-02-02

* [`@generated` cleanup] finally, filtering @generated functions works.

