# Friend's decisions

Each decision as Tankun made it, newest last, with their words. Friend is the successor to Flint, which was abandoned on
2026-12-21. Nothing from Flint counts as decided here until Tankun confirms it.

Wax is Lohk's name until 2026-12-25, so `Wax D…` is a decision in Lohk's log.

## D1. The language is called Friend

2026-12-21.

**Chosen.** Flint's successor is called **Friend**, in the private repository `Soclets/Friend`. It's one everyday word,
spelled the way it sounds, and it says what the language should be like to use: "Go ship, I'm your Friend".

**Weighed.**
- Cerium, which the design session first recommended: the metal that makes the sparks in today's lighter "flints".
  It's less known, and says nothing about the language.
- Flick, with a few tiny languages of that name, and Zlip, with none, which means nothing and is easy to mishear.
- Onyx, the name of a real language with 700 stars and its own site.
- The cost: "friend" is hard to search for until the language is known, and C++ has a `friend` keyword. Go had the same
  trouble when it was new, and "golang" covered it, as "friendlang" can.

**Tankun's words.** Tankun: "friend flick zlip onyx Hm... Friend seems simple, just like Go's name (Go ship, I'm your
Friend)." Asked "Call it Friend?", the owner chose: "Y"

(The repository is public since 2026-12-25.)

## D2. Friend's goals, and its base: Go's compiler, its own language, its own memory model

2026-12-21.

**Chosen.** Friend's five goals:
1. **Simple, until simple starts to feel bad.** Simplicity is the default, and a feature comes in where leaving it out
   makes code worse, as Go's `if err != nil` after nearly every call does.
2. **No direct support for Go, but easy to move from it.** Friend doesn't read Go source or import Go packages. A
   translator turns Go source into Friend source, once, and the work carries on in Friend.
3. **Terms are clear on their own.** "They already learnt this" is never a reason for a word that means something else
   elsewhere.
4. **Safer than Go,** whose programs can still crash on `nil`, ignore errors, and race over shared data.
5. **About as fast as Go,** both running and compiling.

And its base:
- **Friend forks Go's compiler, but it's its own language.** The parts that make fast machine code, the garbage
  collector and the goroutine scheduler come from Go; the part that reads and checks source is Friend's own.
- **Its memory model is its own, safer than Go's.** Its rules are designed next. Go's garbage collector can still free
  memory underneath, since that's separate from who may change what.

**Weighed.**
- Taking Go's memory model with its compiler, which the design session leaned towards because Go code shares data
  through pointers and has to be translated. That sharing is where most of Go's danger comes from, and most of its
  pointers have a safer form: a parameter that can change the caller's value, or a value that may be missing. Only
  data that's really shared is left, and it's better written out.
- A fork of Go the language, as Flint was (Flint D1). It would carry Go's words and rules, against goal 3.
- The cost: Go's runtime and standard library are written in Go, so the fork keeps compiling Go internally until they're
  translated.

**Tankun's words.** The message giving the five goals, too long. Tankun: "It forks Go's compiler, though." Tankun: "Woah,
new mem model is safer than taking theirs, though" Asked "Log that?", the owner chose: "Y"

(Changed by D25: Friend has no garbage collector. Go's stays only until the last Go code is translated.)

(Changed by D33: the first goal is now being the Go of Soclets, and simple is preferred without a veto.)

## D3. Where Go would quietly share a value, Friend asks for `copy` or `give`

2026-12-21.

**Chosen.** No two names ever share a value that can change. Where Go would make them share one, plain `b = a` is
refused, and the writer says which they mean (the syntax around the words is a placeholder):
- **`b = copy a`** makes two separate values, copied right there, all the way down.
- **`b = give a`** hands the value to `b` with nothing copied, and using `a` afterwards is refused.

A word is needed only when a list, a map, or something holding one goes from a name to a second holder: a new name, a
record's field, an item in a list, or another goroutine. None is needed for:
- numbers, booleans, text, and records made only of those, where `b = a` means the same as in Go;
- passing a value to a procedure that only reads it, which lends it for the call with no copy;
- fresh values, as a list written out, and a procedure's result.

**Not decided.** What a value that really must be shared looks like, as a cache many goroutines use. How a procedure
changes a value it's lent.

**Weighed.**
- Wax's rule (Wax D15), which the design session first proposed: `b = a` gives `b` its own value, copied only when one
  of them changes. A Go programmer would read it as sharing, with no warning, and a change could cost a whole copy that
  the code never shows.
- Memory words everywhere. More to write and learn where nothing could go wrong, against goal 1 (D2).
- `move`, in place of `give`. It's Rust's and C++'s word, and the value doesn't move, only its owner changes (goal 3).
- The cost: code that needed no word in Go needs one here, and a translator that can't tell which was meant picks `copy`
  or asks.

**Why this won.** The one place Go and Friend differ is the one place the code has to say so. A copy costs exactly where
it's written, and nothing has to be counted while the program runs.

**Tankun's words.** Tankun: "Go people (since we're pitching moving) might see that as the same as Go. So, how about we
require the memory word for those situations, but not like yk? Visible mem everywhere" Tankun: "What's `move`? `give`?"
Asked "`copy` or `give`, required exactly where Go would quietly share?", the owner chose: "Y"

## D4. A procedure that may change what it's lent says `edit`, on the parameter and at the call

2026-12-21.

**Chosen.** Passing a value to a procedure lends it for the call. One that only reads it needs no word (D3). One that may
change it says **`edit`** on the parameter, and the call says it too, or it's refused (the syntax around the word is a
placeholder):

```
// heal may change goblin
heal(edit goblin, by: 5)
sort(edit scores)

// show only reads it
show(goblin)
```

So no word at a call means nothing of the caller's changes, and `copy`, `give` (D3) and `edit` each say what happens to
the value. `mut` is left for making a name that can change.

**Not decided.** How a method that changes its value is called. What happens when one call is lent the same value twice.

**Weighed.**
- `mut` at the call, as `heal(mut goblin)`, which the design session proposed. It reads as making a new name, two jobs
  for one word, against goal 3 (D2).
- `lend.mut`, as Tankun says Cyborg has it. Friend writes no word for plain lending, so a reader would meet a kind of
  `lend` without ever meeting `lend`, and need two ideas for one word. It would make the house languages look alike.
- Plain `lend`. Reading is lending too, and the word doesn't say the value may change. `change` says it, but is longer.
- Nothing at the call, as in Wax (Wax D225), which has no memory words. A Go programmer reads `heal(goblin)` as leaving
  goblin alone, since in Go it does, and Go's `slices.Sort(xs)` changes `xs` with no sign of it.

**Tankun's words.** Tankun: "Sounds like decl" Tankun: "In Cyborg, it's `LEND.mut`" Asked "Go with `edit`?", the owner
chose: "Y, go with `edit`"

## D5. Shared data is `shared`, with its lock built in, reached only in a `read` or `edit` block

2026-12-21.

**Chosen.** Data that several goroutines use at the same time is marked `shared` where it's made, and its lock is part of
it. It's reached only inside a block, which locks it on the way in and unlocks it at `end` (the syntax is a
placeholder):

