# aoc

[Advent of Code](https://adventofcode.com) in [mach](https://machlang.org).

One binary fetches inputs, runs solutions and submits answers. Inputs and
accepted answers are kept locally and never committed.

## Requirements

- mach 7
- a system CA bundle at `/etc/ssl/certs/ca-certificates.crt`, or `$SSL_CERT_FILE`
- an Advent of Code session cookie

Clone with submodules, since dependencies live under `dep/`:

```sh
git clone --recurse-submodules <url>
```

## Session

The session cookie is read from `$AOC_SESSION`, else from
`~/.config/aoc/session`. Copy the `session` cookie from a logged in browser.

## Usage

```sh
mach build .
./out/linux-x86_64/debug/bin/aoc <command> [options]
```

| command  | does                                                    |
|----------|---------------------------------------------------------|
| `fetch`  | download missing inputs for the matching days           |
| `run`    | solve the matching days on their saved inputs           |
| `submit` | send one part's answer, never resending an accepted one |

`-y/--year` and `-d/--day` filter the days, and every registered day matches
when they are absent. `submit` needs `--year`, `--day` and `--part`.

```sh
aoc fetch -y 2026 -d 3
aoc run -y 2026 -d 3
aoc submit -y 2026 -d 3 -p 1
```

Tests run every day's examples:

```sh
mach test .
```

## Layout

| path                   | holds                                                  |
|------------------------|--------------------------------------------------------|
| `src/bin/main.mach`    | entry point and the table of registered days           |
| `src/cli.mach`         | command line parsing and help                          |
| `src/client.mach`      | input download and answer submission over https        |
| `src/store.mach`       | saved inputs, accepted answers and the session cookie  |
| `src/registrar.mach`   | the solver contract and day filters                    |
| `src/util.mach`        | parsing helpers for lines, fields, integers and grids  |
| `src/y<year>/d<NN>.mach` | one day's solution and its example tests             |
| `input/<year>/`        | `dNN.txt` inputs and `dNN.partN` accepted answers (ignored) |

## Adding a day

1. Create `src/y<year>/d<NN>.mach` exposing `part1` and `part2`, each
   `fun(input: View) Answer`. Return `Answer.none{}` until a part is solved.
2. Import it in `src/bin/main.mach` and add a `Day{...}` row to `DAYS`.
3. Add the puzzle's examples as tests in the day's file.
4. `aoc fetch`, then `aoc run` and `aoc submit` as it comes together.
