# Package receipt: Dynamic Crosshair 0.1.0

| field | value |
|---|---|
| version | `0.1.0` |
| file | `dynamic_crosshair-0.1.0.hmod` |
| bytes | 29,341 |
| sha256 | `f8a81c05a2c973bfef2a2ec7108403071594aea7f9528d723d7f4179dffa7f04` |
| source | tag `v0.1.0`: the tree there is the source that produced the archive |
| game | 26.3 |
| horizon | `8c402229c92778294e2a729623355f8427372a3c` |
| horizon-mixins | `e59da9094f0c2fdda6c627fe9eff22dec6a906f0` |

## Verification

- Built with `cargo horizon-mod build` against the SDK of the pinned Horizon build, on Windows 11, 2026-12-16.
- `cargo horizon-mod check` on this file passes: native-mod, native-1, portable.
- The unit tests of the two game-independent modules, `rules` and `shapes`, pass (35 tests).
- In game: built in the Horizon Launcher on the 13 December Nightly and tried in singleplayer (the crosshair
  hiding and reappearing, the tool shape and its mark, the size slider). Changed since that build: the icon
  and the README.
