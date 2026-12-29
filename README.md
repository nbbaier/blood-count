# blood-count

A fast lines-of-code counter written in Blood, modeled on [tokei](https://github.com/XAMPPRocky/tokei).

The project is named `blood-count`; the command-line binary is `blc`.

It walks a tree, detects languages, and classifies each physical line as code, comment, or blank.

## Build

<!-- build command matching package.blood entry blood_count.main -->

```sh
blood build -o ./blc
```

## Usage

<!-- CLI flags from the Args command in main.blood -->

```sh
./blc
./blc src --files
./blc -o json -s code
./blc --languages
```

| Flag | Meaning |
| --- | --- |
| `-f`, `--files` | Print per-file statistics |
| `-o`, `--output` | `table` (default) or `json` |
| `-s`, `--sort` | `name` (default), `files`, `lines`, `blanks`, `code`, `comments` |
| `-e`, `--exclude` | Ignore paths matching a glob |
| `--hidden` | Count hidden files and directories |
| `--no-ignore` | Do not respect ignore files |
| `-l`, `--languages` | Print supported languages |

By default the walker skips hidden files, follows `.gitignore` inside a git repository, and reads `.ignore`. Files with a NUL byte in the first 8 KiB are skipped.

## Counting rules

- A line with any code is counted as code, even if it also has a comment.
- Blank lines inside block comments count as comments.
- Blank lines inside multiline strings count as code.
- Single-line strings and C char literals end at newline, so a stray quote does not swallow later comments.
- Nested block comments are recognized for languages that allow them, including Rust.
- Raw strings are recognized for Rust, Blood, Go, and C++.
- Explicit file arguments are counted even when the file is hidden or ignored.
- CRLF, a UTF-8 BOM, and a final line without a newline are handled.

## Languages

<!-- language display names from LangId.name in lang.blood -->

Blood, C, C Header, C++, C++ Header, C#, Objective-C, Rust, Go, Python, JavaScript, TypeScript, Java, Kotlin, Swift, Ruby, PHP, Shell, HTML, CSS, JSON, YAML, TOML, Markdown, XML, SQL, Makefile, Dockerfile, CMake, Lua, Perl, Haskell, Scala, Dart, Zig, Elixir, R, Julia, Vim script, Protobuf, Nix, PowerShell, Lisp, Clojure, OCaml, Vue.

Unknown extensions are skipped. Extensionless files are identified by filename, then shebang.

## Research

<!-- research notes listed in docs/research/README.md -->

The counting rules above come from the tokei investigation in [docs/research](docs/research/README.md).

## Performance

<!-- measurements from docs/research/performance.md -->

On an Apple M3 with a warm cache, the release `blc` binary was 1.10 MiB and tokei 15.0.0 was 4.75 MiB. Median wall time on a 4000-file synthetic tree was 31.11 ms for `blc` and 37.09 ms for tokei. Method, other corpora, and caveats are in [docs/research/performance.md](docs/research/performance.md).
