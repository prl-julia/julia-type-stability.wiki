The artifact involves processing a lot of Julia packages. This is a bit challenging because of several reasons:

* Julia's package manager `Pkg` is known to be slow ([see this discussion for an example](https://discourse.julialang.org/t/why-is-the-update-of-the-registries-so-slow/28659))

* it is also not re-entrant (lost the link to the relevant GH issue :-() meaning that running it from multiple processes leads to races if not set up a **completely isolated "depot"** (a place in the file system where it stores all its guts),

* and running the whole pipeline sequentially for 1K packages would probably take a week or something...

So far I was using the separate-depot approach. But that eats incredible amounts of space: ~ 1Gb per depot for one package (before running tests), turning into ~1.5Tb (after tests). This is impossible to package into an artifact. There are two ways forward, it seems:

1. Don't use separate depots. One common depot after tests for 10 packages is 2.6 Gb.

2. Make artifact evaluators run code that will reconstruct those depot for them locally.
