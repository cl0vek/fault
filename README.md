# Fault

Text differencing and patching for Cave: compare two texts (or two sequences
of integers, bytes, words or characters), print the result as `diff -u`
prints it, parse unified diffs, apply them as `patch` does (in place, at an
offset, with fuzz, in reverse), and merge three versions of a text with
conflict markers as `git merge-file` does. Text is bytes throughout: NUL
bytes and invalid UTF-8 are ordinary data.

## Using it

Depend on the package by its source root in your application's
`quarry.manifest`:

```
entry:src/main.cave
dep:fault=../fault/src
```

and build with Quarry:

```sh
quarry build --compiler /path/to/cave --manifest my-app/quarry.manifest
```

Call the functions by their qualified names (`fault::diff_lines`). Import the
types whose literals or variants you write, for example `use fault::Span`,
`use fault::Algorithm`. `match` arms need no import.

Fault uses only `std`. It was developed and tested with
`cave 0.1.0-beta.1 (commit d50b35b9f8dd)`.

## Guide

### A unified diff

`unified_diff` does everything for the common case: it returns whether the
texts differ and appends what `diff -u` would print.

```cave
fn main() -> i32 {
    let a = std::bytes_from_str("one\ntwo\nthree\n")
    let b = std::bytes_from_str("one\n2\nthree\nfour\n")
    let old_label = std::bytes_from_str("a/numbers.txt")
    let new_label = std::bytes_from_str("b/numbers.txt")
    var out: bytes = seq_new()
    let differ = fault::unified_diff(&a, &b, &old_label, &new_label, 3, &fault::options(), &mut out)
    let w = fs::write_all(1, &out)
    if differ {
        return 1
    }
    return 0
}
```

```text
--- a/numbers.txt
+++ b/numbers.txt
@@ -1,3 +1,4 @@
 one
-two
+2
 three
+four
```

### Lines, edit scripts and hunks

The same in steps. `split_lines` records where the lines are; the caller keeps
the text. `diff_lines` returns an edit script: a `[Edit]` whose entries are
`Equal`, `Delete`, `Insert` or `Replace` with a range of line indexes (from 0)
in each text. The script covers both texts from start to end.

```cave
fn main() -> i32 {
    let a = std::bytes_from_str("a\nb\nc\nd\n")
    let b = std::bytes_from_str("a\nc\nd\ne")
    let la = fault::split_lines(&a)
    let lb = fault::split_lines(&b)
    let edits = fault::diff_lines(&a, &la, &b, &lb, &fault::options())
    for e in &edits {
        match e.kind {
            Equal => { print("equal") }
            Delete => { print("delete") }
            Insert => { print("insert") }
            Replace => { print("replace") }
        }
        print(e.a_end - e.a_start)
        print(e.b_end - e.b_start)
    }
    let st = fault::stats(&edits)
    print(st.deleted + st.inserted)             // 2
    print(fault::similarity(&edits))            // 0.75
    print(fault::missing_final_newline(&b, &lb)) // true
    var out: bytes = seq_new()
    fault::render_unified(&a, &la, &b, &lb, &edits, 1, &mut out)
    let w = fs::write_all(1, &out)
    return 0
}
```

```text
equal
1
1
delete
1
0
equal
2
2
insert
0
1
2
0.75
true
@@ -1,4 +1,4 @@
 a
-b
 c
 d
+e
\ No newline at end of file
```

A line includes its terminator, so `e\n` and `e` are different lines, and so
are `x\r\n` and `x\n`. The options change what counts as equal:

```cave
fn main() -> i32 {
    let a = std::bytes_from_str("Hello  World\r\n")
    let b = std::bytes_from_str("hello world\n")
    let la = fault::split_lines(&a)
    let lb = fault::split_lines(&b)
    var o = fault::options()
    print(fault::edit_distance(&fault::diff_lines(&a, &la, &b, &lb, &o)))   // 2
    o.ignore_case = true
    o.ignore_space_change = true
    print(fault::edit_distance(&fault::diff_lines(&a, &la, &b, &lb, &o)))   // 0
    return 0
}
```

### Words within a line

`diff_words` compares two texts token by token (runs of white space, runs of
word characters, single punctuation bytes) and `changed_ranges` gives the byte
ranges to highlight on either side.

```cave
fn main() -> i32 {
    let a = std::bytes_from_str("total = price * count;")
    let b = std::bytes_from_str("total = price * quantity + tax;")
    let wd = fault::diff_words(&a, &b, &fault::options())
    let added = fault::changed_ranges(&wd.edits, &wd.b_words, true)
    for r in &added {
        print(b[r.start:r.end])
    }
    return 0
}
```

