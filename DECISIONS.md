# Friend's decisions

Each decision as Tankun made it, newest last, with their words. Friend is the successor to Flint, which was abandoned on
2026-12-21. Nothing from Flint counts as decided here until Tankun confirms it.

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
