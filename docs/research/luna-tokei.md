# Tokei and LOC counters: GPT Luna research pass

This note records the independent GPT Luna research swing on tokei and related line counters for the `blood-count` project. It is based on inspection of upstream source and language definitions plus small local fixtures run with the installed `tokei 15.0.0`; tested results are labeled as such. Upstream links below point at moving `master` branches, and observations from one local binary should not be generalized to every version or platform. The comparison with other counters is documentation/source-oriented, not a controlled benchmark.

## 1. How tokei classifies lines

Tokei uses a byte-oriented state machine, not a compiler lexer. It scans physical lines and assigns each line to one bucket: blank, code, or comment. Mixed lines are not split: a line containing code followed by a comment is code. For ordinary languages, whitespace trimming participates in blank detection, but a whitespace-only line is blank only when the parser is in plain mode. When the parser is inside a multiline string or block comment, an apparently empty physical line is therefore not blank.

| Edge case | Source behavior and tested result |
|---|---|
| Blank line inside a string | String state persists across lines where the language/table permits it. A blank-looking physical line in that state is not blank; it is classified by the line heuristic as code (unless doc strings are configured as comments). |
| Blank line inside a block comment | Blank detection is skipped while a block-comment stack is active; the line counts as a comment. **[tested]** A Rust fixture containing a two-line string and a blank line inside a block comment totaled 6 lines: 2 code, 3 comments, 1 blank. |
| Code plus trailing `//` comment | The physical line counts as code if non-comment content precedes the line comment. **[tested]** `let a = ""; // code+comment` counted as code. |
| `*/` followed by code | The scanner recognizes the close and continues scanning the suffix. However, the line-level heuristic can still classify a line that began inside a block comment as a comment. **[tested]** Rust `/* starts comment` followed by `*/ code` counted both physical lines as comments. This is a mismatch with the intuitive “code after close makes the line code” rule. |
| Unterminated/multiline strings | String state can persist between physical lines; comment markers on following lines are then suppressed. **[tested]** A Rust fixture with an unclosed string followed by `// inside` counted that following line as code. This is not correct for languages where newline ends the string, so newline continuation must be language-specific. |
| Character literals | Quote behavior comes from the language table; it is not a general character-literal lexer. The C/C++ and Rust definitions do not list `'...'` in `quotes`; Rust has normal double quotes and raw-string delimiters. **[tested]** Rust `let x = '/';` and `let y = '/*';` both counted as code. |
| Nested block comments | Nesting is enabled only for languages marked `nested: true` or for configured nested delimiter pairs. Ordinary C-style entries generally do not mark comments nested. **[tested]** C `/* outer /* nested */ code` followed by `*/ code` produced 2 code and 0 comments: nested-looking syntax can disrupt the non-nested scanner’s expected state. |

The scan order is state-dependent. At a byte position, it first checks whether the active quote or block comment closes. An active quote then suppresses other syntax. Outside a quote it checks embedded-language contexts, then quote starts, block-comment starts, and line-comment starts. Inside a block comment, quote starts are disabled. Recognized delimiters and generic escapes advance the scanner. This delimiter matching does not model every grammar context, such as regex-vs-division in JavaScript or full interpolation rules.

