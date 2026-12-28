# eider-profiler

**Shows where an [Eider](https://github.com/eider-lang/eider-lang) program spends its time and memory: reports, flame graphs and
comparisons, for command-line programs and running services.**

[Get started](#get-started) · [Reference](docs/reference.md) · [How it works](docs/profiler.md) · [A sample report](docs/sample-kvstore-report.txt)

> [!WARNING]
> **Alpha.** The reports and options change with Eider's minor versions: a profiler goes with the toolchain of the same MAJOR.MINOR. There
> are no binaries to download yet, so you build it from source. Recording slows a program down, and how much depends on what you record:
> see [Limits](#limits).

- **Time and memory in one file.** CPU samples, allocations, lock and channel waits, spawns, and what was never freed, with Eider names
  and source positions.
- **The hidden copies.** A shared list or string is copied when one holder changes it. The report counts those copies and says where.
- **Flame graphs you can send.** One HTML file with zoom and search, which loads nothing from the network.
- **For running services.** Take a profile from a live process with a signal or over HTTP, and split it by route.
- **A check for CI.** `diff --check` fails when a program allocates or copies more than before. Those counts don't depend on the machine's
  speed.
- **Works with other tools.** `folded` writes the stacks that flamegraph.pl, speedscope and inferno read, and `--json` gives the numbers.

## Get started

You need [Eider](https://github.com/eider-lang/eider-lang#get-started) 0.11 and clang 17 or newer.

```sh
git clone https://github.com/eider-lang/eider-profiler.git
cd eider-profiler
sh scripts/build.sh          # target/bin/eider-profiler and target/bin/eider-loadgen
export PATH="$PWD/target/bin:$PATH"
```

Build a program with `--profile` and run it. It writes `eider.prof` when it ends:

```sh
eider build prog.ei --profile -o prog
./prog
eider-profiler report eider.prof                # tables
eider-profiler flame eider.prof -o flame.html   # an interactive flame graph
```

## Examples

### Which function is slow?

`hot` does five times the work of `warm`:

```rust
fn hot(n: i64) -> i64 {
    let mut s: i64 = 0
    for i in 0..n { s = (s + i * i) % 1000003 }
    s
}

fn warm(n: i64) -> i64 {
    let mut s: i64 = 0
    for i in 0..n { s = (s + i) % 999983 }
    s
}

fn main() uses io {
    print(hot(150000000) + warm(30000000))
}
```

The report begins with the functions that took the time (`--top 3` keeps the tables short):

```text
Top functions by self time (cpu samples)
----------------------------------------
 self%      self   total%     total  function  file
 80.0%  363.6 ms    80.0%  363.6 ms  hot       prog.ei
 20.0%   90.9 ms    20.0%   90.9 ms  warm      prog.ei
  0.0%      0 ns   100.0%  454.5 ms  main      prog.ei
```

### Did a change make it allocate more?

Record the program before and after the change, and compare. The exit code is 1 when a count grew:

```sh
EIDER_PROF=before.prof ./prog
# change the program and build it again
EIDER_PROF=after.prof ./prog
eider-profiler diff before.prof after.prof --check
```

### What is a service doing right now?

```sh
kill -USR2 <pid>             # writes the profile so far, and the service goes on
eider-profiler report eider.prof --by route
```

Routes, profiles over HTTP and a load generator are in [Profiling a service](docs/reference.md#profiling-a-service).

## Commands

| Command | What it does |
|---|---|
| `report` | tables: functions, hot lines, allocations, copies, waits, leaks |
| `flame` | a flame graph as one HTML file |
| `folded` | folded stacks for other tools |
| `diff` | two profiles side by side; `--check` for CI |
| `record` | builds a program with `--profile`, runs it and writes the profile. Set `EIDERC` to the toolchain's `bin/eiderc` if `eiderc` is not on your `PATH` |

All options, and how to read each table, are in [docs/reference.md](docs/reference.md).

## Limits

- **Recording costs time.** With `--profile=cpu` a key-value service under load lost 3.6% of its throughput, and the compiler, the worst
  case, ran 44% longer. With everything on it was 37% and 72%. Leave `cpu` on in a service, and turn `mem` on to investigate.
- **Small functions can be missing.** Straight-line functions that call nothing count for their caller, as if inlined.
- **Leaks are shown only after a normal end of `main`.** In a snapshot of a running program the same table is the live heap.
- **A wrong warning.** This release prints that it "goes with Eider 0.2.x" when it reads a profile. The reports are not affected.

## Development

```sh
sh tests/run.sh     # build, then profile real programs and check what the reports say
```

The files, the toolchain and the dependencies are in [docs/development.md](docs/development.md), the design and the file format in
[docs/profiler.md](docs/profiler.md).

## License

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).
