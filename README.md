# aoc

My [Advent of Code](https://adventofcode.com) in [mach](https://machlang.org).

This repo is mostly meant for me, but you're welcome to poke around.
If you want to run any of these yourself, see below.

There is infrastructure in here built for pulling input and submitting answers using session tokens, so unless you want to copy my homework, I suggest leaving that part of the binary untouched :)


## Requirements

- A mach compiler.

Dependencies are pinned in `mach.toml`. Fetch them into `dep/` once after cloning:

```sh
mach dep pull .
```


## Usage

To check against the examples for each day, use `mach test .`.

For everything else:

```sh
mach build .
mach run . -- <command> [options]
```

| command  | does                                                               |
| -------- | ------------------------------------------------------------------ |
| `fetch`  | download missing inputs for the matching days                      |
| `run`    | solve, check and time the matching days on their saved inputs      |
| `submit` | send one part of the human answer, never resending an accepted one |

`-y/--year`, `-d/--day` and `-a/--author` (`human` or `ai`) filter the days,
and every registered day matches when they are absent. `submit` needs
`--year`, `--day` and `--part`.

Examples:
```sh
aoc fetch -y 2026 -d 3
aoc run -y 2026 -d 3
aoc run -a human
aoc submit -y 2026 -d 3 -p 1
```

`run` prints a block per puzzle with a row per part and author: the answer,
whether it matches the answer the site accepted (`right`, `wrong`, or `-`
until one is saved), how long the part took on the monotonic clock, and for
the AI rows how many times faster or slower than the human they ran:

```
2026 day 3
  part 1  human  380               right    2.72ms
          ai     380               right    88.0us  30.9x faster
  part 2  human  1980              right    77.5ms
          ai     1980              right    1.34ms  57.7x faster
```


## Session

If you want to pull or submit input, you will need:
- a system CA bundle at `/etc/ssl/certs/ca-certificates.crt`, or `$SSL_CERT_FILE`
- an Advent of Code session cookie

The session cookie is read from `$AOC_SESSION`, else from
`~/.config/aoc/session`. Copy the `session` cookie from a logged in browser.


## Claude is playing along for fun

Every puzzle can have a second, AI-written solution in `src/y<year>/d<NN>ai.mach`,
registered as its own `Day` with `author: Author.ai{}`. It is written only
after the human solution is in, aims for the fastest possible answer, and
shows up beside the human one in `run`. `submit` only ever sends the human
answer.

I did this for funzies to see how badly claude can beat my ass (it's bad).


## Layout

| path                       | holds                                                       |
| -------------------------- | ----------------------------------------------------------- |
| `src/bin/main.mach`        | entry point and the table of registered days                |
| `src/cli.mach`             | command line parsing and help                               |
| `src/client.mach`          | input download and answer submission over https             |
| `src/store.mach`           | saved inputs, accepted answers and the session cookie       |
| `src/registrar.mach`       | the solver contract and day filters                         |
| `src/util.mach`            | parsing helpers for lines, fields, integers and grids       |
| `src/y<year>/d<NN>.mach`   | one day's solution and its example tests                    |
| `src/y<year>/d<NN>ai.mach` | the same day solved by AI, playing along                    |
| `input/<year>/`            | `dNN.txt` inputs and `dNN.partN` accepted answers (ignored) |


## Adding a day

1. Create `src/y<year>/d<NN>.mach` exposing `part1` and `part2`, each
   `fun(input: View) Answer`. Return `Answer.none{}` until a part is solved.
2. Import it in `src/bin/main.mach` and add a `Day{...}` row to `DAYS`.
   `author` defaults to human.
3. Add the puzzle's examples as tests in the day's file.
4. `aoc fetch`, then `aoc run` and `aoc submit` as it comes together.
