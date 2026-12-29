# Synthesis: tokei research for blood-count

This note combines the two research passes:

- [Haiku report](haiku-tokei.md): architecture, language tables, walking, CLI, comparison with other counters, and tested tokei 15.0.0 fixtures.
- [Luna report](luna-tokei.md): independent check of line classification, fast paths, ignore/explicit-path behavior, and what to copy versus improve.

Both passes treated tokei as a behavioral reference, not an oracle. Counts below are physical lines. A mixed code-and-comment line is one code line.

## What both passes agree on

Tokei is a data-driven byte scanner. Languages live in `languages.json`. Detection order is filename, then suffix, then extension, then shebang. The scanner has three modes: plain, string, and block comment. Nested comments are enabled only for languages that opt in. Walking uses the `ignore` crate: hidden files are skipped, `.gitignore` / `.ignore` / `.tokeignore` apply, and `--hidden` / `--no-ignore` / `--exclude` change that.

The useful output shape is a table of Language, Files, Lines, Code, Comments, and Blanks, plus optional per-file rows and JSON. Speed comes from parallel walking and counting, whole-file reads, and a cheap path for lines that contain no state-changing markers.

A first implementation should get walking, language detection, and the line state machine right before embedded languages, notebooks, complexity, or COCOMO.

## Where the passes differ or one filled a gap

| Topic | Haiku | Luna | Synthesis |
|---|---|---|---|
| `--require-git` | Cited the `ignore` crate's `require_git` behavior | Tested `tokei --require-git` and got "unexpected argument" | Tokei has no such CLI flag. Gitignore still waits for a repository through walker defaults. |
| Explicit file arguments | Not tested as a bypass | Hidden and ignored files counted when passed explicitly | Count explicit file roots even if a directory walk would skip them. |
| `*/` followed by code | C fixture: both lines counted as comments | Rust fixture: same heuristic | Tokei can keep a line that started in a block comment as a comment even after `*/` and later code. Document the local policy. |
| Unterminated strings | Recommended resetting single-line strings at newline | Said continuation must be language-specific | Persist state only for multiline/raw strings. C-like `"..."` ends at newline. |
| Character literals | C `'\"'` opened a string and swallowed later comments | C/Rust tables omit `'...'`; Rust `'/ '` still counted as code | Model char literals separately from strings. Rust lifetimes are not char literals. |
| Go backticks | Tested: `//` inside backticks counted as a comment | Same table gap | Treat Go `` `...` `` as a multiline raw string. |
| CSS `//` | Noted tokei lists `//` as a CSS line comment | Same | Do not copy that table entry. Standard CSS comments are `/* */`. |
| Other counters | Compared cloc, scc, gocloc, loc, polyglot, sloc; included GitHub activity | Compared cloc, scc, loc, gocloc from docs only; no live benchmark | Use scc as the accuracy/features contrast, cloc as the reference implementation, loc/gocloc as faster cousins. Do not treat 2019 speed claims as current. |
| Binary files | Tested: tokei counted a NUL-containing file as text | Source path showed no NUL heuristic | Skip binaries with a NUL check. Tokei does not. |

Haiku's C fixture for a blank line inside a string assumed the string continued across the newline. That matches tokei, and it is the wrong model for C. Luna's language-specific newline rule is the one to keep.

## What a LOC counter typically misses

These gaps showed up in both reports or in one pass and were confirmed by the other:

- Nested versus non-nested block comments
- Raw and verbatim strings, including Rust `r#"..."#`, C++ `R"(...)"`, and Go backticks
- Char literals versus apostrophes and Rust lifetimes
- Heredocs, JS regex literals, and template interpolation
- Embedded languages: Markdown fences, HTML `<script>`/`<style>`, notebooks
- Generated, minified, vendored, and lock files
- Encoding, BOM, CRLF, and a final line with no newline
- Binary files
- Extension collisions such as `.h` and `.m`
- Whether `.gitignore` applies outside a git repository

Tokei covers many of these with tables and heuristics. It still misses Go backticks, C char literals, binary detection, and some `*/ code` lines. scc adds binary, minified, generated, lockfile, complexity, and duplicate metrics. cloc is broader and slower. Polyglot is stale and skips `.gitignore`.

## Policy chosen for blood-count

The implementation follows the synthesis above:

- Physical lines; code plus comment counts as code
- Blank lines inside block comments count as comments
- Blank lines inside multiline strings count as code
- Single-line strings and C char literals end at newline
- `*/` followed by code counts as code
- Nested comments only where the language allows them
- Raw strings for Rust, Blood, Go, and C++
- JSON non-blank lines are code; Markdown non-blank lines are comments
- Hidden files skipped unless `--hidden` or passed explicitly
- `.gitignore` / `.ignore` honored by the walker
- NUL in the first 8 KiB skips the file

Still out of scope: embedded child languages, notebooks, heredocs, JS regex literals, complexity, and lockfile special cases.

## Sources

Primary sources are listed in the [Haiku report](haiku-tokei.md) and [Luna report](luna-tokei.md). The main upstream references are [tokei](https://github.com/XAMPPRocky/tokei), [languages.json](https://github.com/XAMPPRocky/tokei/blob/master/languages.json), [syntax.rs](https://github.com/XAMPPRocky/tokei/blob/master/src/language/syntax.rs), [cloc](https://github.com/AlDanial/cloc), [scc](https://github.com/boyter/scc), [loc](https://github.com/cgag/loc), and [gocloc](https://github.com/hhatto/gocloc).