```
scores = shared {"A": 10, "B": 10}

edit scores as s
    s[key: "A"] = s[key: "A"] + 1
end

read scores as s
    show(s[key: "A"])
end
```

- **`edit` lets one goroutine in at a time, and `read` lets many look at once.** `edit` means what it does in D4: this
  may change it.
- **Using it outside a block is refused,** so the lock can't be forgotten, and `end` unlocks it even when something
  fails halfway.
- **Passing it around needs no word** (D3): sharing is its point, and `shared` says so where it's made.

With D3, no Friend program can have a data race, and that's checked before it runs.

**Not decided.** Deadlocks, where two goroutines each wait for what the other has open.

**Weighed.**
- A lock beside the data, as Go's `sync.Mutex`. Nothing makes a program use it, and forgetting it once is a data race
  that still compiles.

**Tankun's words.** Tankun: "What's this?" Asked "Does that make sense, and should Friend work that way?", the owner
chose: "Y. A Q before we continue, is `xs[pos: 3]` an exception in Wx?"

## D6. Friend takes Wax's bracket rule

2026-12-21.

**Chosen.** Each bracket has one job, as in Wax (Wax D228, D232):

| Bracket | Its job | As |
|---|---|---|
| `( )` | a procedure's parameters, and its arguments at a call | `heal(edit goblin, by: 5)` |
| `{ }` | the parts of something, listed: items, fields, pairs | `{1, 2, 3}`, `Enemy{name: "Gob"}`, `{"orc": 3}` |
| `[ ]` | right after something, which one exactly, always labelled: a value's part, or a type's settings | `xs[pos: 1]`, `scores[key: "A"]`, `Array<Int>[len: 3]` |
| `< >` | a generic's types | `List<Int>` |

Two jobs are exceptions, named here and written with no mark, as in Wax (Wax D230): `( )` also groups maths, as
`(a + b) * 2`, and text fills in its braces, as `"{goblin.hp} hp"`.

**Not decided.** How a type is written beside a name, as Wax's spaced ` : `, and which labels Friend's `[ ]` takes.

**Tankun's words.** The design session offered Wax's bracket rule as it stands. Tankun: "Y, take Wax's bracket rule"

(Changed by D10: `[ ]` narrows down which one, and can also stand in front of a type, as `[3] Int` and `[Text] Int`.)

(Changed by D14: the two exceptions are marked, as `#(a + b) * 2`, and text is filled in with `#{ }`. Examples from before
D14 leave the mark out.)

## D7. `=` makes a name for good, `<-` makes and changes one that can change, and the type follows the name

2026-12-22.

**Chosen.**

```
max_hp Int = 30
name _ = "Gob"
mut hp _ <- 30
hp <- 20
```

- **A name is made with its type after it,** as in Go, or with `_` for the type Friend assumes from the value.
- **`=` says what a name is, for good. `<-` puts a value into a name that can change,** where a `mut` name is made and
  wherever it, or a part of it, is changed.
- **Mismatches are refused:** `mut x _ = 0`, and `x _ <- 0` with no `mut`.
- **`<-` has a space on each side,** so `hp <-5` is refused, and `hp < -5` compares.

A line that makes a name always has a type or `_`, and a line that changes one never does, so neither can be mistaken
for the other. `:` is left with one job, naming a value, as `by: 5` and `Enemy{name: "Gob"}`.

**Not decided.** How goroutines send values to each other, since Go's `<-` for channels now means something else.

**Weighed.**
- Wax's way, `mut hp : _ = 30` and `hp = 20`, which the design session proposed. `=` would both say what a name is and
  change it. Wax moved to `<-` too (Wax D237), as Cyborg already had (its D495), and both keep a ` : ` before the type.
- Go's `:=` to make and `=` to change, one character apart. Mixing them up in a block quietly makes a second name.
- No `mut`, since `<-` already shows it. `hp _ <- 30` and `hp _ = 30` would again differ by one symbol.
- `immut` on names that never change, as Cyborg has (its D499). `=` already says it, against goal 1 (D2).

**Tankun's words.** Their sketch, has code. Asked "Take it for Friend, with `mut x _ = 0` and `x _ <- 0` refused, and a
space required on both sides of `<-`?", the owner chose: "Y"

(Changed by D34: a spaced ` : ` stands before the type, as `max_hp : Int = 30` and `mut hp : _ <- 30`.)

## D8. Every block closes with plain `end`

2026-12-22.

**Chosen.** A block closes with `end` and nothing after it, whatever opened it. `{ }` can't close one, since it means a
list of parts (D6).

**Weighed.**
- `end` with the word that opened the block, as `end if` and `end proc`, and a procedure's name too, as `end proc
  heal_party`. It says what just closed, and finds a missing `end` at once. But every block gets longer, a two-line one
  included, and a name there has to change with the procedure's. Indentation already shows what closes, and an editor
  can show the name beside `end`, as Wax's does (Wax D102, D208).

**Not decided.** Whether indentation is required, as in Wax, which would also find a missing `end`.

**Tankun's words.** Tankun: "Show me the named end ver" Tankun: "You forgot `proc` in name?" Asked "Keep plain `end`?",
the owner chose: "plain"

## D9. `mut` is only for names, and a parameter is never `mut`

2026-12-22.

**Chosen.** `mut` means one thing, that a name can change (D7), and says nothing about anyone else's value. A parameter
whose change reaches the caller is `edit` (D4), and `mut` on a parameter is refused. A procedure that wants a number of
its own to change makes a name for it:

```
proc count_down(from Int)
    mut n _ <- from
    while n > 0
        show(n)
        n <- _ - 1
    end
end
```

**Weighed.**
- `mut` on the parameter and `edit` at the call. The parameter is a declaration, so `mut` wouldn't be out of place, as
  it is at a call (D4), but by D7 `mut hp Int` says only that the procedure's own `hp` can change, as Rust's `mut hp:
  i32` does. Making it reach the caller would give `mut` two meanings.
- Wax has `mut` on parameters for this (Wax D225), with no memory words of its own to tell the two apart.

**Tankun's words.** Tankun: "`edit` or `mut`" Tankun: "Would `mut` there mean the same as **our** `mut`?" Asked "So keep
`mut` for names and `edit` for parameters?", the owner chose: "Y"

## D10. `[ ]` narrows down which one, after something or in front of a type

2026-12-22.

**Chosen.**

> **`[ ]` narrows down which one.**
>
> 1. **After something, it's labelled:** `xs[pos: 1]`, `Float[unit: secs]`. This is the house rule, the same as Wax and
>    Cyborg.
> 2. **In front of a type, it has a space and no label:** `[3] Int`, `[Text] Int`. This is Friend's speciality, and it
>    says how you'll find each one.

```
// which Int? the one for that Text
scores [Text] Int

// which one in scores? the one for "A"
scores[key: "A"]

// refused: no label
scores["A"]

