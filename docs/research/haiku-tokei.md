# tokei research report: primary sources for a tokei-style LOC counter

**Scope (Claude Haiku research pass).** This report records the findings from an earlier Claude Haiku research pass on tokei and other LOC counters. It was written from those findings and was not re-investigated. Sources are tokei's code at `master` (v15.0.0, released 2026-09-06), its `languages.json`, `CONTRIBUTING.md`, and `CHANGELOG.md`, plus crate docs and other counters' READMEs. Items marked **[tested]** were run against a local tokei 15.0.0 binary (`/opt/homebrew/bin/tokei`) on small fixtures in `/tmp`. Nothing in the repo was changed.

**Caveats.** tokei's GitHub Issues are disabled, so the bug list comes from the CHANGELOG and tests, not an issue tracker. `COMPARISON.md`, which tokei's README links to, returned 404 on both the current and old repos, so tokei's own comparison was not checked. `build.rs` was not read in full.

## 1. How tokei works

### Architecture
- Crate layout: `Cargo.toml` defines the `tokei` library, with the CLI behind a `cli` feature (default on) and `cbor`/`yaml` features for serialization ([Cargo.toml](https://github.com/XAMPPRocky/tokei/blob/master/Cargo.toml)). Dependencies include `ignore`, `rayon`, `crossbeam-channel`, `aho-corasick`, `grep-searcher`, `encoding_rs_io`, `dashmap`, and `regex`.
- Language registration is data-driven. `languages.json` (JSON5, 333 top-level entries; the README's "over 150" is stale) is read by `build.rs` (`tera`, `json5`) and rendered into Rust via `src/language/language_type.tera.rs`. The template generates the `LanguageType` enum and match arms for `from_path`, `from_file_extension`, `shebangs`, `important_syntax`, `is_literate`, `allows_nested`, and so on ([languages.json](https://github.com/XAMPPRocky/tokei/blob/master/languages.json), [template](https://github.com/XAMPPRocky/tokei/blob/master/src/language/language_type.tera.rs), [CONTRIBUTING](https://github.com/XAMPPRocky/tokei/blob/master/CONTRIBUTING.md)).

### Language registration and detection
Detection order (`LanguageType::from_path`):
1. Exact lowercase filename (`filenames`, e.g. `makefile`, `dockerfile`)
2. Filename suffix (`path_suffixes`)
3. Extension
4. Shebang (only if there is no extension)

Filenames override extensions ([CONTRIBUTING](https://github.com/XAMPPRocky/tokei/blob/master/CONTRIBUTING.md)). The shebang probe reads at most 128 bytes, takes the first line, and matches `shebangs` or `#!/usr/bin/env <name>` via `env` ([language_type.tera.rs](https://github.com/XAMPPRocky/tokei/blob/master/src/language/language_type.tera.rs)).

- **[tested]** `x.h` → `C Header` (separate from `C`). Extensionless `#!/usr/bin/env python3` → Python. `Makefile` → Makefile.

### Data structures ([stats.rs](https://github.com/XAMPPRocky/tokei/blob/master/src/stats.rs), [language/mod.rs](https://github.com/XAMPPRocky/tokei/blob/master/src/language/mod.rs))
- `CodeStats { blanks, code, comments, blobs: BTreeMap<LanguageType, CodeStats> }`. `blobs` holds embedded child languages (Markdown fences, HTML `<script>`, Rust doc comments).
- `Report { stats, name: PathBuf }`.
- `Language { blanks, code, comments, reports: Vec<Report>, children: BTreeMap<LanguageType, Vec<Report>>, inaccurate: bool }`. `inaccurate` is set when a file fails to read.
- `Languages` is a `BTreeMap<LanguageType, Language>`. Totals are computed after the walk by summing `reports`.
- `SharedMatchers` (compiled Aho-Corasick and delimiter lists) is cached per language in a static `DashMap`. Per-file `SyntaxCounter` state is `{ quote: Option<&str>, quote_is_verbatim, quote_is_doc_quote, stack: Vec<&str>, lf_embedded_language }` ([syntax.rs](https://github.com/XAMPPRocky/tokei/blob/master/src/language/syntax.rs)).

### Counting algorithm ([language_type.rs](https://github.com/XAMPPRocky/tokei/blob/master/src/language/language_type.rs), [syntax.rs](https://github.com/XAMPPRocky/tokei/blob/master/src/language/syntax.rs))
Three modes: plain, string (`quote` set), and comment (`stack` non-empty; the stack holds expected end delimiters).

1. **Read.** The whole file goes into a `Vec<u8>` through `DecodeReaderBytesBuilder` (BOM sniffing; no mmap). Lines are iterated with `grep_searcher::LineStep` on `\n`, and each line is trimmed (except Fortran, where the leading column matters).
2. **Fast prefix.** `important_syntax` is an Aho-Corasick DFA built from all quote starts, doc-quote starts, multi-line comment starts, nested comment starts, and explicit `important_syntax` entries. Line comments are *not* included. Everything before the first match is counted in parallel by `rayon` with a simple rule: blank → blank; starts with a line comment (or literate) → comment; otherwise code. The remainder is handled by the serial state machine, and the two run under `rayon::join`.
3. **Per-line, plain mode.**
   - Whitespace-only → blank.
   - No `important_syntax` match → comment if literate or starts with a line comment, else code.
4. **Byte scan within a line** (`perform_multi_line_analysis`). At each byte offset, in this order: end-of-quote or escape → end-of-comment (stack top) → context start (Markdown fence, Rust doc comment, HTML `script`/`style`/`template`, Lingua Franca block) → quote start (doc quotes, then verbatim, then normal) → block-comment start (nested only if `allows_nested` or the entry is in `nested_comments`) → line comment (plain mode only; it ends the line scan). Escapes skip 2 bytes for non-verbatim quotes.
5. **Line classification** (`line_is_comment`). A line is a comment if any of these hold: it was in a comment at line start (`started_in_comments`); it starts with a line comment; it starts and ends with a block-comment delimiter pair; or it starts with the stack-top end delimiter. A line with code plus a comment is counted as code. Doc quotes count as comments only when `treat_doc_strings_as_comments` is set. Literate languages count every non-blank line as a comment.
6. **Child languages.** Markdown fences are re-parsed as their info-string language; Rust `///`/`//!` blocks are re-parsed as Markdown; HTML `<script>` and `<style>` bodies are re-parsed as JS/CSS (or their `type`/`lang`); `.ipynb` is parsed as JSON, and each cell's `source` is re-parsed in the kernel language (fallback Python). Fence lines add 2 comments if balanced, else 1.

### File walking ([fs.rs](https://github.com/XAMPPRocky/tokei/blob/master/src/utils/fs.rs))
- The `ignore` crate's `WalkBuilder::build_parallel()` with `git_ignore`, `git_exclude`, `git_global`, `ignore` (for `.ignore`), and `parents` all enabled by default. A custom ignore file named `.tokeignore` is added. `hidden(true)` is the default, so dotfiles and dot-directories (including `.git`) are skipped.
- `--exclude` patterns are gitignore-style overrides (`!pattern`).
- **[tested]** `.gitignore` is honored only inside a git repository. Outside one, `ignored.c` was counted; after `git init`, it was excluded. `--hidden` includes dotfiles, and `--no-ignore` disables ignore files.
- **[tested]** No binary detection. A file with NUL bytes and invalid UTF-8 was counted as text (2 lines, 1 code, 1 comment).
- Encoding: `DecodeReaderBytesBuilder` defaults to BOM sniffing, which transcodes UTF-8/UTF-16 BOM files. With no BOM, bytes pass through unchanged, and the scanner works on bytes ([encoding_rs_io docs](https://docs.rs/encoding_rs_io/latest/encoding_rs_io/struct.DecodeReaderBytesBuilder.html)).

### Parallelism
- Walker: `build_parallel()` workers send file entries over a `crossbeam` unbounded channel.
- Classification: `rx.into_iter().par_bridge()` maps entries to `LanguageType::from_path`, then per-file `parse` runs in that parallel iterator.
- Merging: results go into one `parking_lot::Mutex<BTreeMap<...>>`, so merging is serialized. Per-language `total()` is parallel.
- Inside a file: the prefix fast path is parallel (`LineIter` with `par_bridge`), concurrent with the serial state machine (`rayon::join`).

### Performance
- Aho-Corasick DFA with leftmost-longest matching and prefilter for token scanning; its README says it uses SIMD ([aho-corasick](https://github.com/BurntSushi/aho-corasick)).
- Lazy static caches of per-language matchers and regexes (`once_cell`, `DashMap`).
- Per-line work skipped via the blank and prefix fast paths.
- Release profile: `lto = "thin"`, `panic = "abort"` ([Cargo.toml](https://github.com/XAMPPRocky/tokei/blob/master/Cargo.toml)).
- No mmap; each file is read fully into memory.
- Third-party timing (self-reported, 2019): loc's author measured 400k files at tokei 5.3 s, loc 1.09 s, cloc 1 min 50 s ([cgag/loc](https://github.com/cgag/loc/blob/master/README.md)). tokei's README gives no numbers, only "millions of lines in seconds" ([README](https://github.com/XAMPPRocky/tokei/blob/master/README.md)).

### CLI ([cli.rs](https://github.com/XAMPPRocky/tokei/blob/master/src/cli.rs), [README](https://github.com/XAMPPRocky/tokei/blob/master/README.md))
- Output: default table (Language / Files / Lines / Code / Comments / Blanks), with `|- Child` rows and `(Total)` rows for embedded languages. `-f/--files` for per-file rows.
- `-o/--output json|yaml|cbor`, gated by features. **[tested]** the installed build reports "compiled with serialization support: json, cbor, yaml". JSON shape: `{ "C": { blanks, code, comments, reports: [{ stats: {...}, name }], children: {...}, inaccurate }, "Total": {...} }`.
- `-s/--sort files|lines|blanks|code|comments`, `--rsort`, `-t/--types`, `-e/--exclude`, `-i/--input <file|stdin>` (merge saved runs), `--hidden`, `--no-ignore[-dot|-vcs|-parent]`, `-c/--columns`, `--compact`, `--num-format`, `--streaming simple|json`, `-l` (list languages), `-v` (log unknown extensions).
- `NO_COLOR` disables color.

### Language config fields ([CONTRIBUTING](https://github.com/XAMPPRocky/tokei/blob/master/CONTRIBUTING.md), [languages.json](https://github.com/XAMPPRocky/tokei/blob/master/languages.json))
`line_comment[]`, `multi_line_comments[[start,end]]`, `nested_comments`, `nested` (all block comments nest), `quotes[[start,end]]`, `verbatim_quotes`, `doc_quotes`, `literate`, `important_syntax`, `extensions`, `filenames`, `path_suffixes`, `shebangs`, `env`, `mime`, `kind` (html), `blank` (count blanks only, used for JSON), and `name` (display name).

Quote delimiters are stored double-escaped in the JSON (`"\\\""`), which the Tera/Rust codegen turns into a plain `"`. Use plain `"` in your own format.

### Tests
`tests/accuracy.rs` and `tests/data/*` ([tests](https://github.com/XAMPPRocky/tokei/tree/master/tests)). Each fixture's first line states the expected counts in the language's comment syntax, for example `//! 39 lines 32 code 2 comments 5 blanks` for Rust. The fixture must include every comment and quote variant ([CONTRIBUTING](https://github.com/XAMPPRocky/tokei/blob/master/CONTRIBUTING.md)).

### Known accuracy limits
From the CHANGELOG ([CHANGELOG.md](https://github.com/XAMPPRocky/tokei/blob/master/CHANGELOG.md)): nested comments added for Lisp, Haskell, Idris, Jai, Julia, Kotlin, Swift; CRLF/mixed line-ending fix in Markdown (#1219); `.tokeignore` and `--no-ignore` interactions fixed.

**[tested] tokei 15.0.0 behavior:**

| Fixture | Result | Interpretation |
|---|---|---|
| C: `char c = '"';` then two `//` lines, then `int x = 1;` | 4 code, 0 comments | A stray `"` in a char literal opens a string that is never closed; the state persists across newlines, so the following comments count as code. |
| C: `x = "a` / blank / `b"` / `// c` | 3 code, 1 comment | A blank line inside a string is counted as code. |
| Go: `` var s = ` `` / `// in raw` / `` ` `` | `// in raw` counted as a comment | Backtick raw strings are not defined for Go. |
| Rust: `r#"` / `// not a comment` / `"#;` | 3 code, 0 comments | Raw strings handled correctly. |
| C: `/* a` / `*/ int x = 1;` | 0 code, 2 comments | Code after a closing `*/` on the same line is counted as a comment. |
| C: `/* outer /* inner */ still */` | Not nested | Correct for C. |
| Python docstring with a blank line | Counted as code | Docstrings are code by default. |

Also, by reading the code (not tested): JavaScript has no regex-literal rule (a `"` or `` ` `` inside `/.../` will open a string), and Java has no text-block `"""` rule.

## 2. What naive and good LOC counters miss

- **Nesting:** only languages marked `nested` (Rust, Haskell, Swift, Kotlin, Lisp, etc.) nest block comments. C and Java do not, which is correct.
- **Raw and verbatim strings:** Rust `r#"..."#`, C++ `R"(...)"`, C# `@"..."`. tokei handles these per language. scc claims verbatim C# handling ([scc README](https://github.com/boyter/scc/blob/master/README.md)).
- **Heredocs:** not modeled by tokei (no heredoc field in Ruby or shell entries).
- **Regex vs comment:** JS/TS regex literals (`/"/`, `/*/`) are not modeled.
- **Template literals:** backtick strings are plain strings with no `${}` nesting.
- **JSX/TSX:** tokei uses JS/TS rules plus `<` contexts only for HTML.
- **Embedded languages:** HTML `<script>`/`<style>`, Vue, Svelte, Markdown fences, Rust doc comments, Jupyter, Lingua Franca.
- **Generated, vendored, minified, lockfiles:** tokei has no detection; it relies on ignore files. scc detects minified and generated files (`--min`, `-z`, average line length default 255 bytes), skips lockfiles by default (`package-lock.json`, `Cargo.lock`, `yarn.lock`, `pubspec.lock`, `Podfile.lock`, `pnpm-lock.yaml`), and can drop duplicates (`-d`) ([scc README](https://github.com/boyter/scc/blob/master/README.md)).
- **Encoding and BOM:** tokei handles UTF-8/UTF-16 BOMs via `encoding_rs_io`; invalid bytes are not rejected.
- **Binaries and notebooks:** no binary detection (tested). Notebooks are parsed as JSON with cell-level recursion.
- **Shebang:** `#!` lines are comments only if the language defines `#` as a line comment; the shebang only drives language detection.
- **Blank lines inside comments and strings:** tokei counts blank lines inside a block comment as comments, and inside a string as code (tested). scc counts blank lines inside block comments as comments, and cites C examples where other tools miscount ([scc README](https://github.com/boyter/scc/blob/master/README.md)).
- **Comment plus code on one line:** tokei counts it as code. Some tools count it as comment.
- **Extension collisions:** `.h` (C vs C++ vs Objective-C), `.m` (Objective-C vs MATLAB), `.v` (Verilog vs Coq). Polyglot's stated goal is "won't confuse Coq and Verilog" ([polyglot README](https://github.com/vmchale/polyglot/blob/master/README.md)).
- **Git semantics:** `.gitignore` is applied only in a git repo (tested). Submodules: not handled specially by tokei; it walks what's on disk.
- **Physical vs logical lines:** all counters count physical lines. Logical SLOC is not offered by tokei.
- **Files without extensions:** handled by filename, then shebang.

## 3. Comparison with other counters

Activity figures are GitHub API values as of 2026-12-28.

| Tool | Language / license | Activity | Accuracy approach | Extras | Ignore handling | Notable |
|---|---|---|---|---|---|---|
| **tokei** | Rust, MIT OR Apache-2.0 (Cargo.toml; GitHub reports NOASSERTION) | 15.3k stars; v15.0.0 2026-09-06; not archived; Issues disabled | Per-language delimiter tables + byte-level state machine with string/comment stack | JSON/YAML/CBOR, child-language breakdown, library crate | `.gitignore`, `.ignore`, `.tokeignore`, `--exclude`, hidden skipped | See section 1 |
| **cloc** ([AlDanial/cloc](https://github.com/AlDanial/cloc)) | Perl, GPL-2.0 | 23.7k stars; pushed 2026-12-22 | Regex-based language definitions (Regexp::Common); no full state machine | `--diff` (Algorithm::Diff), YAML/JSON/XML/CSV, user-defined language files | Own exclusions; VCS-aware via options | Reference implementation; loc author measured it as very slow (1 min 50 s on 400k files) |
| **scc** ([boyter/scc](https://github.com/boyter/scc)) | Go, MIT | 9.0k stars; pushed 2026-12-18 | Per-language state machine; verbatim strings; blank lines in comments are comments | COCOMO, LOCOMO (LLM cost estimate), complexity, unique LOC, minified/generated detection, duplicate removal, binary detection, CSV/SQL/JSON/HTML | `.gitignore`, `.ignore`, `--ignore-file`, `--count-ignore`, default lockfile excludes | Stated goal: "fastest code counter possible". Known weakness: D nested comments ([issue 27](https://github.com/boyter/scc/issues/27), per its README) |
| **gocloc** ([hhatto/gocloc](https://github.com/hhatto/gocloc)) | Go, MIT | 906 stars; pushed 2026-12-28 | cloc-compatible definitions | cloc-like output; `--exclude-dir`, timeouts | Own options | README warns of timeouts on huge vendored files |
| **loc** ([cgag/loc](https://github.com/cgag/loc)) | Rust, MIT | 2.5k stars; pushed 2026-12-26 | Rust port of cloc's rules | Table, JSON, CSV; `--files`, `--sort`, regex include/exclude | Own options | Author claims >100x cloc and 2–10x tokei (2019) and recommends scc for accuracy |
| **polyglot** (`poly`) ([vmchale/polyglot](https://github.com/vmchale/polyglot)) | ATS, BSD-3 | 255 stars; last push 2024-01-31 (stale) | Custom lexer; claims accuracy on Coq/Verilog | Pretty output | Does not read `.gitignore`; no regex exclusions | Does not count block comments; multiline string bug (cites tokei's comparison doc) |
| **sloc** ([flosse/sloc](https://github.com/flosse/sloc)) | CoffeeScript (Node) | Repo description: "simple tool to count SLOC" | Not investigated | — | — | Listed for completeness only |

Not researched: sloccount (cited by scc) and other counters.

## 4. Implementation notes

### Language model
Use a data table keyed by name, modeled on `languages.json`, with fields: `extensions`, `filenames` (lowercase, override extensions), `shebangs`, `line_comments`, `block_comments` as `[start,end]` pairs, `nested`, `strings` as `[open,close]` pairs (with escape rule), `verbatim_strings`, `doc_strings`, `literate`, and `embedded` rules (fence and tag contexts). Keep the table as data, not code, so adding a language is a JSON edit plus a fixture.

### State machine
- States: plain, string(end, escape, verbatim), comment(stack of end delimiters).
- Per line, first check whole-line blank in plain mode.
- Then byte-scan with a fixed priority: end-of-string or escape → end-of-comment (stack top) → string start → block-comment start (push; nested only if allowed) → line-comment start (plain mode only; stop scanning the line).
- Classify the line: comment if it started in a comment, or it starts with a line comment, or it is wholly a block comment; code if it contains any code token; otherwise blank (plain) or comment (in comment) or code (in string).
- Decide and document the policy for: blank inside a string (tokei: code), code plus comment (tokei: code), closing `*/` followed by code (tokei: comment). Pick the behavior you want, then test against tokei and cloc to see where you differ.
- Fix the known bugs rather than copying them: reset single-line string state at newline (an unterminated `"` should not persist), add char literals (`'x'`, `'"'`), Go backtick raw strings, Java text blocks, JS regex literals if feasible.

### MVP order
1. Walker with `.gitignore`/`.ignore`/hidden/exclude; language by filename → extension → shebang.
2. Line counting with line comments, non-nested block comments, and simple strings.
3. Table and JSON output, sort by column, per-file view.
4. Verbatim/raw strings, nested comments, doc strings, Markdown fences, HTML `script`/`style`.
5. Later: duplicate detection, minified/generated detection, COCOMO, complexity, YAML/CBOR, library API, `--input` merge.

### Performance design
- Walk in parallel (worker pool or `ignore` crate); use a bounded channel to a counting pool.
- Read whole file into a reusable buffer; scan bytes; avoid per-line allocation (slice indices, not `String`).
- Fast path: find the first token with memchr or Aho-Corasick over quote and block-comment starts; count the prefix with a simple per-line rule.
- Merge per-file stats through per-thread accumulators, then sum, to avoid a global lock.

### Default ignores
Hidden directories (including `.git`, `.hg`, `.svn`, `.jj`) by default, plus VCS ignore files. Optional defaults to offer, not force: `node_modules/`, `target/`, `dist/`, `build/`, `vendor/`, `*.min.js`, and lockfiles (scc's list). Skip binaries by extension and by NUL byte in the first 8 KB; tokei does not do this and counts such files as text.

### Testing
- Copy tokei's fixture convention: a header line with the expected `lines/code/comments/blanks` counts, using the language's comment syntax. Cover every delimiter variant and the edge cases in section 1.
- Differential testing: run your counter, tokei, and cloc on the same corpus and diff per file. Expect disagreements on the policy choices above; review each.
- Include the tested cases from section 1 as regression fixtures.

### Output format
- Table: Language, Files, Lines, Code, Comments, Blanks; child rows indented with `|-`; per-language `(Total)`; grand `Total`.
- JSON: per-language object with `blanks`, `code`, `comments`, `reports[{name, stats}]`, `children`, `inaccurate`, plus `Total` (tokei's shape, shown in section 1).
- Sort flags: `files`, `lines`, `blanks`, `code`, `comments`.

## 5. Syntax table: 15 common languages

From `languages.json` ([languages.json](https://github.com/XAMPPRocky/tokei/blob/master/languages.json)). Quotes shown as plain `"`.

| Language | Line comment | Block comment (nested?) | Strings | Special cases |
|---|---|---|---|---|
| C | `//` | `/* */` (no) | `"` | No `'` char literal. `.h` → "C Header". [tested] stray `'"'` breaks following lines. |
| C++ | `//` | `/* */` (no) | `"`; raw `R"(` `)"` | `.hpp`/`.hh` → C++ Header. `.m` → Objective-C. |
| Rust | `//` | `/* */` (yes) | `"`; `r#"…"#`, `r##"…"##` | `///` and `//!` parsed as embedded Markdown child. [tested] raw strings correct. |
| Go | `//` | `/* */` (no) | `"` | Backtick raw strings not defined. [tested] `//` inside backticks counted as comment. |
| Python | `#` | none | `"`, `'` | `"""` and `'''` are doc quotes; counted as code unless `treat_doc_strings_as_comments`. |
| JavaScript | `//` | `/* */` (no) | `"`, `'`, `` ` `` | No regex-literal rule. Template literals are flat strings. |
| TypeScript | `//` | `/* */` (no) | `"`, `'`, `` ` `` | Same as JavaScript. |
| Java | `//` | `/* */` (no) | `"` | No text-block `"""` rule. |
| Ruby | `#` | `=begin`/`=end` | `"`, `'` | No heredoc rule. |
| Shell (Bash/Sh/Zsh) | `#` | none | `"`, `'` | Language from shebang (`#!/bin/bash`, `#!/bin/sh`, `#!/bin/zsh`). No heredoc rule. |
| HTML | none | `<!-- -->` | `"`, `'` | `<script>`/`<style>` bodies parsed as JS/CSS child languages. |
| CSS | `//` (non-standard) | `/* */` | `"`, `'` | tokei lists `//` as a line comment, which is not valid CSS. |
| JSON | none | none | none | `blank: true`; all non-blank lines are code. |
| YAML | `#` | none | `"`, `'` | Block scalars not modeled; a mid-line `#` counts as code. |
| Markdown | literate: every non-blank line is a comment | none | none | `` ``` `` fences parsed as child language by info string; fence lines count as comments. |

## 6. Sources

- tokei: [repo](https://github.com/XAMPPRocky/tokei), [README](https://github.com/XAMPPRocky/tokei/blob/master/README.md), [CONTRIBUTING](https://github.com/XAMPPRocky/tokei/blob/master/CONTRIBUTING.md), [CHANGELOG](https://github.com/XAMPPRocky/tokei/blob/master/CHANGELOG.md), [Cargo.toml](https://github.com/XAMPPRocky/tokei/blob/master/Cargo.toml), [languages.json](https://github.com/XAMPPRocky/tokei/blob/master/languages.json), [syntax.rs](https://github.com/XAMPPRocky/tokei/blob/master/src/language/syntax.rs), [language_type.rs](https://github.com/XAMPPRocky/tokei/blob/master/src/language/language_type.rs), [language_type.tera.rs](https://github.com/XAMPPRocky/tokei/blob/master/src/language/language_type.tera.rs), [fs.rs](https://github.com/XAMPPRocky/tokei/blob/master/src/utils/fs.rs), [stats.rs](https://github.com/XAMPPRocky/tokei/blob/master/src/stats.rs), [cli.rs](https://github.com/XAMPPRocky/tokei/blob/master/src/cli.rs), [tests/accuracy.rs](https://github.com/XAMPPRocky/tokei/blob/master/tests/accuracy.rs)
- Crate docs: [ignore WalkBuilder](https://docs.rs/ignore/latest/ignore/struct.WalkBuilder.html) (`require_git`), [encoding_rs_io DecodeReaderBytesBuilder](https://docs.rs/encoding_rs_io/latest/encoding_rs_io/struct.DecodeReaderBytesBuilder.html), [aho-corasick](https://github.com/BurntSushi/aho-corasick/blob/master/README.md)
- Alternatives: [cloc](https://github.com/AlDanial/cloc/blob/master/README.md), [scc](https://github.com/boyter/scc/blob/master/README.md), [gocloc](https://github.com/hhatto/gocloc/blob/master/README.md), [loc](https://github.com/cgag/loc/blob/master/README.md), [polyglot](https://github.com/vmchale/polyglot/blob/master/README.md), [flosse/sloc](https://github.com/flosse/sloc)
