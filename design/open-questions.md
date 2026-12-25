# Friend's open questions

Where the design stopped on 2026-12-23, when Tankun went back to Wax, now named Lohk. Each was proposed by the design session, and none of
them is decided.

- **`a as b` where a part is taken out,** as `case some{value as enemy}` and `case hurt{amount as damage}`, with Wax D248's
  rule for names. Friend already uses `as` in `labels {amount as by}` (D20) and `read scores as s` (D5). Asked last.
- **Characters and text's length.** `Char.egc` and `Char.ucp`, always saying which, written `'a'` (allowed by D31; D29 says
  text has only `" "`). A text's length says what it counts: `family'len.bytes`, which it already has, and `family |> len.egc`
  or `len.ucp`, which are worked out. `'` reads something a value already has, and `|>` does work on it.
- **Two texts that look the same and aren't equal,** as the two ways to store "café", which matters for usernames.
- **`import name` and `name::thing`** (Flint D12), and which modules `std` has (D26 lists what a server needs).
- **Comparisons:** `eq`, `not_eq`, `at_least` and `at_most`, as in Wax (D32 leaves `!=` and `>=` allowed and not taken).
- **Two `shared` values that hold each other,** which would never be freed (D25), and two goroutines waiting for each other
  (D5).
- **Turning one type into another with `as`,** leaving a loop early, `ignore`, `crash` and handlers, starting a goroutine and
  how they send values to each other, modules and what's public, generics and requirements, required indentation, and raw memory
  (D25).