// refused: it narrows nothing, so it's {1, 2, 3}
[1, 2, 3]
```

So `[3] Int` is an array of 3, and `[Text] Int` a map from `Text` to `Int`. This changes D6's wording for `[ ]`; the
other brackets stay as D6 has them.

**Not decided.** How a list is written: an empty `[ ]`, as in `[] Int`, narrows nothing. Whether `Array<Int>[len: 3]`
stays beside `[3] Int`.

**Weighed.**
- D6's rule alone, "right after something, which one exactly, always labelled", with arrays and maps as generics,
  `Array<Int>[len: 3]` and a map of two types. `[3] Int` and `[Text] Int` are shorter, read left to right when nested,
  and are the shape Go programmers know, `[3]int` and `map[string]int`.
- The cost, which made Flint turn these forms down (Flint D38): an array and a map are written unlike any other generic
  type.
- Umbrellas the design session tried first: "the left gives you the right" and "what you pick with", which fit almost
  anything, and "places in a list, array or map", which threw out a type's settings, as `Float[unit: secs]`.

**Why this won.** One rule covers both forms, and it's the house rule's own idea, used from the other side: `xs[pos: 1]`
asks which item, and `[Text] Int` asks which `Int`.

**Tankun's words.** Settled in Cyborg's design session, where Tankun took it, and checked against that session's
transcript. The two forms and the space are Tankun's idea; the wording is that session's. Tankun: "I wanted it to be
basically the same as Wax's `[]` + its own specialty changing the rule. There should be an umbrella that allows `[Text]
Int` shit alongside Wax/Cyborg's  `[]` rule" Asked "Is that the umbrella you wanted?", the owner chose: "Y, send it to
Wax Design Claude"

(Changed by D35: the second half goes. `[ ]` only stands after something, labelled, and an array is `Array<Int>[len: 5]` and
a map `Map<key: Text, value: Int>`.)

## D11. A list is `List<Int>`, with an optional limit, `[len.max: 10]`

2026-12-22.

**Chosen.**

```
names List<Text> = {"Mia", "Bo"}

// at most 10 items
mut bag List<Text>[len.max: 10] <- {}

// refused before it runs: 3 items, limit 2
tiny List<Text>[len.max: 2] = {"a", "b", "c"}
```

- **A list is a generic type,** `List<Int>`, and grows as it needs to unless it has a limit.
- **`[len.max: 10]` limits it,** as in Wax (Wax D73), by D10's labelled form. Adding past the limit is the failure
  `full`, which has to be handled, and a literal that's too long is refused.
- **The limit is part of the type.** A list goes into a limit at least as big, or into none, and into a smaller one it
  can fail with `full`.

**Not decided.** How a failure is written and handled. Whether other types take bounds, as `Int[min: 0]` in Wax.

**Weighed.**
- `[] Int`, which the design session brought in from Go's `[]int`. An empty `[ ]` narrows nothing, so D10 refuses it.
  The cost is that a list looks unlike an array, `[3] Int`, and Go programmers will type `[]` from habit.
- No limits, as in Go, where a slice always grows. A server's queue with no limit can use up its memory, and checking
  the length is left to whoever adds to it.

**Tankun's words.** Tankun: "Wait, why is `[] Int` was possible?" Tankun: "Stll short, I guess. Anyways, can Friend put
bounds on ls like Wax yet?" Asked "Lists as `List<Int>`, with an optional `[len.max: 10]`?", the owner chose: "Y"

## D12. A procedure is `proc`, and a type after its `( )` is what comes out

2026-12-22.

**Chosen.**

> **A type after `( )` is what comes out.**

```
// an Int comes out
proc double(n Int) Int
    return n * 2
end

// nothing comes out, so there's no type
proc heal(edit goblin Enemy, by Int)
    goblin.hp <- _ + by
end

// refused: it gives back a Text, but nothing says so
proc greet(name Text)
    return "Hi, {name}"
end
```

- **The word is `proc`,** for procedure, whether or not anything comes out.
- **Parameters are written like any name,** the name and then its type (D7), with `edit` in front where the caller's
  value may change (D4).

**Weighed.**
- `func`, Go's word. In maths a function always gives something back, and `heal` only does something (goal 3, D2). The
  cost is that Go programmers will type `func` from habit, and the refusal can offer `proc`.
- `->` before the result type, as Wax and Cyborg write it. It would be the only mark in front of a type in Friend, which
  puts none before a name's (D7).
- "A type says what the thing before it is", which the design session tried as the rule. `double` isn't an `Int`: it
  takes one and gives one. What comes out of its `( )` is.

**Tankun's words.** Tankun: "`) Int` could be read as the `proc`'s type/ret_ty. And we could just say a ty after a brack
means return or an ubrella like out" Tankun: "`proc` has multiple types, though" Asked "`proc`, with what comes out
written after the `( )`?", the owner chose: "Y"

(Changed by D22: a procedure that takes nothing has no `( )` on its first line, so what comes out is the type at the end of
that line, as `proc roll_dice Int`.)

(Changed by D34: `->` stands before what comes out, as `proc double(n : Int) -> Int`.)

## D13. A procedure lists how it can fail, and every call says what happens then

2026-12-22.

**Chosen.**

> **A procedure lists how it can fail, and every call has to say what happens then.**

```
proc load_level(name Text) Level ! {not_found, broken}
    if not exists(name)
        fail not_found
    end
    return read(name)?
end

// use another value instead
level _ = load_level("cave") ?? default_level()

// pass the failure up to the caller
level _ = load_level("cave")?

// refused: it can fail, and nothing says what happens
level _ = load_level("cave")
```

- **`! {…}` lists the failures** on the procedure's first line, after what comes out (D12), in `{ }` since they're a
  list of parts (D6).
- **`fail name` fails on purpose.**
- **`?` passes a failure up, and `??` gives a value to use instead.**

These are Wax's words for them (Wax D44, D84, D232).

**Not decided.** Whether a failure can carry details, as Go's errors carry a message. How each failure is handled
separately, and Wax's `ignore`, `crash`, `otherwise` and handlers.

**Weighed.**
- Go's error values, checked by hand. `if err != nil` follows almost every call, the case goal 1 (D2) names as simple
  starting to feel bad, and `level, _ := …` throws an error away with nothing refusing it (goal 4).

**Tankun's words.** Asked "Start from that rule, with `! {…}`, `fail`, `?` and `??`?", the owner chose: "Y, does Friend
have marked exceptions?"

## D14. A symbol always does its own job, and doing another is marked `#`

2026-12-22.

**Chosen.**

> **A symbol always does its own job. Where one does another job, it's marked `#`, and that's allowed only when nothing
> else already does that job.**

```
// ( ) is what a procedure takes, so grouping is marked
total _ = #(a + b) * 2

// { } lists parts, so filling in text is marked
show("#{hp} left")

// refused, mark or no mark: {1, 2, 3} already does this
#[1, 2, 3]
```

Those two are the only exceptions, and each one is named here in the design. This changes D6, which left them unmarked.

**Weighed.**
- No mark, as in Wax (Wax D230) and D6. The design session's reason was that everyone already reads `(a + b)` right,
  which is the reason goal 3 (D2) turns down. Wax left them unmarked because it's a scripting language.
- "You can tell the two apart by where they stand", which the design session first proposed as part of the rule. The
  mark isn't there because a reader would trip, but because a rule was broken, so that every symbol with no mark can be
  trusted. That reason is Tankun's, given for Cyborg (its D501, D502).
