---
project: jillclimb
stars: 917
description: |-
    Experimental JavaScript engine written in 100% safe Rust without external dependencies. Supports versioned state snapshots.
url: https://github.com/openai/jillclimb
---

# jillclimb: a JavaScript hillclimb

jillclimb is a Rust runtime designed to run untrusted JavaScript and WebAssembly
in your process.

## Project status

> [!WARNING]
> jillclimb is an experimental project that we're sharing early. While we've
> tested the code for security vulnerabilities, some issues may remain. We
> provide this repository "as is," without warranties of any kind, express or
> implied, including as to its correctness, security, or stability.
>
> Vulnerabilities affecting only jillclimb are not currently eligible for
> rewards under
> [OpenAI's Bug Bounty Program](https://bugcrowd.com/engagements/openai).

## Library features

You can embed [jillclimb for JavaScript](tests/suites/host/example.rs) and
[willclimb for WebAssembly](tests/suites/willclimb/example.rs) independently or
[call WebAssembly from JavaScript](extensions/wasm/lib.rs). The two interpreters
share these properties.

- The [build](build/toolchains/check_sysroot.bzl) enforces
  `#![forbid(unsafe_code)]`.
- The libraries use `#![no_std]` and depend only on `core` and first-party
  crates.
- [Build-time checks](build/panic_check/link.sh) verify that the optimized
  interpreters and their bridge link without a Rust panic handler.[^panic]
- The host supplies storage and controls access to I/O, clocks and randomness.
- The host can set separate budgets for execution fuel and live memory.
- Execution uses [`Send` futures](tests/suites/threads/test.rs) that can pause
  for I/O, fuel or memory and resume without replaying completed calls.
- Versioned snapshots of
  [JavaScript realms](tests/suites/snapshot_examples/round_trip.rs) and
  [WebAssembly stores](tests/suites/wasm_snapshot/test.rs) preserve runtime
  state and spent fuel. The host chooses the encoding.

[Try the browser demo](https://jillclimb.openai.chatgpt.site/)

[^panic]: The checks exempt only the two guards Rust generates against polling a
    future after it completes or panics.

## License

jillclimb is licensed under the [Apache License 2.0](LICENSE). See
[NOTICE](NOTICE) for the inventory of vendored code and data, their
attributions, and the license files in each `vendor/` directory.