```text
quantity + tax
```

`diff_bytes` compares byte by byte, `diff_i64` compares integer sequences, and
`diff_spans` compares any pieces you cut yourself (`split_chars` cuts UTF-8
characters).

### Parsing and applying a patch

```cave
fn main() -> i32 {
    let patch_text = std::bytes_from_str("--- a/f\n+++ b/f\n@@ -2,3 +2,3 @@\n two\n-three\n+3\n four\n")
    // The file has gained a line at the top since the patch was made.
    let text = std::bytes_from_str("zero\none\ntwo\nthree\nfour\n")
    match fault::parse_patch(&patch_text) {
        Ok(patch) => {
            var out: bytes = seq_new()
            let report = fault::apply_patch(&text, &patch_text, &patch, 0, &fault::apply_options(), &mut out)
            let w = fs::write_all(1, &out)
            print(report.rejected)          // 0
            print(report.hunks[0].offset)   // 1
            return report.rejected
        }
        Err(e) => {
            var msg: bytes = seq_new()
            fault::append_parse_error(e, &mut msg)
            print(&msg)
            return 2
        }
    }
}
```

```text
zero
one
two
3
four
0
1
```

`apply_options()` behaves like `patch`: a hunk is tried where its header
says, then at growing distances, then with one and two context lines
disregarded at each end. Set `fuzz` and `max_offset` to 0 for exact
application, `reverse` to undo a patch. A hunk that fits nowhere is reported
as `Rejected` and the rest is still applied; a hunk whose result is already in
the text is reported as `AlreadyApplied`.

### Three-way merge

```cave
fn main() -> i32 {
    let base = std::bytes_from_str("red\ngreen\nblue\nwhite\nblack\n")
    let ours = std::bytes_from_str("red\nGREEN\nblue\nwhite\nblack\n")
    let theirs = std::bytes_from_str("red\nlime\nblue\nwhite\nblack\ngrey\n")
    var o = fault::merge_options()
    std::append_str(&mut o.ours_label, "ours")
    std::append_str(&mut o.theirs_label, "theirs")
    var out: bytes = seq_new()
    let conflicts = fault::merge(&base, &ours, &theirs, &o, &mut out)
    let w = fs::write_all(1, &out)
    return conflicts
}
```

```text
red
<<<<<<< ours
GREEN
=======
lime
>>>>>>> theirs
blue
white
black
grey
```

The return value is the number of conflicts (here 1). Changes made by one
side only are taken, a change both sides made identically is taken once, and
`o.diff3 = true` adds the base lines of each conflict after a `|||||||` line.

## API

Types: `Span`, `Lines`, `Terminator`, `Edit`, `EditKind`, `Algorithm`,
`Options`, `Hunk`, `Stats`, `WordDiff`, `Patch`, `FilePatch`, `PatchHunk`,
`PatchLine`, `PatchLineKind`, `ParseError`, `ParseErrorKind`, `ApplyOptions`,
`ApplyReport`, `HunkResult`, `HunkStatus`, `MergeOptions`. Their fields are
described in the doc comments in `src/fault.cave`.