- The cost: a `#` on every group of maths and every value in text, both common, where Go programmers will leave it out
  at first. There's one fix each time, so the refusal can give it.

**Why this won.** Nobody has to know a list of exceptions to trust what they read, so syntax they've never seen can be
guessed. It matches Cyborg (its D490, D501, D502) and Flint (Flint D3, D5).

**Tankun's words.** Tankun: "So, we need a rule for exceptions, then. How can they be excempt" Tankun: "Ask Cyborg on
what are marked exceptions actually  for" Asked "Mark exceptions with `#`, under that rule?", the owner chose: "Y"

## D15. A failure can carry parts, listed in `! {…}`

2026-12-22.

**Chosen.**

> **A failure can carry parts, and anything listed in `! {…}` shows what they are.**

```
proc load_level(name Text) Level ! {not_found, broken{line Int}}
    if not exists(name)
        fail not_found
    end
    return read(name)?
end

// allowed
fail broken{line: 12}

// refused: broken needs its line
fail broken
```

`{ }` does its own job here, listing parts (D6), so it needs no `#` (D14). A failure with nothing to say stays a name.

**Weighed.**
- Failures as names only, as in Wax. A server's log needs to say which file or line, and code may need it too.
- A message in every failure, as Go's errors have. The useful part ends up inside a sentence, as `"cave.lvl:12: bad
  tile"`, and code has to search the text for it.
- The cost: a part added later changes the procedure's first line, and code that handles that failure may change too.

**Tankun's words.** Asked "Let failures carry parts like that?", the owner chose: "Y"

## D16. After `otherwise`, every failure gets its own `case`

2026-12-22.

**Chosen.**

> **After `otherwise`, every failure in the list gets its own `case`.**

```
level _ = load_level("cave") otherwise
    case not_found
        instead default_level()
    case broken{line}
        show("bad tile on line #{line}")
        return
end
```

- **`case broken{line}` takes the part out** (D15), so `line` can be used inside that case.
- **`instead` gives a value in place of the one that never came,** and the code carries on. `return` or `fail` leaves
  the procedure.
- **A failure with no `case` is refused,** so when a procedure gains a new failure, every `otherwise` that doesn't cover
  it is found before the program runs.

These are Wax's words (Wax D22, D157), from Unio.

**Not decided.** Wax's `ignore` and `crash` after `??`, and handlers.

**Weighed.**
- Go's `if errors.Is(err, …)`. Nothing says when a case is missing, or when a call gains a new error.
- The cost: `otherwise` and `instead` are two more words to learn.

**Tankun's words.** Asked "Take `otherwise`, with a `case` for every failure?", the owner chose: "Y"

## D17. There's no `nil`: a value that might not be there is a `Maybe`

2026-12-22.

**Chosen.**

> **There's no `nil`. A value that might not be there says so in its type, with `Maybe`.**

```
proc nearest_enemy() Maybe<Enemy>

// always a real Enemy, with a spare if there was none
enemy _ = nearest_enemy() ?? training_dummy()

// refused: it might not be there
nearest_enemy().hp <- _ - 5
```

- **A type without `Maybe` always holds a real value,** so it never needs checking.
- **`??` gives a value to use instead,** as it does for a failure (D13).

**Not decided.** How the value is taken out of a `Maybe` when there's one and something else is done when there isn't.

**Weighed.**
- Go's `nil`. A pointer, map or interface can be `nil` with nothing in its type saying so, and using it can crash the
  program (goal 4, D2).
- The cost: a value has to be taken out before it's used, and a translator that can't tell whether a Go pointer may be
  `nil` has to write `Maybe`.

This is Wax's answer too (Wax D38), and Flint's (Flint D24).

**Tankun's words.** Asked "No `nil`, and `Maybe<Enemy>` for something that might not be there?", the owner chose: "Y"

## D18. A `record` has all of its parts, and a `one_of` is one of its cases

2026-12-22.

**Chosen.**

> **A `record` has all of its parts. A `one_of` is one of its cases.**

```
record Enemy
    name Text
    hp Int
end

one_of Event
    hurt{amount Int}
    healed{amount Int}
    died
end

goblin _ = Enemy{name: "Gob", hp: 30}

match event
    case hurt{amount}
        show("took #{amount}")
    case healed{amount}
        show("got #{amount} back")
    case died
        show("gone")
end
```

- **Parts are written like any name,** the name and then its type (D7), and values are made with `{ }` (D6).
- **`match` reads a `one_of`, and must have a `case` for every one,** as `otherwise` must for failures (D16).
- **`Maybe` (D17) is a `one_of` with two cases,** `some{value}` and `none`, so `match` takes the value out of it.

These are Wax's words (Wax D27, D36, D37).

**Not decided.** How a `one_of`'s value is written where its type isn't clear, as Wax's `Event.hurt{amount: 5}`. Methods.

**Weighed.**
- `struct`, Go's word. It's short for "structure", which could mean anything; a record is a set of facts about one
  thing (goal 3, D2).
- Go's way of faking a `one_of`, an interface with a type switch. Nothing says when a case is missed.

**Tankun's words.** Asked "`record` and `one_of`, with `match` covering every case?", the owner chose: "Y"

## D19. Methods live inside their type, and are called only with `|>`

2026-12-22.

**Chosen.**

> **`|>` passes the value on its left into the procedure on its right.**

```
record Enemy
    name Text
    hp Int

    proc is_alive(enemy Enemy) Bool
        return enemy.hp > 0
    end

    proc hurt(edit enemy Enemy, by Int)
        enemy.hp <- _ - by
    end
end

if goblin |> is_alive()
    edit goblin |> hurt(by: 5)
end
```

- **A method is a `proc` inside its `record` or `one_of`,** and its first parameter is the value it works on.
- **It's called only with `|>`,** so two types can each have a `hurt`, and the value on the left says which is meant.
- **`edit` goes in front of the value where the method may change it,** as at any call (D4).
- **`.` only gets a part,** as `goblin.hp`.

This is Wax's `|>` (Wax D233) and Flint's (Flint D37), with `edit` added.

**Not decided.** Whether `|>` can chain plain procedures, as Wax's slides do. Whether a method with nothing else to take
keeps its `()`, as here, or is written bare, as in Wax.

**Weighed.**
- `goblin.hurt(5)`, as Go and most languages write it. `.` would mean both getting a part and doing something, and in Go
  nothing at the call shows whether `goblin` may change.
- The cost: `|>` looks strange at first, and `edit goblin |> hurt(by: 5)` is longer.

**Tankun's words.** Asked "Methods inside their type, called only with `|>`?", the owner chose: "Y"

(Settled by D22: a method with nothing else to take is written bare, as `goblin |> is_alive`.)

## D20. A parameter is labelled only if its `proc` says so, on a `labels` line

2026-12-22.

**Chosen.**

> **A parameter is labelled only if its `proc` says so, and then the label is required.**

```
proc hurt(edit enemy Enemy, amount Int)
    labels {amount as by}
    enemy.hp <- _ - amount
end

proc max(a Int, b Int) Int

// allowed
edit goblin |> hurt(by: 5)
top _ = max(3, 5)

// refused: hurt says this one is `by`
edit goblin |> hurt(5)

// refused: max has no labels
top _ = max(a: 3, b: 5)
```

