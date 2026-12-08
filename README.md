# play-js-mirror-nightly
A nightly mirror of jpd002/Play- JavaScript Version

## Pinned official browser build

This repository includes the official browser assets fetched on 2026-12-08.
Both files reported `Last-Modified: Mon, 07 Dec 2026 15:06:59 GMT`.
The package version identifies that build date; it is not an upstream release tag.
The official site reports `0.77-20-gc15873b5`. The
[upstream browser deployment](https://github.com/jpd002/Play-/actions/runs/47848741555)
records a successful production deployment from that commit.

| File | Official source | SHA-256 |
| --- | --- | --- |
| `dist/Play.js` | <https://playjs.purei.org/Play.js> | `ff2b26ab864d39a6da817b6815614fdd84b98fe3948e8a6272fca4d43b6954b3` |
| `dist/Play.wasm` | <https://playjs.purei.org/Play.wasm> | `1261215ca7eb593d18a2a73516cb5d5a864d137700f3ca1329bb3ac1e322d0a7` |

The JS and WASM are unmodified upstream bytes. `dist/sri.json` records their
SHA-256 Subresource Integrity values. The upstream BSD-2-Clause license is
included as `License.txt`, copied from
[`jpd002/Play-@c15873b5`](https://github.com/jpd002/Play-/blob/c15873b58aeaa6ae6dd0e2886b6d4804afa9c76d/License.txt).

This Emscripten build uses `Play.js` itself as a module worker; it does not need
`Play.worker.js`. Set `mainScriptUrlOrBlob` to the entry script URL when creating
the module, and use a cross-origin-isolated document for shared WASM memory.

To install an immutable snapshot without depending on npm publication, use
`pnpm add play-js-mirror-nightly@https://codeload.github.com/rwv/play-js-mirror-nightly/tar.gz/<commit-sha>`.

The scheduled npm mirror is currently disabled for inactivity; this snapshot
does not re-enable publication or change its workflow.
