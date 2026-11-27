# wesley-brainfuck

A deliberately impractical external generator for [Wesley](https://github.com/flyingrobots/wesley). It lowers a GraphQL schema into Wesley's canonical IR, derives a short summary from that IR, compiles the summary into Brainfuck, runs the program in a bounded interpreter, and verifies exact provenance for the generator, its source and its output.

It exists to show that a generator outside the Wesley repository can be built on `wesley-core`'s public extension-generation API alone. Brainfuck was chosen because it is small enough to implement with no dependencies and exact enough that any drift in input or output shows up immediately.

## Run it

```sh
cargo run
```

```text
IR -> Brainfuck -> stdout
WESLEY LOWERED 2 TYPES AND 1 ROOT OPERATION. THE IR WAS BEAUTIFUL. THEN WE COMPILED IT TO BRAINFUCK. WHAT HAPPENED NEXT WAS NOT. OPERATIONS=QUERY.PONDER. SHAPE=sha256:4c9e4656fddb80f5bbebc39c4654b1ba73b91c820cd7f72ca0a048b8fd853c1b
brainfuck instructions: 17088
generation input: sha256:f9c2e9bac55593faea792bf49c3349a1fe243e3a583fe4dd13cacefba5019293
emitted program: sha256:5a895685bbf8fe174cbdf148b853fd615432fc0f795a9bb82d9bb216e6cbcfe9
provenance manifest: sha256:affb2c3be46c7ef17fe532dc50b81a86777353330514973b3869c66efd0f0b12
review authoritative: false
verified materials: 1 source / 1 output
```

To print the generated Brainfuck program itself, with nothing else on stdout:

```sh
cargo run -- --source
```

## What it checks

The tests cover deterministic replay, that a change to any semantic input changes the generation digest, that tampered provenance is rejected, and that malformed or input-reading Brainfuck programs are refused. Run them with `cargo test`.

## Wesley version

`wesley-core` is a git dependency pinned to a commit on Wesley's `main`, because the extension-generation API this uses changed after the last `wesley-core` release (flyingrobots/wesley#877). It will move to a crates.io version once a release includes that change.

## Origin

This started as a Cargo example inside Wesley, proposed in flyingrobots/wesley#741 for flyingrobots/wesley#740, and moved to its own repository instead of landing there.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