The `labels` line is the first in the body, each pair written `parameter as label`, as in Wax (Wax D41) and Flint
(Flint D9). Examples from before D20 leave the line out.

**Weighed.**
- Labelling every argument with its parameter's name, which the design session argued for after Tankun's sketch wrote
  `double(x: 10)`: one rule with no exceptions, matching `xs[pos: 1]` and `Enemy{name: "Gob"}`. The rule is simpler, but
  using it isn't: a caller has to know the name of every parameter of every `proc`, even `a` and `b`, and its writer
  can't rename one without breaking every call. An editor helps, but the language shouldn't need one.
- The same with the first argument bare, which the design session proposed first. It has the same trouble.

**Why this won.** A caller learns only the labels someone chose on purpose, and a parameter can read well inside, as
`amount`, and at the call, as `by`.

**Tankun's words.** Tankun: "If you actually think deeper, it's less simple than `labels {}`, because you have to know
every var name of every `proc` you use. And the screenshots just in case you say it like Cyborg. But tbh, IDE can help a
lot, but that's just not my vibe rn." Asked "`labels {amount as by}`, and a label only where the `proc` asks for one?",
the owner chose: "Y, and is `_` required for var yet?"

## D21. When a change reads the thing it's changing, that's written `_`

2026-12-22.

**Chosen.**

> **When a change reads the thing it's changing, that's written `_`.**

```
// allowed
hp <- _ - 1
enemies[pos: i].hp <- _ - 5

// refused: write `_`
hp <- hp - 1
```

So a name written out on the right is always a different one from the one on the left. The refusal gives the `_` form as
its fix.

A new name still needs its type, or `_` for the one Friend assumes (D7). The design session proposed dropping that `_`,
since `=` and `<-` already tell making from changing, and took it back: leaving something out should never quietly mean
"work it out", which is Tankun's reason in Wax (Wax D209).

**Weighed.**
- Allowing both, as Wax does. In `enemies[pos: i].hp <- enemies[pos: j].hp - 5` nothing would say whether `j` was meant
  or mistyped.
- The cost: `hp = hp - 1` is what most languages write, so people will type the name first.

This is Cyborg's rule too (its D495), and Flint's (Flint D8).

**Tankun's words.** Tankun: "Not what I meant (I meant `x <- _ + 1`), but whatever. And also, aren't you Wax Design
Claude. Don't you know the reason why Wax has `: _`?" Asked "Require `_` there?", the owner chose: "Y"

## D22. A disambiguator is written only where a form could be read two ways, and then always

2026-12-22.

**Chosen.**

> **A form gets a disambiguator only if it could be read two ways and nothing else in it says which. Then it's always
> written in that form.**

A form is a way of writing something, not one particular line. A disambiguator breaks no rule, so it isn't `#` (D14):
`#` is written however obvious a broken rule is, and a disambiguator only where there really are two readings.

What follows for an empty `( )`:

| Form | Two ways to read it? | `( )` with nothing in it |
|---|---|---|
| a plain call, `roll_dice()` | yes: run it, or hand it over | always |
| after `|>`, `goblin |> is_alive` | no, `|>` says run it | never |
| a `proc` line, `proc roll_dice Int` | no, `proc` says it's being made | never |

```
proc roll_dice Int
    return random(from: 1, to: 6)
end

// a program starts here, and takes something only if it's written
proc.main
    // runs it
    roll _ = roll_dice()

    // hands over the procedure itself
    repeat(roll_dice, times: 10)
end
```

- **A program starts at `proc.main`,** the main kind of procedure. It has no `( )` unless it takes something, as
  `proc.main(args List<Text>)`.
- **What comes out is the type at the end of a `proc` line,** with or without a `( )` before it (D12).

**Weighed.**
- Every form having one as soon as one form needs it, as Tankun first had it for Flint (quoted in Flint D2). It would
  put `( )` on `goblin |> is_alive` too, where `|>` already says it runs.
- `main` as an ordinary procedure with a special name, as in Go, which a reader is expected to know.
- The cost: `proc roll_dice Int` and `roll_dice()` don't match.

**Tankun's words.** Tankun: "That's what a disambiguator is, remember? Or is that from Cyborg?" Tankun: "The rule may
need sharpening, because `|>` there is already another disambiguator for bare `is_alive` running." Tankun: "No, I meant
the disambiguator rule itself needs sharpening" Asked "Take that as the disambiguator rule?", the owner chose: "Y"

(Changed by D34: `proc roll_dice -> Int`.)

## D23. Each kind of loop has its own word: `for` counts, `for_each` goes through items, `while` repeats

2026-12-22.

**Chosen.**

> **Each kind of loop has its own word.**

```
// count, up to and including the 3
for i from 1 to 3
    show("round #{i}")
end

// count, stopping before the 3
for i from 0 before 3
    show("#{i}")
end

// go through items
for_each name in names
    show(name)
end

// repeat while something's true
while hp > 0
    hp <- _ - 1
end
```

- **The first number of a `for` is always written,** so counting has no base of its own. `step_by` counts by something
  else, as `for i from 10 to 0 step_by -2`.
- **A loop's name can't be changed inside it,** since it isn't `mut` (D7).
- **`while true` goes on forever,** with no word of its own.
- **There's no `range`.** A short list is written out, as `{1, 2, 3}`, and a long one is built by a loop.

These are Wax's loops (Wax D146, D172).

**Not decided.** Leaving a loop early.

**Weighed.**
- `for` for everything, as in Go: one word with four jobs, against goal 3 (D2).
- `for.each`. `.` goes to a part or a kind of what's before it, as `goblin.hp` and `proc.main`, and `for_each` isn't a
  kind of `for`: it doesn't count.
- `for i in range(…)`, as in Python. `in` goes through items, which is `for_each`'s job, and a reader has to know
  whether the last number is included.

**Tankun's words.** Tankun: "`for_each` or `for.each`" Tankun: "No `in range()`?" Tankun: "What abt the `for` base?"
Asked "Take the whole set: `for … from … to` or `before`, `for_each`, `while`, and `pos` from 1 with `offset` from 0?",
the owner chose: "Y, and should we switch Wax to this?"

## D24. `pos:` counts places from 1, and `offset:` counts steps from the start, from 0

2026-12-22.

**Chosen.**

> **`pos:` counts places, from 1. `offset:` counts steps from the start, from 0.**

```
names List<Text> = {"Mia", "Bo", "Cy"}

// both are "Mia"
names[pos: 1]
names[offset: 0]

for_each name at pos i in names
    show("#{i}. #{name}")
end
```

`[ ]` after something always has a label (D10), so the label says how it's counted, and Friend needs no base. A place
that isn't there, as `names[pos: 0]`, stops the program at that line. These are Wax's labels (Wax D22, D66).

**Weighed.**
- One base for everything, from 0 as in Go or from 1. A bare number gives no sign of which, and mixing them up is where
  most off-by-one mistakes come from.
