# eider-profiler: development

The files, the build and the dependencies. What the tool does is in the [README](../README.md), the design and the file format in
[profiler.md](profiler.md).

## Layout

| File | What |
|---|---|
| `main.ei` | the command line |
| `prof_model.ei` | the profile file (format version 1) read into memory; names, positions, labels |
| `prof_report.ei` | `report` (text and JSON) and `diff` |
| `prof_flame.ei` | `folded` and the flame graph page |
| `prof_text.ei` | tables, sizes, durations, percentages |
| `loadgen.ei` | eider-loadgen, an HTTP load generator on eider-http's client |
| `tests/run.sh` | profiles real programs and checks that the reports show their hot spots |
| `docs/profiler.md` | the design and the file format |

`scripts/build.sh` builds both binaries with the toolchain
[`eider`](https://github.com/eider-lang/eider-lang/blob/main/docs/site/tooling/eider.md) picks
(`scripts/env.sh`): `$EIDER_TOOLCHAIN` (an installed toolchain's directory, or an eider-lang
checkout for unreleased work: `EIDER_TOOLCHAIN=../eider-lang sh tests/run.sh`), else the
installed release for `eider.toml`'s `eider = "0.13"` (`eider toolchain show`). Install
`eider` and the latest toolchain with eider-lang's `install.sh --toolchain`; without either
it stops with exit 2 and says so, and also when the toolchain's MAJOR.MINOR is not this
tool's. eiderc and eider-pkg run through `eider`, or directly when it is not on the PATH.
`tests/run.sh` records with that toolchain's compiler (`EIDERC`).

The dependencies are [eider-json](https://github.com/eider-lang/eider-json) and
[eider-http](https://github.com/eider-lang/eider-http) 0.12.0, git packages. `scripts/build.sh`
fetches them offline through eider-pkg's `EIDER_PKG_OVERRIDE` (a local checkout standing in
for the repository): `$EIDER_JSON` / `$EIDER_HTTP`, else `../eider-json` and `../eider-http`,
else (json, when the toolchain is an eider-lang checkout) its pinned `.vendor/json`
(fetched and hash-checked by its `scripts/vendor.sh fetch json`). The kvstore load test of `tests/run.sh`
builds eider-rpc's examples/kvstore from its checkout (`$EIDER_RPC`, default `../eider-rpc`)
and is skipped without one.

## Tests

`sh tests/run.sh` builds and runs every test. `BLESS=1` rewrites the goldens of the fixture tests, `NOBUILD=1` uses the binaries as they
are, and `NOLOAD=1` skips the kvstore load test, which listens on a local port.
