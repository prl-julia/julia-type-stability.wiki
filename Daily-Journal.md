
# June 2021

## 2021-06-02

Many interestingly stable methods are indeed parametric. Main examples are: maps, identities of sort e.g. smart constructors (i.e. wrapping the arguments into an instance of a polymorphic struct).

Several packages are failing since last update (added registering of input and return types): JuMP, Gadfly.


## 2021-06-01/02 more "interestingly" stable methods

Flux package, most polymorphic methods:

1. `extraChain` (7 return types): it's a `map ($ x)` over a tuple, so a parametric method.

2. `DataLoader` constructor (6 ret types): a parametric wrapper.

DifferentialEquations

1. `dimension` (56 + 29 r.t.): extracts type info (`dimension(u::Units{U,D}) where {U,D} = D`).

2. `unpack(_args)` (12+12): parametrically reshaping arguments.

3. `convert` from the `Static` package (9): convert term-holding type into the corresponding term (e.g. turn `Type{StaticInt{42}}` into `StaticInt{42}`).

4. `solution_new_retcode` (8+8): smart constructor.

5. `convert`: overloiading base functions to SIMDed datatypes. Parametric.

# May 2021

## 2021-05-25 "interestingly" stable methods

Observation: stable methods can be divided into two large groups: ones that always return the same type and the rest ones. Same-return type methods seem less interestingly stable. The others, more polymorphic ones, may have something in common. Light inspection suggest that they seem to behave parametrically.

Conjecture 1: most stable methods are uninteresting (always return the same type).

Conjecture 2: most of interestingly-stable methods (ones that return more than one type on different calls) are "parametric" for some definition of this word.

### Inspecting JSON.jl (v0.21.1)

Only 11.5% of stable methods (total 8) are interesting (supports conjecture 1) and the most polymorphic ones return only 3 different types. Going over those interesting stable methods in the order of decreasing number of return types:

1. `lower` ([`src/Writer.jl:43`][JSON-lower-43]): is an identity function modulo wrapping the result into a polymorphic record.  

2. `show_json` ([`src/Writer.jl:43`][JSON-show_json-323]): a printing procedurs with some control-flow inside that makes it finish with different calls; 99% of time it returns either `Nothing` or `Union{}` which are morally equivalent. Once it returns `Bool` which is weird.

3.

 
[JSON-lower-43]: https://github.com/JuliaIO/JSON.jl/blob/v0.21.1/src/Writer.jl#L43
[JSON-show_json-323]: https://github.com/JuliaIO/JSON.jl/blob/v0.21.1/src/Writer.jl#L323


# Apr 2021

## 2021-04-12 `@nospecialize`

A `Method` stores a bitmap field `nospecialize` marking nospecialized parameters.

I tried grepped for nospecialized in top-10 packages, there's not much but there's some (3 packages had it).
I figured connecting results of a grep with results of dynamic analysis will take non-trivial amount of time, so I added this feature into dynamic analysis. Luckily, it was easy to do. Dynamic analysis capture more that just stuff from the packages but also from their dependencies, so there's a bit more of this nospecialized business. (edited) 

I took one package that had it most (both, by static and dynamic measure) -- Plots. I had 33 methods stable out of 75 that had the nonspec marker. This is less of stability comparatively to what we have for this package globally (76% of the methods recorded appear stable).

So far nothing very surprising... (except I learned that you can put `@nospecialize` as the first statement in the function body -- this will make all params nospecialize. Especially useful, if you have variable number of parameters (...), e.g. Plots use it this way.

Half of those 75 is either a macro or codegen'ed stuff (e.g. via eval). For macros Julia seem to default on no-specialize (maybe because if can generate a function with most specific types at the call site?), i.e. users don't put the marker, it seems. For codegen, it's all sorts of weird stuff.

Interesting case is `@nospecialize(f::Function)` which makes a lot of sense. Recall that every function has a unique type. So, every higher-order function (receiving a function as an argument) will get a specialized version for every previously unseen argument!

# Mar 2021

## 2021-03-08

* the pipeline seems to be unstable under parallel execution no matter what. Let's try sequential.
  * (not) surprisingly, sequential works just fine!!!
* made histograms more granular (added more "bins").

## 2021-03-05

* Changing scatter-plot for histogram ([I learned the hard way](https://github.com/JuliaPlots/Plots.jl/issues/147), i.e. reading the bug tracker, what's the difference).

* Move CSV printing out of test runner.

## 2021-03-01

* Figuring out what's wrong with Pluto and Gadfly. Failed to. 

# Feb 2021

## 2021-02-27

* Even more plotting: added titles for pictures (holding package names), created a collage:

  ```
  montage *.png -geometry 1200x800+0+0 -tile 4x2 all-by-size.png
  ```

  (`montage` coming from ImageMagick.)

## 2021-02-24

* More plotting. Solved yesterday's problem with `:sym` passed in a variable -- it [requires wrapping in `cols`](https://github.com/JuliaPlots/StatsPlots.jl/issues/316) (for some reason...).

## 2021-02-23

Things I'd like to try at the moment:

* [x] cleanup latex so that we don't have garbage in metadata

  Annoying. It break things because of redefinition of `\empty`. Bisection was slow and painful :-(
  At least, I learned a bit how to latex in emacs. Also, how to magit there.

* [x] generate graphs of possible correlations with stability programmatically

  Half-way through: I took the wrong package (Plots instead of Gadfly) and now it behaves weird: 
  don't want to accept a symbol (for a column name) in a variable -- only literally (`:sym`).


* [ ] learn to count jumps to test the control-flow vs. stability conjecture

* [ ] work on formalism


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

