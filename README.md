# ukanren

Relational (logic) programming for [Clay](https://github.com/mseminatore/clay): say what must be
true of some unknowns, and get the values that make it so. It is microKanren (Hemann and
Friedman, 2013), the small core of [miniKanren](http://minikanren.org), with the usual
conveniences on top, written in Clay.

```clay
import("ukanren")

// join two lists, or ask which lists join to make this one
Kanren runAll { |q| Kanren appendo([1, 2], [3], q) }             // => [[1, 2, 3]]
Kanren runAll { |q| Kanren appendo(q, [3], [1, 2, 3]) }          // => [[1, 2]]
Kanren runAll(2) { |x, y| Kanren appendo(x, y, [1, 2]) }         // => [[[], [1, 2]], [[1], [2]], [[1, 2], []]]
```

## Install

```sh
clay bricks add github.com/mseminatore/clay-ukanren
```

There are two ways to use it: `ukanren/problem`, for puzzles and other problems you can put as
unknowns and rules, and `Kanren` itself, for writing relations of your own. They work together.

## Problems: unknowns and rules

Three houses stand in a row, each with a color, an owner and a pet. Who has the fish?

```clay
import("ukanren/problem")

p = LogicProblem new
_ = p any                                   // matches anything

houses = p unknowns(["House 1", "House 2", "House 3"])
[h1, h2, h3] = houses
owner = p unknown("Fish owner")

// a house is [color, person, pet]
p require([
    h1 == [_, _, _],
    h2 == [_, _, "Snail"],
    h3 == [_, _, _],

    p some(houses, ["Red", "Englishman", _]),
    p some(houses, [_, "Spaniard", "Dog"]),
    p inOrder(houses, ["Ivory", _, _], ["Green", _, _]),
    p some(houses, [_, owner, "Fish"])
])

p solve each { |s| "${s at(owner)}: ${s at(h1)}, ${s at(h2)}, ${s at(h3)}" println }
```

```text
Englishman: [Red, Englishman, Fish], [Ivory, _0, Snail], [Green, Spaniard, Dog]
Englishman: [Ivory, Spaniard, Dog], [Green, _0, Snail], [Red, Englishman, Fish]
```

Nothing says who has the snail, so that stays unknown: `_0`.

`==` and `!=` on an unknown make a rule instead of comparing, so put the unknown first: `x == 5`,
not `5 == x`. Join rules with `either` and `allOf`, not `||` and `&&`. A rule that is made but never
required is an error, so none is lost by accident.

| Rule | Holds when |
|------|---|
| `x == value`, `x != value` | they are the same; they differ. The value can hold other unknowns |
| `x isOneOf(values)` | `x` is one of an Array of values |
| `p some(list, value)` | some item of the list is the value |
| `p allDifferent(list)` | no two items are the same |
| `p inOrder(list, a, b)`, `p nextTo(list, a, b)` | `a` is just before `b` in the list; just before or after |
| `p either(rules)`, `p allOf(rules)` | at least one of the rules holds; every one does |
| any `Kanren` goal | it holds; it can use the problem's unknowns |

| `LogicProblem` | |
|--------|---|
| `new` | a problem |
| `unknown(name)`, `unknowns(names)` | an unknown; an Array of them, one for each name |
| `any` | matches anything, something else each time it is used |
| `require(rules)` | adds rules that must hold: an Array, or one |
| `solve`, `solve(n)` | every different solution, or the first `n`: an Array of solutions |
| `first` | the first solution, or `nil` |

A solution's `at(x)` is the value of an unknown, given it or its name. `conditions` is a
[`KanrenWhere`](#constraints) if the values depend on something, and otherwise `nil`. Rules are tried
in the order given, so those that say most are best put first.

## Goals

A *goal* says something about terms: that two are the same (`eq`), that several goals all hold
(`all`), or that at least one does (`any`). `run` and `runAll` make variables, take the goal
your block gives for them, and return an Array of the values that satisfy it.

```clay
import("ukanren")
K = Kanren     // a short name helps

K runAll { |q| K eq(q, 5) }                                      // => [5]
K runAll { |q| K any([K eq(q, "tea"), K eq(q, "milk")]) }        // => [tea, milk]
K runAll { |q| K all([K eq(q, 1), K eq(q, 2)]) }                 // => []

// two variables: say how many
K runAll(2) { |x, y| K eq([1, x], [y, 2]) }                      // => [[2, 1]]

// what isn't known is named _0, _1, ...
K runAll(2) { |x, y| K eq(x, [y, 1]) }                           // => [[[_0, 1], _0]]
```

`fresh` makes more variables inside a goal. With `oneOf` as a table of facts, that is a query:

```clay
import("ukanren")
K = Kanren

parent = { |p, c| K oneOf([p, c], [["Abe", "Homer"], ["Homer", "Bart"], ["Homer", "Lisa"]]) }
grandparent = { |g, c| K fresh { |p| K all([parent(g, p), parent(p, c)]) } }

K runAll { |q| parent("Homer", q) }                              // => [Bart, Lisa]
K runAll { |q| grandparent(q, "Lisa") }                          // => [Abe]
K runAll(2) { |g, c| grandparent(g, c) }                         // => [[Abe, Bart], [Abe, Lisa]]
```

## Terms

Any Clay value can be a term. Arrays match item by item, and may hold variables; anything else is
compared with `==`. `nil`, `false`, `0` and `[]` are four different values. `cons(head, tail)` is
the list that starts with `head` and goes on with `tail`, for taking lists apart:

```clay
import("ukanren")
K = Kanren

K runAll(2) { |a, d| K eq(K cons(a, d), [1, 2, 3]) }             // => [[1, [2, 3]]]
K run(2) { |q| K membero("x", q) }                               // => [[x | _0], [_0, x | _1]]
```

An answer such as `[x | _0]` is a list whose rest is unknown: a `KanrenPair`, with `head` and
`tail`, not an Array. A variable can't be given a value that contains itself: `K eq(x, [x])` fails.

## Constraints

`neq(a, b)` says that two terms differ. It holds for the rest of the search, so it can come before
the values are known. Here, no two neighbours on a map get the same color:

```clay
import("ukanren")
K = Kanren

colors = ["red", "green", "blue"]
map = K run(1, 4) { |wa, nt, sa, q|
    K all([
        K neq(wa, nt), K neq(wa, sa), K neq(nt, sa), K neq(nt, q), K neq(sa, q),
        K oneOf(wa, colors), K oneOf(nt, colors), K oneOf(sa, colors), K oneOf(q, colors)
    ])
}
map                                                              // => [[red, green, blue, red]]
```

Lists differ if any item does. When an answer still depends on it, the answer is a `KanrenWhere`:
its `value`, and in `unequal` an Array of the pairs that must differ.

```clay
import("ukanren")
K = Kanren

K runAll { |q| K neq(q, 1) }                                     // => [_0 where _0 != 1]
K runAll(2) { |x, y| K neq([x, y], [1, 2]) }                     // => [[_0, _1] where [_0, _1] != [1, 2]]
((K runAll { |q| K neq(q, 1) }) at(0)) unequal                   // => [[_0, 1]]
```

`typeo(x, name)` says what type a value is, by the name Clay's `type` gives, and `absento(a, term)`
that `a` is not `term`, nor an item of it, nor an item of an item. They show in an answer's
`types` and `absent`:

```clay
import("ukanren")
K = Kanren

K runAll { |q| K all([K typeo(q, "String"), K oneOf(q, [1, "a", ["b"]])]) }       // => [a]
K runAll { |q| K all([K absento(1, q), K oneOf(q, [1, [2, [1]], [2, [3]]])]) }    // => [[2, [3]]]
K runAll { |q| K typeo(q, "Number") }                            // => [_0 where _0 is Number]
K runAll { |q| K absento(1, q) }                                 // => [_0 where _0 != 1, 1 not in _0]
```

Booleans and `nil` are few enough to list: `typeo(q, "Boolean")` gives an answer for `true` and one
for `false`.

## Computing, and choosing

A few goals go in one direction only. They look at what is known when the search gets to them, so
put them after the goals that give their variables values.

`project` hands your block the values, to use in ordinary Clay code:

```clay
import("ukanren")
K = Kanren

K runAll(2) { |x, y| K all([K oneOf(x, [1, 2, 3]), K project(x) { |v| K eq(y, v * v) }]) }   // => [[1, 1], [2, 4], [3, 9]]
```

`conda` is an if-else: it keeps to the first clause whose first goal holds. `condu` does too, but
takes only one answer from that goal, as `onceo` does from any goal:

```clay
import("ukanren")
K = Kanren

size = { |n, s| K conda([[K oneOf(n, [0, 1, 2]), K eq(s, "small")], [K eq(s, "big")]]) }
K runAll { |q| size(1, q) }                                      // => [small]
K runAll { |q| size(9, q) }                                      // => [big]
K runAll { |q| K onceo(K oneOf(q, [1, 2, 3])) }                  // => [1]
```

## Relations of your own

A relation is a method or block that gives a goal. A recursive one must use itself inside a
`fresh` block, which runs only when the search gets there:

```clay
import("ukanren")
K = Kanren

Rel = Object clone {
    // both lists have the same length
    sameLength(a, b) {
        K any([
            K all([K eq(a, []), K eq(b, [])]),
            K fresh(4) { |x, xs, y, ys|
                K all([K eq(a, K cons(x, xs)), K eq(b, K cons(y, ys)), Rel sameLength(xs, ys)])
            }
        ])
    }
    // x is v, again and again
    always(x, v) { K any([K eq(x, v), K delay({ Rel always(x, v) })]) }
}

K runAll { |q| Rel sameLength([1, 2], q) }                       // => [[_0, _1]]
K run(3) { |q| Rel always(q, "again") }                          // => [again, again, again]
```

With no `fresh` around it, wrap the recursive use in `delay`, as `always` does; without either, it
never stops making goals, and raises a stack overflow.

- **Put the recursive goal last** in `all`. The goals before it then narrow the search, and
  often end it; put first, it may look for answers forever.
- **Use `run(n)` when there may be no end of answers.** Neither `run` nor `runAll` returns while it is
  still looking: `run(2)` for a goal with one answer and an endless search never does.
- `any` gives its goals turns, so an endless one doesn't hide the answers of another. The order
  of answers is not part of what a relation means.

## API

| Method | |
|--------|---|
| `eq(a, b)` | `a` and `b` are the same |
| `neq(a, b)` | `a` and `b` differ, whatever values come later |
| `typeo(term, name)` | `term` is of the type called `name` (`"Number"`, `"String"`, `"Array"`, ...) |
| `absento(a, term)` | `a` is not `term`, nor anywhere inside it |
| `all(goals)`, `any(goals)` | every goal holds; at least one does (an answer for each) |
| `conde(clauses)` | any of the clauses, each an Array of goals that must all hold |
| `fresh { \|x\| goal }`, `fresh(n) { \|x, y, ...\| goal }` | the goal, with new variables (1 to 8) |
| `delay { goal }` | the goal, made when the search gets there |
| `succeed`, `fail` | always holds; never does |
| `oneOf(term, values)` | `term` is one of an Array of values |
| `conda(clauses)`, `condu(clauses)` | only the first clause whose first goal holds; `condu` takes one answer of that goal |
| `onceo(goal)` | the first answer of the goal only |
| `project(x) { \|v\| goal }`, `project([x, y, ...]) { \|v, w, ...\| goal }` | the goal, given what is known of the terms as Clay values |
| `membero(x, list)` | `x` is in `list`; an answer for each time it is |
| `appendo(front, back, whole)` | `front` followed by `back` is `whole` |
| `cons(head, tail)` | a term: the list with that head and tail |
| `run(n) { \|q\| goal }`, `run(n, vars) { \|x, y, ...\| goal }` | the first `n` answers |
| `runAll { \|q\| goal }`, `runAll(vars) { \|x, y, ...\| goal }` | every answer |

With one variable each answer is its value; with more, an Array of their values. If there are
conditions on its unknowns, it is a `KanrenWhere` around that, with `value`, `types`, `unequal` and
`absent`.

[examples/fish.clay](examples/fish.clay) is the puzzle above, with `ukanren/problem`.
[examples/zebra.clay](examples/zebra.clay) solves the zebra puzzle, and
[examples/interp.clay](examples/interp.clay) is an interpreter as a relation: run backwards, it
writes programs that give a value, even one whose value is itself.

## How it works

A goal is a block from a state (what is known: `src/state.clay`) to a stream of states
(`src/stream.clay`). States share their structure, so branching is cheap and looking a variable up
takes a few steps however many there are. Putting work off gives control back to a loop,
so a long search doesn't use up the stack. A constraint that isn't settled yet is kept in the state
under one of its variables, and looked at again only when that variable is bound
(`src/constraint.clay`). There is no relational arithmetic: `project` computes, but only forwards.

## Develop

```sh
clay tests/test_ukanren.clay
clay tests/test_problem.clay
clay tests/test_docs.clay       # runs the examples above
```

## License

MIT: see [LICENSE](LICENSE).
