# A short history of Wetware

[Start with the current runtime](https://github.com/wetware/ww) for installation, examples and development. The repositories below preserve earlier designs and experiments.

## Programming a cluster

In April 2020, [the first Wetware command](https://github.com/wetware/pkg/commit/3434bc27) started a host. By September the [original Go implementation](https://github.com/wetware/pkg) had an interactive shell and an [Anchor interface](https://github.com/wetware/pkg/commit/d9bec952) that described several ways to start a process. The [original README](https://github.com/wetware/pkg/blob/58c07a05/README.md) explains the influence of Lisp and UNIX.

How do the machines find one another? [CASM](https://github.com/wetware/casm) explored gossip, peer exchange and multicast surveys. [Matrix](https://github.com/wetware/matrix) made it possible to simulate libp2p networks in one process. [Lab](https://github.com/wetware/lab) tracked convergence and [visualized partitions](https://github.com/wetware/lab/commit/4ae50c9d). In 2023 the Go runtime brought CASM’s [bootstrap](https://github.com/wetware/pkg/commit/320406bc) and [cluster](https://github.com/wetware/pkg/commit/3bee8e1e) packages back into the same repository.

## Choosing an execution model

Wetware [added a WebAssembly executor](https://github.com/wetware/pkg/commit/18ae8351) in 2022. Two implementations followed in 2024. The [second Go runtime](https://github.com/wetware/go) used wazero. The [Rust runtime](https://github.com/wetware/ww) experimented with [loading WebAssembly from IPFS](https://github.com/wetware/ww/commit/8468e0fd) and later [adopted asynchronous WASI components](https://github.com/wetware/ww/pull/17). Development continues in Rust.

In 2025, the [Flashbots demo](https://github.com/wetware/fbx-demo) gave a WebAssembly reply bot a TikTok capability. The [runtime branch for that demonstration](https://github.com/wetware/pkg/tree/fbx-demo) built on [work preserved from Mikel Solabarrieta’s master’s thesis](https://github.com/wetware/pkg/pull/166).

## Research prototypes

| Repository | What the experiment covered |
| --- | --- |
| [Soma](https://github.com/wetware/soma) | An actor model for stateful WebAssembly processes. The repository preserves the initial design and schema build. |
| [wasm-capnp-async](https://github.com/wetware/wasm-capnp-async) | Concurrent Cap’n Proto calls over a guest’s standard input and output, tested with multiple echo services. |
| [Membrane](https://github.com/wetware/membrane) | A separate experiment in revoking capabilities as blockchain state changes, related to [Stem](https://github.com/wetware/stem). |
| [Original website](https://github.com/wetware/wetware.github.io) | The 2022 site build. Today’s documentation lives at [docs.wetware.run](https://docs.wetware.run/). |

## Languages on Wetware

The first runtime [expanded macros in 2020](https://github.com/wetware/pkg/commit/98e4b545). In 2026, [Glia’s embedded evaluator](https://github.com/wetware/ww/commit/ac078007) explored the same idea. We [retired that implementation](https://github.com/wetware/ww/commit/c79466b0). The [current Glia design](https://github.com/wetware/ww/tree/master/doc/glia) targets WebAssembly and [runs compiler tools in ordinary Cells](https://github.com/wetware/ww/pull/1002).