- The cost: two ways to reach one item. `offset:` suits maths, and lets a translator turn Go's `xs[i]` into
  `xs[offset: i]` with every number unchanged.

**Tankun's words.** Tankun: "Is Friend one-based of zero-based?" Asked "Take the whole set: `for … from … to` or
`before`, `for_each`, `while`, and `pos` from 1 with `offset` from 0?", the owner chose: "Y, and should we switch Wax to
this?"

## D25. Friend has no garbage collector: a value is freed when its owner is done with it

2026-12-23.

**Chosen.**

> **Friend has no garbage collector. A value is freed when its owner is done with it, and a `shared` one when its last
> user is.**

```
proc greet(name Text)
    message _ = "Hi, #{name}"
    show(message)
end
// message's owner ends here, so it's freed here
```

- **It follows from D3 to D5.** A value has one owner: `copy` makes a second value, `give` hands the owning over, and
  passing a value or an `edit` only lends it until the call ends. So the compiler knows where each one is freed, a value
  given away on only one way through an `if` included, and nothing is counted while the program runs.
- **Only `shared` counts its users** (D5), safely between goroutines, and is freed at its last.
- **What a `read` or `edit` block lends can't leave the block** unless it's copied, since it isn't owned there.
- **Go's collector stays only until the last Go code is translated** (D2), and isn't used for Friend's own values in the
  end.

This changes D2, whose text kept Go's collector. The design session had put that in as background, and Tankun never chose
it by itself.

**Not decided.** Two `shared` values that hold each other, which neither count would ever free. How code that works on raw
memory is written and marked.

**Weighed.**
- Go's garbage collector. It lets anything point at anything with nothing to write, but it uses about twice the memory in
  use by default and works beside the program, to find out what Friend already knows before it runs.
- Wax's way (Wax D15), which has no collector either, and counts how many names hold each value while a script runs,
  since `b = a` shares one until it's changed. Friend refuses that line (D3), so there's nothing to count.
- The costs: more work for the compiler, things that point back at each other are awkward to write, and whether it's as
  fast as Go (D2) has to be measured.

**Why this won.** It's Wax's memory with the copying made visible, and servers use less memory, with nothing cleaning up
in the background.

**Tankun's words.** Tankun: "What no. Wdym Friend uses a GC? You sure?" Tankun: "Isn't Friend supposed to follow Wax's
mem?" Asked "Write down the rule, no garbage collector?", the owner chose: "Y"

## D26. Friend's `std` is Go's, translated: what fits stays, and what breaks Friend's rules is changed

2026-12-23.

**Chosen.**

> **Friend's `std` is Go's, translated into Friend. What already fits stays, and what breaks one of Friend's rules gets
> changed. In the end, there's no Go left.**

- **Go's own version runs inside at first** (D2), until each part is translated. Go's scheduler is translated too, and its
  garbage collector is deleted, not translated (D25).
- **What fits is clear by itself and as safe as the rest of Friend,** as `json`, `http`, `time`, `sort` and `split`. That
  Go programmers already know it is never the reason (goal 3, D2).
- **What Go does with `err` and `nil` always changes,** into listed failures (D13) and `Maybe` (D17).
- **What a thing is for is asked before its name.** Go's `fmt` shows, fills in text and reads. Filling in is part of every
  text (D14), so `fmt` goes rather than being renamed.

**Not decided.** Which modules there are, their names, and the order they're translated in. Where showing and reading
live. How a module is brought in and reached. The design session's list of what a server needs: `http`, `json`,
`database`, `log`, `time`, `tasks`, `crypto`, `html`, `files`, `settings` and `test`.

**Weighed.**
- Go's code kept inside for good, with Friend's names outside, which the design session first proposed. It goes against
  D2, keeps a Go compiler in Friend forever, and leaves Go's races and `nil` crashes in the library.
- Writing it all new. It would take years, and new mistakes in code such as encryption cost the most.
- Changing everything to look like Friend's own. It makes moving from Go harder for nothing (goal 2, D2).
- The costs: Go's code never says who owns a value, so someone has to choose `copy`, `give` or `shared` as it's
  translated (D3, D5). The parts in assembly can't be translated. Go's security fixes have to be brought over quickly.

**Tankun's words.** Tankun: "Aren't we supposed to translate?" Tankun: "What if some of Go's already fit?" Tankun: "Why is
`fmt` changed?" Then a question about `printf`, has code. Asked "Take it: what already fits stays, and what breaks one of
Friend's rules gets changed?", the owner chose: "Y"

## D27. Work that's done and never used is refused, and `unused` marks a throwaway

2026-12-23.

**Chosen.**

> **Work that's done and never used is refused.**

```
// refused: it worked out a total, and nobody ever looks at it
total _ = add_up(prices)

// allowed: thrown away on purpose
unused saved _ = save(game)

// allowed: a proc does nothing until it's called
proc add_up_old(prices List<Int>) Int
```

- **A name that's never read is refused, and so is a module that's brought in and never used.**
- **A `proc` nobody calls is allowed.** The compiler leaves it out of the finished program, and the editor shows it faded.
- **`unused` in front of a name throws its value away on purpose,** as in Wax (Wax D3) and Flint (Flint D14).

**Not decided.** A call on a line of its own that gives something back, with nothing taking it (settled by D28). How a
module is brought in.

**Weighed.**
- Refusing a `proc` nobody calls too. It's rarely a mistake, as one written before the code that calls it, and it would
  spread: taking out one call would refuse that `proc`, and then the ones only it called.
- Go's `_` as a name that throws a value away. `_` already means the one Friend assumes (D7, D21).
- The cost: a dead `proc` can stay in the code until someone notices it's faded.

**Why this won.** One rule covers names, modules and `proc`s, with no exceptions, and it catches what's usually a mistake.

**Tankun's words.** Tankun: "Is an unused `proc` refused yet?" Asked "Take that rule, with `unused` for throwing something
away on purpose?", the owner chose: "Y"

## D28. A call whose answer nobody takes is refused

2026-12-23.

**Chosen.** D27's rule covers a call on a line of its own, too: if it gives something back, that has to go somewhere.

```
// refused: a total comes out, and it goes nowhere
add_up(prices)

// allowed
total _ = add_up(prices)
unused total _ = add_up(prices)

// allowed: heal gives nothing back
heal(edit goblin, by: 5)
```

**Weighed.**
- Letting it through, as Go does. An answer that mattered can be lost with nothing said, such as how much of a file was
  really written.
- The cost: `unused` on calls made only for what they do.

**Why this won.** It's the same rule, with no exception for a call, and Wax's too (Wax D3, D70).

**Tankun's words.** Asked "Refuse that too?", the owner chose: "Y"

## D29. A value's part is written with `'`, as `goblin'hp`, and `.` only makes something more exact

2026-12-23.

**Chosen.**

> **`a.b` is still an `a`, only more exact. `a'b` is a's b, a part of a value.**

```
proc hurt(edit enemy Enemy, amount Int)
    labels {amount as by}
    enemy'hp <- _ - amount
end

show("#{goblin'name} has #{goblin'hp} hp")
show(enemies[pos: 1]'name)
total _ = names'len
```

