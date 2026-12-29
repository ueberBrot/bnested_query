# Working on bnested_query

This is a Blood package (`package.blood` and `.blood` files). Read `.agents/skills/blood/SKILL.md` before you change Blood code. `blood guide list` shows the topics of the built-in guide.

Before you finish, run:

```sh
blood check --all-errors
blood lint
blood test
```

A Stop hook runs the same commands when `.blood` files have uncommitted changes. Blood 0.0.26 has no formatter, so match the code around your change.

- Do not commit symlinks. Blood refuses to install a package from a Git repository that contains one. That is why `CLAUDE.md` and `.claude/skills/blood/SKILL.md` are small files that point to the real ones.
- Write examples as tests in `examples/*_tests.blood`, each with its own namespace. A `main` that prints needs the `Stdio` capability, and then everyone who installs the library must grant it.
- The input is untrusted. Fail on a query that breaks a rule, and do not drop or guess data unless an option asks for it. Do not allocate by an array index from the query.
- Do not use `Map` or `Set` for names from the query in `bnested_query.blood`. Their hash has no secret key, so chosen names can make them slow. `BTreeMap` stays fast.
- `bnested_query_property_tests.blood` compares the library with slow models that are written from the docs. If you change a rule, change its model too, and make sure that the `draw_` functions generate input for it.
- If you change the behavior, update the doc comments and the README. The README contains a copy of `examples/basic_tests.blood`.
- If you change `toolchain` in `package.blood`, run `blood pkg update` and add the new checksums to `.github/blood-checksums.txt`.
- After a change in `.github/`, run `actionlint` and `zizmor .github`.
- Do not push, tag or publish without approval from the maintainer.