| Function | What it does |
|---|---|
| `split_lines(text: &[u8]) -> Lines` | The lines of a text, each with its terminator. |
| `line_count(lines: &Lines) -> i32` | The number of lines. |
| `line_span(lines: &Lines, index: i32) -> Span` | Byte range of a line with its terminator. |
| `line_content(text: &[u8], lines: &Lines, index: i32) -> Span` | Byte range of a line without `\n` or `\r\n`. |
| `line_terminator(text: &[u8], lines: &Lines, index: i32) -> Terminator` | `Missing`, `Lf` or `CrLf`. |
| `missing_final_newline(text: &[u8], lines: &Lines) -> bool` | Whether the last line has no newline. |
| `options() -> Options` | Default comparison options. |
| `diff_lines(a: &[u8], la: &Lines, b: &[u8], lb: &Lines, opts: &Options) -> [Edit]` | Edit script between two texts, by lines. |
| `diff_spans(a: &[u8], sa: &[Span], b: &[u8], sb: &[Span], opts: &Options) -> [Edit]` | Edit script between two lists of pieces of two buffers. |
| `diff_i64(a: &[i64], b: &[i64], opts: &Options) -> [Edit]` | Edit script between two integer sequences. |
| `diff_bytes(a: &[u8], b: &[u8], opts: &Options) -> [Edit]` | Edit script between two buffers, by bytes. |
| `split_words(text: &[u8]) -> [Span]` | Tokens for word-level comparison. |
| `split_chars(text: &[u8]) -> [Span]` | UTF-8 characters (stray bytes singly). |
| `diff_words(a: &[u8], b: &[u8], opts: &Options) -> WordDiff` | Tokens of both texts and the edit script over them. |
| `changed_ranges(edits: &[Edit], spans: &[Span], new_side: bool) -> [Span]` | Byte ranges changed on one side, neighbours joined. |
| `stats(edits: &[Edit]) -> Stats` | Elements matched, deleted and inserted. |
| `edit_distance(edits: &[Edit]) -> i32` | Deletions plus insertions. |
| `similarity(edits: &[Edit]) -> f64` | 2 * matched / total elements, 0.0 to 1.0. |
| `invert_edits(edits: &[Edit]) -> [Edit]` | The script from the second sequence back to the first. |
| `apply_edits(a: &[u8], la: &Lines, b: &[u8], lb: &Lines, edits: &[Edit], out: &mut bytes)` | Rebuilds the second text from the first and a script. |
| `hunks(edits: &[Edit], context: i32) -> [Hunk]` | Groups changes with context, as `diff -U`. |
| `append_file_header(old_label: &[u8], new_label: &[u8], out: &mut bytes)` | The `---` and `+++` lines. |
| `render_unified(a: &[u8], la: &Lines, b: &[u8], lb: &Lines, edits: &[Edit], context: i32, out: &mut bytes)` | The hunks of a unified diff. |
| `unified_diff(a: &[u8], b: &[u8], old_label: &[u8], new_label: &[u8], context: i32, opts: &Options, out: &mut bytes) -> bool` | Compares and writes a whole unified diff; true if the texts differ. |
| `render_normal(a: &[u8], la: &Lines, b: &[u8], lb: &Lines, edits: &[Edit], out: &mut bytes)` | Plain `diff` format (`2c2`, `<`, `---`, `>`). |
| `parse_patch(text: &[u8]) -> Result<Patch, ParseError>` | Parses a unified diff of one or more files. |
| `append_parse_error(e: ParseError, out: &mut bytes)` | A one-line description of a parse error. |
| `strip_path(name: &[u8], count: i32, out: &mut bytes) -> bool` | A file name without its first `count` components (`patch -p`). |
| `apply_options() -> ApplyOptions` | Default application options (fuzz 2, any offset). |
| `apply_patch(text: &[u8], patch_text: &[u8], patch: &Patch, file: i32, opts: &ApplyOptions, out: &mut bytes) -> ApplyReport` | Applies one file's hunks; reports each hunk. |
| `merge_options() -> MergeOptions` | Default merge options. |
| `merge(base: &[u8], ours: &[u8], theirs: &[u8], opts: &MergeOptions, out: &mut bytes) -> i32` | Three-way merge; returns the number of conflicts. |

Output is always appended to `out`, the last parameter; nothing is cleared.

## How the comparison works

`diff_lines` follows GNU diff step by step, so that its output can be the
same bytes:

1. Lines common to the start and the end of both texts are set aside, except
   for `horizon` of them at each end.
2. Each remaining line gets a small integer: equal lines the same one. Lines
   are found by hash and confirmed by comparing bytes, so equality is exact.
3. Unless `minimal`, lines that occur in one text only are marked changed at
   once, and some lines that occur very often are too (GNU's
   `discard_confusing_lines`).
4. The rest is compared with Myers' O(ND) algorithm, searching from both ends
   and dividing at the midpoint, so memory stays O(N+M). Unless `minimal`, a
   midpoint search that has cost `cost_limit` steps (by default the larger of
   4096 and roughly the square root of N+M) is cut at the best point reached,
   which bounds the time on unrelated inputs at the price of a longer script.
