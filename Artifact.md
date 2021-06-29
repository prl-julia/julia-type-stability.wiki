## Inner workings

The artifact involves processing a lot of Julia packages. My desire was to prepare all packages locally so that the reviewer will not need Internet even. I haven't succeeded in that so far. Here is my explanation.

First, background. Package management is generally tricky because of several reasons:

* Julia's package manager `Pkg` is known to be slow ([see this discussion for an example](https://discourse.julialang.org/t/why-is-the-update-of-the-registries-so-slow/28659))

* it is also not re-entrant (lost the link to the relevant GH issue :-() meaning that running it from multiple processes leads to races if not set up a **completely isolated "depot"** (a place in the file system where Julia stores all its metadata including package-related things; can be set via an environment variable),

* and running the whole pipeline sequentially for 1K packages would probably take a week or something...

So far I was using the separate-depot approach: it allows for parallelism but eats large amounts of space: ~ 1Gb per depot for one package (before running tests), turning into ~1.5Tb (after tests) for all 1K packages.

**Another idea** was to not use separate depots, but instead construct one depot sequentially and then run the pipeline in parallel with the constructed depot. One common depot for 10 packages is 2.6 Gb. How much it will take for 1K pakackes?... I learned there's an obstacle for this approach anyway, in that it doesn't account for test dependencies (package test suite can declare its own dependencies; there doesn't seem to be an easy way to prepare those ahead of time). So, this will probably fail again because of the re-entrancy problem.

So the separate-depot parallel approach seems most viable at the moment. If add on top of it the idea of removing depots right after processing each corresponding package (surprisingly, I only came up with this idea at the end of last week), this will not even require 1.5 Tb of storage from the reviewer (good!).

There may be a another way still; one that could allow us prepare all packages locally with reasonable space consumption -- that is by creating a local Julia Registry. Registry is a server (can run locally) that Package manager talks to when it tries to find the required package. Essentially it implements the mapping from package names to their locations (usually on the web but my understanding is that it can be locally too). I wasn't able to figure out how to set it up yet. Also I'm afraid this will require computing the transitive closure of our dependencies "manually" (well, by writing custom code that would do that, of course). I deemed this path infeasible in the given time constraints.

## Packaging

I've been using VirtualBox-based solutions for many years, including for artifact of our subtyping paper on OOPSLA '18. Over years I came to conclusion that its too much of space and clunky interface between host and guest. These days cool kids use Docker and I think I can use it too. This alone will shrink space requirement an order of magnitude.