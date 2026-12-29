# Performance and binary size versus tokei

This note records a local comparison of `blood-count` and tokei 15.0.0. It is a measurement on one machine, not a general ranking.

## Setup

| Item | Value |
| --- | --- |
| Date | 2026-12-28 |
| Machine | Apple M3, macOS 15.7.2, arm64 |
| `blood-count` | release build from this repo, `blood build -o ./blood_count` |
| tokei | Homebrew `tokei 15.0.0` at `/opt/homebrew/Cellar/tokei/15.0.0/bin/tokei` |
| Timing | wall clock, stdout discarded, `NO_COLOR=1` |
| Runs | 3 warmup pairs, then 11 timed pairs, interleaved |
| Cache | warm filesystem cache |

Corpora:

| Corpus | What it is | Counted files |
| --- | --- | --- |
| `blood-count` | this repository | `blood-count` 14, tokei 6 |
| `gent` | a local TypeScript project | both 57 files, 6111 lines |
| `synthetic-4000` | 4000 generated `.rs` / `.py` / `.c` / `.js` files, 80 lines each | both 4000 files, 377585 lines |

On `blood-count`, tokei skips Blood sources, so that corpus is a startup-heavy walk of a small tree, not an equal line count. On `gent` and the synthetic tree, both tools counted the same files and lines. `gent` differed by one line of code versus comments.

## Binary size

| Binary | Bytes | MiB |
| --- | --- | --- |
| `blood-count` | 1,149,176 | 1.10 |
| tokei 15.0.0 | 4,976,400 | 4.75 |

`blood-count` is about 23% of tokei's on-disk size. tokei includes a much larger language table and extra output formats.

## Wall time

Median of 11 timed runs, milliseconds:

| Corpus | `blood-count` | tokei | `blood-count` / tokei |
| --- | --- | --- | --- |
| `blood-count` | 3.07 | 4.85 | 0.63 |
| `gent` | 4.32 | 6.68 | 0.65 |
| `synthetic-4000` | 31.11 | 37.09 | 0.84 |

Full timing spread:

| Corpus | Tool | Min | Median | Mean | Max |
| --- | --- | --- | --- | --- | --- |
| `blood-count` | `blood-count` | 2.45 | 3.07 | 3.15 | 4.11 |
| `blood-count` | tokei | 4.34 | 4.85 | 4.93 | 5.58 |
| `gent` | `blood-count` | 3.56 | 4.32 | 5.03 | 7.97 |
| `gent` | tokei | 5.30 | 6.68 | 9.97 | 26.46 |
| `synthetic-4000` | `blood-count` | 29.08 | 31.11 | 31.16 | 33.49 |
| `synthetic-4000` | tokei | 36.37 | 37.09 | 37.87 | 41.55 |

On these warm-cache runs, `blood-count` finished sooner than tokei. The gap is largest on the small trees, where startup dominates, and smaller on the 4000-file synthetic tree.

## Caveats

- One machine, one OS, warm cache only.
- No cold-cache, memory, or large monorepo measurement.
- `blood-count` recognizes 46 languages. tokei recognizes hundreds.
- The tools do not implement identical counting rules, so equal totals are not guaranteed on every tree.
- These numbers can move with compiler version, CPU load, and corpus shape.