See the [syntax scanner](https://github.com/XAMPPRocky/tokei/blob/master/src/language/syntax.rs), [line parser](https://github.com/XAMPPRocky/tokei/blob/master/src/language/language_type.rs), [language definitions](https://github.com/XAMPPRocky/tokei/blob/master/languages.json), and tokei’s [Rust fixture](https://github.com/XAMPPRocky/tokei/blob/master/tests/data/rust.rs).

## 2. Scan priority, `important_syntax` fast path, embedded languages

Tokei generates an `important_syntax` set from syntax that can change scanning state: string starts, doc-string starts, block-comment starts, nested-comment starts, and explicit language markers. It builds an Aho–Corasick matcher with a DFA and prefilter. In plain mode, a whole line can take a cheap path if it is blank or contains no important marker. A nonblank line on that path is treated as a comment only for a literate language or when its trimmed prefix begins with a line-comment marker; otherwise it is code. A line with any important marker takes the full scanner, even if the marker is harmless in context. This saves byte-by-byte work on simple lines; it does not skip semantic parsing of arbitrary file regions.

There is also a prefix optimization: if important syntax first appears later in a file, earlier lines can be counted with simple per-line rules and the suffix parsed with the state machine. This deserves regression fixtures where a string or comment begins before the first marker found by the fast-path search.

Tokei has specialized child-language handling:

- Markdown is literate; recognizable fenced code blocks can be counted as child languages, with fence lines tracked in the parent.
- Rust doc comments (`///`, `//!`, and doc blocks) have special Markdown handling; this is not a generic rule for all comments.
- HTML `<script>` and `<style>` regions are recognized with regex/context heuristics and parsed as child languages; template variants add further cases.
- Jupyter notebooks are parsed as JSON cells; Markdown cells use Markdown handling and code cells use notebook metadata to select a language.

For a first implementation, ordinary line/comment/string parsing and reliable walking come first. Markdown fences and HTML child parsing are useful but can wait; Rust doc comments can initially remain comments; notebooks can wait as well.

References: [generated syntax set](https://github.com/XAMPPRocky/tokei/blob/master/src/language/language_type.tera.rs), [matcher and scanner](https://github.com/XAMPPRocky/tokei/blob/master/src/language/syntax.rs), [embedding rules](https://github.com/XAMPPRocky/tokei/blob/master/src/language/embedding.rs), [line and notebook parser](https://github.com/XAMPPRocky/tokei/blob/master/src/language/language_type.rs).

## 3. Walking, ignores, explicit paths, binary detection, encoding

Tokei delegates traversal to Rust’s `ignore` crate. Its walker hides hidden paths by default, handles normal `.ignore` support, and adds `.tokeignore`; it also enables VCS ignore sources such as `.gitignore`, global git ignores, and `.git/info/exclude`. The CLI exposes `--hidden`, `--exclude`, `--no-ignore`, `--no-ignore-dot`, `--no-ignore-vcs`, and `--no-ignore-parent`. `--no-ignore` disables ignore processing and implies the related parent/dot/VCS variants. Tokei 15.0.0 has no `--require-git` option: invoking it with that option returned “unexpected argument.”

**[tested] Explicit file arguments bypass hidden and ignore filtering** in the installed binary. A hidden Rust file and a Rust file under a `.gitignore`d directory were counted when passed explicitly. The directory walk omitted the hidden file. In that fixture, the ignored file was still walked because the directory was not inside a Git repository, so the test did not establish normal `.gitignore` matching; use a repository or `.ignore` fixture to test that case. Treat the bypass result as a local observation, although source inspection supports explicit paths being passed as walker roots.

The parse path did not show a binary-content rejection before decoding/parsing recognized files. In particular, there is no apparent NUL-byte heuristic in that path. This means binary-looking content with a recognized extension may be counted, unlike tools that filter binary files. Tokei uses `encoding_rs_io::DecodeReaderBytesBuilder` rather than `read_to_string`, which indicates BOM/encoding-aware decoding, but does not establish behavior for every malformed or legacy encoding. No BOM fixture was run. The changelog’s Markdown CRLF/mixed-terminator fix is a reminder to test newline conventions separately.

References: [filesystem walker](https://github.com/XAMPPRocky/tokei/blob/master/src/utils/fs.rs), [CLI options](https://github.com/XAMPPRocky/tokei/blob/master/src/cli.rs), [decode and parse path](https://github.com/XAMPPRocky/tokei/blob/master/src/language/language_type.rs), [changelog](https://github.com/XAMPPRocky/tokei/blob/master/CHANGELOG.md).

## 4. Differences vs cloc, scc, loc, and gocloc

This is a comparison of documented features and visible source design. No controlled same-fixture run was performed with cloc, scc, loc, or gocloc, and historical benchmark claims are not current performance evidence.

| Tool | Model and speed | Ignore and other features | Output and caveats |
|---|---|---|---|
| **tokei** | Byte scanner/state machine, fast paths, Rayon parallelism, data-driven language definitions, and selected embedding support. | VCS ignores, `.ignore`, `.tokeignore`, hidden and exclude controls. No documented complexity, COCOMO, duplicate-line metric, or generated/minified detector in the examined README. | Terminal, JSON, YAML, CBOR, and streaming modes; language totals and optional file/child rows. |
| **cloc** | Mature Perl implementation with language-specific definitions; counts physical code, comment, and blank lines. README documents archives and Git revisions. Its parser model should not be assumed equivalent to tokei’s. | Broad include/exclude workflows, language exclusions, generated-file exclusion, duplicate-file detection, and many report modes. Defaults differ by tool. | Terminal and formats including CSV, JSON, YAML/SLOCCount-compatible, SQL, and XML. |
| **scc** | Go implementation focused on speed, with language tables and code/comment parsing. Adds complexity and effort estimates. | Documents `.sccignore`, `.ignore`, `.gitignore`/config support and include/exclude controls; advertises ULOC/DRYness, COCOMO, and LOCOMO. | Terminal, JSON, CSV, HTML, cloc-compatible YAML, and more. Extra metrics go beyond line buckets. |
| **loc** | Rust implementation inspired by cloc. Its README’s claim of beating tokei is a dated, caveated historical benchmark, not a current ranking. | Simpler feature set and ignore-file support; fewer extra metrics than scc. | Terminal table with files, lines, blank, comment, code, and percent-code. |
| **gocloc** | Go tool described as a “little fast cloc” and inspired by tokei; straightforward counting with language tests. | README does not advertise scc-style complexity/COCOMO/duplicate metrics. Do not infer exact tokei ignore semantics without checking its implementation. | Terminal and JSON, per-file output, and SLOCCount-compatible examples. |

Tools can disagree on mixed code/comment lines, multiline strings, nested comments, generated files, and whether data/config files count as code. Tokei marks JSON `blank: true`, making nonblank JSON lines count as code; that is a policy choice rather than a syntax fact.

References: [tokei README](https://github.com/XAMPPRocky/tokei/blob/master/README.md), [cloc README](https://github.com/AlDanial/cloc), [scc README](https://github.com/boyter/scc), [loc README](https://github.com/cgag/loc), [gocloc README](https://github.com/hhatto/gocloc), and [tokei language definitions](https://github.com/XAMPPRocky/tokei/blob/master/languages.json).

## 5. What a first implementation should copy vs improve

### Copy

1. Specify the accounting contract: physical lines, final unterminated line, CRLF, whitespace-only lines, and one-bucket behavior for code plus comment.
2. Keep scanner state across lines where the language permits block comments and multiline strings.
3. Use data-driven language definitions for display names, extensions, exact filenames, shebangs, comments, strings, nesting, and special cases.
4. Support deterministic recursive walking, explicit paths, hidden-file policy, and a basic ignore file.
5. Provide per-language totals, optional per-file details, and stable JSON fields before adding less essential output modes.
6. Build compact fixtures for each syntax variant, manually check expected counts, and use pinned tokei releases for differential tests.

### Improve

- Model character literals separately from strings; distinguish Rust lifetimes/apostrophes from character syntax and shell single-quoted strings.
- Support Go backtick raw strings: tokei’s Go entry lists double quotes but not backticks, so comment markers inside raw strings can be misread.
- Set and document a policy for `*/ code`; the tested tokei case counts the physical line as comment.
- Make newline continuation language-specific; a universal “unterminated string continues” rule is incorrect for C-like strings.
- Add a binary/NUL-content policy or guard; tokei’s examined parse path has no obvious binary rejection.
- Test nested-looking delimiters in languages that do not nest block comments, including malformed input.
- Treat escapes, interpolation, regex literals, heredocs, and raw/verbatim strings as explicit syntax capabilities rather than assuming one generic rule handles them all.

Useful definition fields for roughly 40 common languages include name, case-insensitive extensions, exact filenames, shebang hints, line-comment markers, block-comment pairs, nesting policy, ordinary/multiline/raw string forms, newline behavior, character-literal rules, literate/fence behavior, embedded-language rules, and data-only/blank-only policy. Tokei’s contributor guide asks for fixture coverage of syntax variants and a manually verified header with expected lines/code/comments/blanks.

For fixtures, include whitespace blanks, EOF without newline, code plus trailing comment, marker text inside strings, escaped quotes/backslashes, multiline and raw strings, block comments with blank lines and code after close, nested/repeated delimiters, malformed input, CRLF, BOM, NUL/binary-looking input, and filename/shebang recognition. Compare per-file counts against a pinned tokei version, while retaining expected counts from the implementation’s own documented rules; tokei is a behavioral reference, not automatically the correctness oracle.

Tokei’s familiar table is `Language | Files | Lines | Code | Comments | Blanks`. It supports per-file and nested child-language rows. Its structured objects use fields such as `blanks`, `code`, `comments`, `reports`, `children`, and `inaccurate`; compatibility consumers may expect these names and a `Total` row/object.

## 6. Syntax notes for covered languages

The table distinguishes visible tokei table behavior from grammar support that a robust counter may need. A language table is not a full grammar.

| Language | Notes |
|---|---|
| C | `//`, `/* … */`, double-quoted strings. No single-quote character literal entry; block comments are not marked nested. |
| C++ | C-like comments and quotes; table includes an `R"( … )"`-style raw-string entry, not a general parser for all C++ raw delimiters. |
| Rust | `//`, nested `/* … */`, ordinary double quotes, `r#"…"#` and `r##"…"##` raw forms. `///` and `//!` matter for doc-comment handling. No char-literal table entry. |
| Go | `//`, `/* … */`, double-quoted strings in tokei’s entry. Backtick raw strings are absent there. |
| Python | `#`, single/double quotes and triple-single/triple-double doc quotes. Tokei’s doc-string handling is heuristic, not a Python lexer. |
| JavaScript | `//`, `/* … */`, single/double quotes, and backticks. Regex-vs-division and template interpolation are not fully modeled by simple delimiters. |
| TypeScript | Same basic table markers as JavaScript: line/block comments, single/double/backtick strings. |
| Java | `//`, `/* … */`, double quotes. Character literals and text blocks are not represented in the examined table entry. |
| Ruby | `#`, `=begin … =end`, single/double quotes. Heredocs are not modeled as a general table mechanism. |
| Shell/Bash | `#`, single/double quotes, Bash shebang. Expansion and heredoc rules are not fully modeled. |
| HTML | `<!-- … -->`, quoted attributes, special `<script>`/`<style>` child-language handling. Context parsing is heuristic. |
| CSS | `/* … */` and quotes; tokei also lists `//` as a line comment even though standard CSS does not, which can misclassify CSS text. |
| JSON | Tokei marks it `blank: true`, with no comments or quote delimiters; every nonblank line counts as code. |
| YAML | `#`, single/double quotes. Block scalars and contextual `#` handling are not full YAML parsing. |
| Markdown | Literate; nonblank prose is comment-like, and triple-backtick fences can trigger child-language parsing. Fence handling is heuristic. |
| Blood | Not in upstream tokei’s language table. For this project, use documented Blood syntax: `//` comments, double-quoted strings, and raw `r#"…"#`-style strings as applicable. Verify exact details against the Blood guide and fixtures rather than infer beyond documented rules. |
| Makefile | `#`; recognized names include `makefile` and `gnumakefile` plus common extensions. Recipe shell syntax is not separately embedded. |
| Dockerfile | `#`, single/double quotes; recognized by `dockerfile` filename and Docker-related extensions. |

## 7. Sources

- [Tokei README](https://github.com/XAMPPRocky/tokei/blob/master/README.md)
- [Tokei language definitions](https://github.com/XAMPPRocky/tokei/blob/master/languages.json)
- [Tokei syntax scanner](https://github.com/XAMPPRocky/tokei/blob/master/src/language/syntax.rs)
- [Tokei line parser and notebook handling](https://github.com/XAMPPRocky/tokei/blob/master/src/language/language_type.rs)
- [Tokei filesystem walker](https://github.com/XAMPPRocky/tokei/blob/master/src/utils/fs.rs)
- [Tokei embedded-language rules](https://github.com/XAMPPRocky/tokei/blob/master/src/language/embedding.rs)
- [Tokei generated syntax set](https://github.com/XAMPPRocky/tokei/blob/master/src/language/language_type.tera.rs)
- [Tokei public language data structures](https://github.com/XAMPPRocky/tokei/blob/master/src/language/mod.rs)
- [Tokei contributor guide](https://github.com/XAMPPRocky/tokei/blob/master/CONTRIBUTING.md)
- [Tokei changelog](https://github.com/XAMPPRocky/tokei/blob/master/CHANGELOG.md)
- [Tokei Rust fixture](https://github.com/XAMPPRocky/tokei/blob/master/tests/data/rust.rs)
- [cloc README](https://github.com/AlDanial/cloc)
- [scc README](https://github.com/boyter/scc)
- [loc README](https://github.com/cgag/loc)
- [gocloc README](https://github.com/hhatto/gocloc)
