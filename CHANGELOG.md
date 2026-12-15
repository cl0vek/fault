# Changelog

## 0.1.0

First version.

- Lines: `split_lines`, `line_count`, `line_span`, `line_content`,
  `line_terminator`, `missing_final_newline`. Lines keep their terminators,
  so a missing final newline and CRLF are represented exactly.
- Diff: `diff_lines`, `diff_spans`, `diff_i64`, `diff_bytes` and `diff_words`
  (with `split_words`, `split_chars`, `changed_ranges`), returning `[Edit]`.
  Myers O(ND) in linear space, built as GNU diff builds it (trimmed common
  ends, lines interned by hash with exact comparison, GNU's line-discarding
  and cost-limit heuristics, GNU's placement of ambiguous changes), plus a
  patience variant. Options: `minimal`, `cost_limit`, `horizon`,
  `ignore_case`, `ignore_space_change`, `ignore_all_space`, `ignore_eol`.
- Edit scripts: `stats`, `edit_distance`, `similarity`, `invert_edits`,
  `apply_edits`.
- Output: `hunks`, `render_unified`, `append_file_header`, `unified_diff`
  (byte for byte what `diff -u` prints) and `render_normal`.
- Patches: `parse_patch` (unified diffs, git headers, quoted names, typed
  errors with line numbers), `append_parse_error`, `strip_path`, and
  `apply_patch` with offsets, fuzz, reverse application and detection of
  hunks already applied, following GNU patch.
- Merge: `merge`, a three-way merge with conflict markers in plain and diff3
  style, following `git merge-file`.
- Examples: `cdiff`, `cpatch`, `cmerge`.