- **`.` narrows, and nothing else:** `proc.main` is a `proc`, and `len.max` a `len`. The test is whether `a.b` is still an
  `a`, whatever the words are.
- **`'` reads a part, or changes one,** a list's length included: a goblin's hp is a number, not a goblin.
- **Text has only `" "`,** a single character included, so `'` has this one job.

Examples from before D29 write a part with `.`. This changes D19's "`.` only gets a part" and D23's reading of `.` as a part
or a kind.

**Not decided.** `::`, for something from a module or a named set, and how a module is brought in.

**Weighed.**
- `goblin.hp`, as nearly every language writes it. `.` would have two jobs, making something more exact and reaching for
  something else, and that everybody is used to it isn't a reason (goal 3, D2).
- `goblin::hp`. It fits "something else, found inside", but a value would look like a module.
- `hp of goblin`. It turns around when chained, as `len of name of goblin`, and an editor can't suggest what comes first.
- `goblin[part: hp]`, by D10's rule. Far too long for something this common.
- `goblin->hp`, as C has it. It's one flip away from `<-`.
- "What belongs to the thing before it" for `.`, which the design session tried in order to keep both jobs. Its test went
  by how a word was spelled: `proc.main_procedure` would have failed it.
- The costs: `'` holds a character in Go and text in JavaScript and Python, editors add a second one by themselves, and
  it looks strange at first.

**Why this won.** Ada and SPARK write it this way, as `Names'Length`, and it reads as English does, "goblin's hp". Each mark
has one job, and it's one key with no shift.

**Tankun's words.** Tankun: "Wait, I just noticed `.` is doing two things" Tankun: "Even though it's consistent. I still
think it could be confused with a `goblin` module. So, any ways to do `goblin.hp` without a dot?" Asked "Take
`goblin'hp`?", the owner chose: "No one would misread it as char. Hm. I think it's good. We'll have to change Wax's too, I
thin"

## D30. A symbol that uses its pieces' meanings needs them to mean that everywhere

2026-12-23.

**Chosen.**

> **If a symbol's meaning uses the meaning of its pieces, each piece must mean that wherever else it's used. If it
> doesn't, the pieces mean nothing in it. Either way, a piece doesn't have to exist by itself.**

The test is to say the symbol in words, and see whether a piece shows up in what was said.

| Symbol | In words | Uses its pieces? | So |
|---|---|---|---|
| `!=` | "not equal" | yes, `!` as "not" and `=` as "equal" | refused: `!` lists failures (D13), and `=` makes a name (D7) |
| `>=` | "greater or equal" | yes | refused: `=` isn't "equal" |
| `<-` | "put into" | no | fine, and it's neither less than nor minus |
| `\|>` | "pass along" | no | fine, with no `\|` in Friend |
| `??` | "or else use" | no | fine |

- **A pair is a symbol of its own,** as `" "` and `( )` are, and isn't the single mark it's made of.
- **It's about pieces.** One symbol wanting two jobs is D14's.

**Not decided.** Friend's comparisons, which can't be `!=`, `>=` or `<=`. Whether a character is written `'a'`, which this
rule allows beside `goblin'hp` (D29).

**Where it comes from.** Tankun came up with it in Cyborg's design session on 2026-12-17, seeing that `!=` reads as "not
equal", which makes `!` mean "not", while `! {…}` lists failures. It was never given a number there. Its first wording,
"read either as one picture or as its parts", didn't say who decides which; saying it in words does.

**Weighed.**
- No rule, choosing each symbol by feel. `!=` and `! {…}` would both have looked fine, one at a time.
- The cost: Go programmers type `!=` and `>=` all day.

**Why this won.** It can be checked by anyone, and it explains what Wax had already chosen, `not_eq` and `at_least`. Wax
takes it too (Wax D260).

**Tankun's words.** Tankun: "Does Friend and Wax have Cyborg's symbol seeing rule, it's related to shit like `->` and `!=`"
Tankun: "`'a'` is two, though" Tankun: ""If a symbol's meaning uses the meaning of its pieces, those pieces must mean that
everywhere. If it doesn't, the pieces mean nothing in it." Also, it doesn't force us to have a separate of that piece"
Asked "Take it like that, for Friend and Wax both?", the owner chose: "Y. And I have another before going back to Wx"

(Changed by D32: spaces are part of a symbol, so the pieces of `!=` and `>=` aren't the spaced `!` and `=`. They're allowed
by this rule, and still not taken.)

## D31. A pair is its own symbol, and the first mark always says which one it is

2026-12-23.

**Chosen.**

> **A pair is its own symbol. It isn't the single mark it's made of. You can always tell which one it is at the first
> mark, without reading on.**

| Single, between two things | Pair, round something |
|---|---|
| `hp < 5`, less than | `List<Int>`, a list of Ints |
| `goblin'hp`, goblin's hp | `'a'`, the character a |

```
// spaces round it: less than
hp < 5

// right after a name, no space: a pair
List<Int>

// refused: it could be either
hp<5
```

- **`<` and `>` have a space on each side when they compare, and none in a pair.** The space is what makes the first mark
  enough, so it's required, not a matter of style.
- **`'` right after a name is a's b** (D29), and anywhere else it opens a pair.
- **D14 stands:** a pair and a single mark each do their own job, so neither needs `#`.

**Not decided.** Whether a character is written `'a'`, which this allows. `:` beside a spaced ` : `, one mark that differs
only by a space (allowed by D32).

**Weighed.**
- Leaving spaces to the writer, as most languages do. Then `a<b` can be either, and something else has to say which.
- An extra mark where it's unclear, as Rust's `parse::<i32>()`, the "turbofish". It's written in some places and not in
  others, which D22 doesn't allow.
- `[ ]` for a generic's types, as Go has it for this reason. `[ ]` has its own job here (D10).
- The costs: `hp<5` is refused, and a pair that's never closed can look like a single mark, which is refused too.

**Why this won.** Neither the compiler nor a reader ever has to go back and read a line again. Unio D17 had the spaces for
`<` and `>` only, and this is the reason behind them.

**Tankun's words.** Tankun: "Wait, `<` and `<>` are the same situation as `'` and `''`, and it's diff from `:` and ` :`. So,
let's take this first." Tankun: ""A pair is its own symbol. It isn't the single mark it's made of."
I think there has to be a rule (if not already) to stop us from turbofish, which we already solved with require space (which I
like, but the other langs treat it as a crime)" Asked "Take it like that?", the owner chose: "Y"

## D32. Spaces are part of a symbol, and being allowed isn't being taken

2026-12-23.

**Chosen.**

> **1. A symbol is its marks and the spaces it's written with. If either is different, it's a different symbol, as long as
> mixing them up is always refused.**
>
> **2. Allowed doesn't mean taken. A symbol still has to be the clearest way to say the thing.**

```
// spaced: what type it is
hp : Int

// tight: what value it gets
Enemy{hp: 30}

