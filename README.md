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
| `--lang-file` | Load language definitions from a JSON file (repeatable) |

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

<!-- built-in language names from Registry.builtin in lang.blood -->

Blood, C, C Header, C++, C++ Header, C#, Objective-C, Rust, Go, Python, JavaScript, TypeScript, Java, Kotlin, Swift, Ruby, PHP, Shell, HTML, CSS, JSON, YAML, TOML, Markdown, XML, SQL, Makefile, Dockerfile, CMake, Lua, Perl, Haskell, Scala, Dart, Zig, Elixir, R, Julia, Vim script, Protobuf, Nix, PowerShell, Lisp, Clojure, OCaml, Vue.

Unknown extensions are skipped. Extensionless files are identified by filename, then shebang.

## Adding languages

<!-- language file fields from LangEntry in langfile.blood; load order from load_registry -->

Languages beyond the built-in ones come from JSON files. `blc` reads, in this order:

1. `blc/languages.json` in your configuration directory (`$XDG_CONFIG_HOME`, or `~/.config`), if it exists
2. each `--lang-file PATH`, in the order given

```json
{
  "languages": {
    "Gleam": {
      "line_comment": ["//"],
      "quotes": [["\"", "\""]],
      "extensions": ["gleam"]
    },
    "C++ Header": {
      "extensions": ["h"]
    }
  }
}
```

The format is the one tokei uses in its [languages.json](https://github.com/XAMPPRocky/tokei/blob/master/languages.json), so an entry copied from there loads as it is.

| Field | Meaning |
| --- | --- |
| `name` | Display name. Defaults to the entry's key |
| `extensions`, `filenames` | File extensions and whole file names, matched without regard to case |
| `env`, `shebangs` | Shebang programs: `"python"`, or a full line such as `"#!/bin/awk -f"` |
| `line_comment` | Markers that start a comment running to the end of the line |
| `multi_line_comments` | `[start, end]` pairs of block comments |
| `nested` | `true` if every block comment nests |
| `nested_comments` | `[start, end]` pairs of block comments that nest |
| `quotes` | `[start, end]` pairs of strings with backslash escapes that end at the newline |
| `doc_quotes` | Strings with backslash escapes that span lines |
| `verbatim_quotes` | Strings without escapes that span lines |
| `blank` | `true` if every non-blank line is code |
| `literate` | `true` if every non-blank line is a comment |
| `rust_raw_strings`, `cpp_raw_strings`, `rust_char_literals` | `true` to recognize `r#"..."#`, `R"x(...)x"`, and `'a'` next to lifetimes |

A language is known by its name. An entry named like a language `blc` already has changes that language:

- Its extensions, filenames and shebang programs are added. The language keeps the ones it had.
- If the entry has any syntax field, they replace the language's whole syntax. With none, the syntax stays.

When two languages claim the same extension, filename or shebang program, the later one wins. The second entry above moves `.h` files from C Header to C++ Header.

`blc --languages` shows the file a language was added or changed by. A file that cannot be read or has a mistake in it, such as an unknown field, stops `blc` with exit status 2.

Three things differ from tokei:

- `quotes` strings end at the newline, as in the counting rules above. Use `doc_quotes` for strings that span lines.
- A `shebangs` line matches by its program name, so `#!/bin/awk -f` also matches `/usr/bin/awk`.
- `important_syntax`, `kind`, `mime` and `path_suffixes` are read and ignored.

tokei writes `\"` and `\\` inside its delimiters for a quote and a backslash. `blc` reads both forms the same way, so a delimiter cannot contain a literal `\"` or `\\`.

## Research

<!-- research notes listed in docs/research/README.md -->

The counting rules above come from the tokei investigation in [docs/research](docs/research/README.md).

## Performance

<!-- measurements from docs/research/performance.md -->

On an Apple M3 with a warm cache, the release `blc` binary was 1.10 MiB and tokei 15.0.0 was 4.75 MiB. Median wall time on a 4000-file synthetic tree was 31.11 ms for `blc` and 37.09 ms for tokei. Method, other corpora, and caveats are in [docs/research/performance.md](docs/research/performance.md).
