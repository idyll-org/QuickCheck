# QuickCheck

Property testing for [Idyll](https://github.com/idyll-org/Idyll): say what
holds of every value, and let the test look for one it does not hold of.

```idris
use Std.Test (assertEq)
use Std.Collections.Vector (Vector)
use Std.Collections.Vector as V
use QuickCheck (check, given)

@test
reversingAnAppend : () -> () ! Test
reversingAnAppend u =
  check (\p ->
    let xs = (given "xs" : Vector Int)
        ys = (given "ys" : Vector Int)
    in assertEq (V.reverse (V.append xs ys)) (V.append (V.reverse xs) (V.reverse ys)) "reversed")
```

That law is wrong, and `idyll test` says so with small vectors that show it:

```
reversed: expected #[1, 0], got #[0, 1]
  xs = #[1]
  ys = #[0]
  after 3 cases, on draws #[2, 1, 0, 1, 0, 0, 1, 0, 0, 0]
```

A test that passes is run on 100 cases, small ones first, and on the same ones
every time.

## AI disclosure

QuickCheck is written with AI coding agents: Anthropic's Claude, through Claude
Code. Most of the code, the tests, the documentation and the commit messages in
this repository were written by an agent, under the direction of the project's
author, who decides the design and what goes in. Read it, and rely on it, with
that in mind.

## Install

In `Idyll.toml`:

```toml
[dependencies]
QuickCheck = { git = "https://github.com/idyll-org/QuickCheck", branch = "main" }
```

## On top of Std

Std has a small property tester, `Std.Test.Property`, and this is a layer on
it, not another one. A generator is any function that performs its effect,
`Gen`, so generators written for either work in both, and in `Std.Test.Fuzz`.
Making a failing case smaller is Std's too: it works on what a case drew, so
whatever you write shrinks with nothing said about how.

Use Std's alone where a package should depend on nothing. This adds:

| | |
| --- | --- |
| [values by type](#values) | `given "x"`, `Arbitrary`, `@derive(Arbitrary)` |
| [what a case is about](#which-cases-count) | `assume`, `label`, `classify`, `cover` |
| [every case](#every-case) | `checkAll` |
| [generated functions](#functions) | `Fun a b` |
| [things with a state](#things-with-a-state) | `commands` |
| [laws](#laws) | `order`, `hashing`, `roundTrip`, ... |

## Values

`given "xs"` draws a value of the type wanted and names it in what a failure
says. `givenFrom` is the same for a generator of your own:

```idris
use QuickCheck (check, given, givenFrom, between)

let xs = (given "xs" : Vector Int)
    n = givenFrom "n" (\u -> between 0 10)
```

A type of your own has its values made by a derive:

```idris
use QuickCheck (Arbitrary)

@derive(Debug, Arbitrary)
data Expr = Lit Int | @weight(3) Add Expr Expr | Neg Expr
```

`@weight(3)` makes a constructor three times as often as one with no weight,
and `@weight(0)` never. A value holds about as many others as its size at most,
and always comes to an end, whatever types it goes through. A failing one
shrinks towards the constructor nearest an end. (An `@derive(Arbitrary)` needs an Idyll with derives imported by name,
idyll-org/Idyll#263.)

Where not every value the type has makes sense, write the instance:

```idris
instance Arbitrary Date where
  arbitrary n = date (between 1900 2100) (between 1 13) (between 1 29)
```

`n` is the size: 0 in a test's first case, 1 in the second, and so on to 40 and
round again. There are
instances for the prelude's and Std's types: the integers of every width,
`Float`, `BigInt`, `Nat`, `Bool`, `Char`, `String`, pairs, `Maybe`, `Result`,
`Either`, `List`, `Array`, `Vector`, `Map`, `Set`, `HashMap` and `Tree`.

Numbers are mostly small, and now and then the ones that code forgets: the
least and greatest of their width, powers of two and their neighbours, `NaN`,
the infinities, `-0.0`. So don't use a plain `Int` as a count of things to
make; draw one from a range.

`QuickCheck.Generators` has the pieces to make others from: `among`,
`frequency`, `suchThat`, `character`, `several`, `some`, `exactly`, `shuffled`, `someOf`,
`mapOf`, `setOf`, `textOf`, `identifier`, `around`, `integer`, `float`.
Std's `between`, `element`, `oneOf`, `maybe`, `vector` and `text` go with them.

## Which cases count

`assume` leaves a case that is not one the property is about. A property that
leaves nearly all of its cases fails, saying that it gave up, rather than pass
having tested nothing.

`cover` asks that enough of the cases be of a kind, and the property fails if
they aren't:

```idris
check (\p ->
  let xs = (given "xs" : List Int)
      u = cover 20 (L.length xs > 10) "long"
      v = classify (L.isEmpty xs) "empty"
  in ..)
```

`label` and `classify` only count. `quickCheck` prints the counts, which is
the way to look at what a generator makes:

```
held of 100 cases
  31% long
  19% empty
```

An `abort` in a property, such as `Array.getOrAbort` past the end, is a case that
fails, with what it was given. (Dividing by zero stops the program, as in any
test.)

## Every case

Where there are few enough, check them all. `checkAll` goes through every
draw a property can make:

```idris
@test
deMorgan : () -> () ! Test
deMorgan u =
  checkAll (\p ->
    let a = (given "a" : Bool)
        b = (given "b" : Bool)
    in assertEq (not (a and b)) (not a or not b) "not and")
```

It fails if there are more than 100,000.

## A failure again

A failing case is made smaller by drawing less and lower for as long as it still
fails. That finds a small case, though not always the smallest: a number may be
left at the greatest `Int` where 5 would have done. A failure ends with its
draws, and `replay` checks that one case:

```idris
use QuickCheck (replay)

replay #[0, 1, 0, 0] prop
```

`checkWith` takes settings, `checkWith { standard | runs = 10000 }`: how many
cases, the seed they are made from, how big they get, how long to spend making
a failure smaller, and how many cases may be left.

## Functions

`Fun a b` is a function that can be shown. `apply f` is the function:

```idris
use QuickCheck.Fun (Fun, apply)

check (\p ->
  let f = (given "f" : Fun Int Bool)
      xs = (given "xs" : Vector Int)
  in assertEq (V.filter (apply f) (V.reverse xs)) (V.reverse (V.filter (apply f) xs)) "filter")
```

## Things with a state

`commands` does a run of commands to the real thing and compares it with a
model. Each command is made from where the model is, done, and checked, before
the next is made:

```idris
use QuickCheck.Commands (commands)

data Cmd = Push Int | Pop

-- a command that makes sense here
someCmd : List Int -> Cmd ! Gen

-- do it to the queue, assert that it answers as the model does, and give the
-- model after it
step : Queue -> List Int -> Cmd -> List Int ! {Test, Mut}

check (\p ->
  let queue = newQueue ()
      end = commands Nil someCmd (step queue)
  in ())
```

A queue that gives out its items in the wrong order fails with:

```
pop: expected Just 1, got Just 2
  step 1 = Push 1
  step 2 = Push 2
  step 3 = Pop
```

Because making and doing take turns, a command can use what an earlier one
really gave back, a key or a handle, by the model's keeping it. And a run that
is made shorter is made again from the model, so it is always one that makes
sense: there are no preconditions to write.

## Laws

`QuickCheck.Laws` has what must hold of an instance of `PartialEq`,
`PartialOrd`, `Ord` and `Hash`, which their types don't say, and the shapes
that most laws have:

```idris
use QuickCheck.Laws as Laws

@test
versionsAreOrdered : () -> () ! Test
versionsAreOrdered u =
  check (\p -> Laws.order (given "x" : Version) (given "y") (given "z"))

@test
versionsPrintAndParse : () -> () ! Test
versionsPrintAndParse u =
  check (\p -> Laws.roundTrip Ok (\v -> parseVersion (versionText v)) (given "v"))
```

`equality`, `partialOrder`, `order`, `hashing`, `roundTrip`, `associative`,
`commutative`, `identity`, `idempotent`.

## Its own tests

`idyll test` and `idyll test --release`, here and in `Example/`, which has the
derived types: a derive can only be used by another package than its own.

## Thanks

To Koen Claessen and John Hughes's QuickCheck, for Haskell, whose name and
idea these are; to Hedgehog, for naming what is drawn as it is drawn; and to
Hypothesis, for shrinking the draws. No code was copied.

## Licence

Dual-licensed under [Apache-2.0](LICENSE-APACHE) or [MIT](LICENSE-MIT), at your
option.