// refused, with `hp : Int` as the fix
hp: Int
```

- **A slip with a space is always refused,** with the right form as the fix. It never quietly means the other one. Where
  that can't be promised, the two can't both be symbols.
- **`!=` and `>=` aren't refused by D30 any more, and aren't taken either.** Their pieces are tight, while Friend's own `!`
  (D13) and `=` (D7) are spaced.

**Not decided.** Whether types are written with ` : `, which this allows and D7 leaves out (settled by
D34). Friend's comparisons.

**Weighed.**
- Leaving spaces out, as the design session argued: a reader sees the same `!` in `!=` and ` ! {…}`. Tankun, who first
  raised that clash, looked again and found them clearly different, since one stands alone in front of a list and the other
  is stuck to an `=`.
- One tight `:` for both, as "`:` says what goes in the place before it". It would fit types without this rule, and was
  never settled.
- The cost: D30 will rarely refuse anything now, since a symbol's pieces are always tight, so choosing well is left to the
  second line.

**Why this won.** A rule says what's possible, and choosing stays with Tankun.

**Tankun's words.** Tankun: "Or... We allow space in that design rule. ` :` should work, and... `!=` and ` ! ` would work too,
fuck! Wait, would the second work?" Tankun: "Allowed doesn't mean we to take it, though. And wait, honestly? I think I was
worrying about `!=` and ` ! {}` too much. They're clearly not the same thing. So, maybe that rule will work, but we just have
to add that we're not forced to use what's allowed" Asked "Take the two, for Friend and Wax both?", the owner chose: "Y"

## D33. Friend is the Go of Soclets, and simple is preferred, without a veto

2026-12-23.

**Chosen.** Goal 1 of D2 becomes:

> **Friend is the Go of Soclets: made for servers, quick to build, easy to ship, and written like its siblings. Simple is
> preferred, but it doesn't get a veto.**

| | Its job in the family |
|---|---|
| Cyborg | loud and explicit, for control over everything |
| Wax | light scripts inside a game |
| Friend | servers: many things at once, quick to build, easy to ship |

D2's other four goals stay: easy to move to from Go, clear terms, safer than Go, and about as fast.

**Weighed.**
- The first goal as it was, "simple, until simple starts to feel bad", used as a gate. It turned away a spaced ` : ` before
  a type only because the code wasn't provably worse without it.
- Dropping simple altogether. It keeps Friend from collecting every idea, and it's why Go programmers would come.
- The cost: "does it fit the family, and does Tankun like it?" is a softer test, so more will get in, and saying no is
  left to judgement.

**Why this won.** It says what Friend is for, and lets it look like Wax and Cyborg rather than like Go with other words.

**Tankun's words.** Tankun: "Wait, does it break simple?" Tankun: "Or fuck the simple rule, and just make it yk? The Go of
Soclets type of shit" Asked "Change goal 1 to that, with ` : ` and `->` in?", the owner chose: "Y"

## D34. A type stands after a spaced ` : `, and what comes out after `->`

2026-12-23.

**Chosen.**

```
record Enemy
    name : Text
    hp : Int
end

proc find(name : Text, enemies : List<Enemy>) -> Maybe<Enemy>
proc roll_dice -> Int
proc.main

max_hp : Int = 30
mut goblin : _ <- load_enemy("gob")?
```

- **A spaced ` : ` says what type a name, a parameter or a field is.** A tight `:` still gives a value, as `Enemy{hp: 30}`
  (D7), and one written for the other is refused (D32).
- **`->` says what comes out of a `proc`,** with or without a `( )` before it, and stands before `! {…}` (D13).
- **Examples from before D34 leave both out.**

This changes D7, D12 and D22.

**Weighed.**
- Bare types, as D7 had them and Go does. `enemy Enemy` says the same word twice, and `proc roll_dice Int` reads as if the
  dice were an `Int`.
- One tight `:` for both, as in TypeScript. It would need "`:` says what goes in the place before it" as its rule.
- The costs: a mark on every name, and `hp : Int` and `hp: 30` differ only by a space.

**Why this won.** The name and its type can be told apart at once, and it's how Cyborg writes them.

**Tankun's words.** Tankun: "Wait, does it break simple?" Tankun: "Or fuck the simple rule, and just make it yk? The Go of
Soclets type of shit" Asked "Change goal 1 to that, with ` : ` and `->` in?", the owner chose: "Y"

## D35. `[ ]` goes back to the house rule, with `Array<Int>[len: 5]` and `Map<key: Text, value: Int>`

2026-12-23.

**Chosen.**

> **1. `[ ]` goes right after something and says which one exactly, always with a label.**
>
> **2. `< >` holds a generic's types. One needs no label, and more than one are all labelled.**

```
record Enemy
    slots : Array<Int>[len: 5]
    loot : List<Int>[len.max: 5]
    kills : Map<key: Text, value: Int>
end

enemies[pos: 1]
kills[key: "orc"]

// refused: nothing before it
[5] Int

// refused: which is which?
Map<Text, Int>
```

- **An array holds exactly so many,** and a list as many as it needs, or up to its limit (D11).
- **The labels in `< >` have a tight `:`,** since each fills in a place, as `by: 5` does (D34).
- **`key` in a map's type is the label it's looked up with.**

This takes out the half of D10 that let `[ ]` stand in front of a type, `[5] Int` and `[Text] Int`, and brings back D6's
rule, which is Wax's (Wax D228, D31).

**Weighed.**
- `[5] Int` and `[Text] Int`, Tankun's own idea (D10). Shorter, but an array looked unlike a list for no reason a reader
  could see, and `[ ]` needed a second rule only for these two.
- `Array` back with maps left as `[Text] Int`. The second rule would stay for one thing.
- `val` for `value`. It saves two letters, looks cut short beside `key`, makes a variable that never changes in Kotlin and
  Scala, and Wax has `value`.
- The cost is length, most of all when nested, as `Map<key: Text, value: List<Enemy>>`.

**Why this won.** Lists, arrays and maps are built the same way: what it is, what's in it, and its limits. It's the family's
own rule (D33).

**Tankun's words.** Tankun: "So, we'll remove the `[]` rule mod?" Tankun: "I think you mean `Map<labels>`, yk? Like Wx"
Tankun: "Could just go `val`, tbh" Tankun: "Let me see `value`" Asked "Take those?", the owner chose: "Y"

## D36. Friend's licences are Wax's: Apache-2.0 WITH LLVM-exception, MIT-0 and CC BY 4.0

2026-12-25.

**Chosen.** Friend takes the same three licences as Wax (Wax D156):
- **The implementation and tools,** once there are any: Apache-2.0 WITH LLVM-exception (`LICENSE`).
- **Code samples,** those inside the Markdown files included: MIT-0 (`LICENSE-MIT-0`), with no conditions, not even credit.
- **The text of the Markdown files,** apart from their code samples: CC BY 4.0 (`LICENSE-CC-BY-4.0`).
- **Code taken from Go keeps Go's BSD licence and notice beside it,** since Friend forks Go's compiler and translates its
  library (D2, D26).

The README says which is which, and `REUSE.toml` maps each file to its licence.

**Weighed.**
- No licence. The repository is public now, but nobody else could legally use or copy any of it.
- The cost: what people already have under a licence can't be taken back.

**Why this won.** It's the family's own set, and it lets a company build on Friend.

**Tankun's words.** Asked "Give Friend the same three?", the owner chose: "Y"