5. A run of changed lines that could equally be reported one line up or down
   is moved down as far as possible, or to line up with a change on the other
   side (GNU's `shift_boundaries`).

`Algorithm::Patience` replaces steps 3 and 4: lines occurring exactly once in
both texts are matched first, as a longest increasing run, and each stretch
between is handled the same way, falling back to Myers when it has no such
line.

Time is O(bytes) for hashing plus O((N+M)D) for the search, D being the
number of differences, and at most about O((N+M) * cost_limit) when not
`minimal`. With `minimal` two unrelated texts of N lines cost O(N^2).

## Agreement with diff, patch and git

Checked on this machine with generated inputs (random texts over vocabularies
of 2 to 400 distinct lines, 0 to 3000 lines long, with random insertions,
deletions, replacements and moved blocks, blank lines, CRLF, NUL and non-UTF-8
bytes, and missing final newlines), using the example programs:

- `cdiff` against GNU diff 3.12: 15 480 comparisons (unified with context 0
  to 10, and `-d`, `-b`, `-w`, `-i`, `-i -b`, and the normal format): all
  byte-identical. Also identical on unrelated files of 100 000 lines, where
  the cost limit applies.
- `cpatch --no-detect` against GNU patch 2.8 (`patch -f`): 11 091 cases, about
  three quarters of them applied to a file changed since the patch was made:
  output file, exit status and each hunk's reported line, fuzz and offset
  agree in all but 2. Those 2 are one situation: lines added, under fuzz,
  after a last line that has no newline. GNU patch writes the added line onto
  the same line; `apply_patch` starts a new line.
- `cmerge` against `git merge-file -p` (git 2.56): 12 000 triples in the
  default style and 12 000 with `--diff3`: all byte-identical, including
  about 4 900 with conflicts in each style.
- `cmerge --no-refine` against GNU `diff3 -m -E`: 8 938 triples, 8 651
  identical. `diff3` is a different algorithm (it compares each side with the
  base in the other direction and groups neighbouring changes by other
  rules), so where the alignment of repeated lines is ambiguous it can draw
  conflicts differently; in 33 of the 287 differing cases one tool reports a
  conflict where the other merges.

The scripts are not part of the package.

## Errors

- `parse_patch` returns `Err(ParseError { kind, line })`; `line` counts from 1.
  The kinds are `BadHunkHeader`, `BadHunkLine`, `TruncatedHunk`,
  `StrayNoNewline` and `BadFileName`. `append_parse_error` words them.
- `apply_patch` does not fail: each hunk's `HunkResult` says `Applied`,
  `AlreadyApplied` or `Rejected`, and the report counts them.
- `merge` returns the number of conflicts.
- No function traps on any input. Index ranges that do not fit (a `Lines` of
  another text, a hand-built `Edit` or `Patch`) are clipped; spans outside
  their text make `diff_spans` return the script that replaces everything.

## Limits

- Only `\n` ends a line. A lone `\r` is data.
- Lengths and indexes are `i32`. Two sequences with more than 1 073 741 823
  elements together are not compared: the result is "replace everything" (for
  `merge`, one conflict holding both sides).
- `ignore_case` folds ASCII letters only. The white space of
  `ignore_space_change` and `ignore_all_space` is space, tab, CR, LF, VT, FF.
- With an `ignore_` option, `Equal` ranges can hold lines that differ in
  bytes; output shows the first text's version, and `apply_edits` then does
  not reproduce the second text exactly.
- `parse_patch` reads unified diffs only: no context diffs, no combined
  (`@@@`) diffs, no decoding of git binary patches (the file is flagged
  `is_binary`). From a `diff --git` line with unquoted names, the two names
  are recovered only when they are the same apart from the first path
  component (`a/x b/x`); a pure rename is read from its `rename from`/`rename
  to` lines. File names are returned as written, `a/` and `b/` included.
- `apply_patch` applies one file's hunks to one text. Reading and writing
  files, choosing which file a patch names, and reject files are the
  caller's business.
- `merge` compares lines exactly; it has no white-space options, and no
  "ours"/"theirs"/"union" resolution.
- No side-by-side output and no histogram algorithm.

## Examples

- `examples/cdiff`: `cdiff [-U N] [-d] [-i] [-b] [-w] [--ignore-eol]
  [--patience] [--normal] [--label OLD --label NEW] A B`, exit status 0, 1 or
  2 like `diff`.
- `examples/cpatch`: `cpatch [-R] [-F N] [-n K] [--exact] [--no-detect] FILE
  PATCHFILE` writes the patched text to standard output.
- `examples/cmerge`: `cmerge [--diff3] [--no-refine] [-L OURS -L BASE -L
  THEIRS] BASE OURS THEIRS`.

On two files of 10 MB (about 253 000 lines) with 5 000 scattered changes, a
`--release` build of `cdiff` takes about 0.22 s (GNU diff: 0.10 s on the same
machine) and prints the same 40 622 lines. On two unrelated files of 100 000
lines it takes about 5 s (GNU diff: 3 s).

## Tests

```sh
cave test tests/fault_test.cave --dep fault=src
```
