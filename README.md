# bloodjq

A tiny [jq](https://jqlang.org/) clone written in
[Blood](https://blood-lang.org/), the pre-alpha systems language from Anomaly
(the OpenCode team). Built on 2026-12-30 against **Blood 0.0.28**, released
the same day. Blood is early pre-alpha with no backward compatibility, so
expect this code to need changes as the language moves.

## Usage

```
bloodjq [OPTIONS] FILTER [FILE...]

  -r, --raw-output   print string results without JSON quotes
  --help             this help
  --version          version
```

Input is one or more JSON values from the given files, or stdin when no
file is given (or a file is `-`), same as jq. Output is pretty-printed
with two-space indent. Exit codes follow jq: 0 ok, 2 usage/file error,
3 invalid filter, 5 JSON parse or runtime error.

```sh
bloodjq . data.json
bloodjq -r '.users[] | .name' data.json
curl -s https://example.com/api | bloodjq '.items | length'
```

## Filter syntax — honest subset

This is **not** jq's language. Supported, and nothing else:

- `.` identity (pretty-print)
- `.field`, `.field.sub` field access (missing keys and indexing `null`
  yield `null`, like jq)
- `.["key with spaces"]` quoted field access
- `.[]` iterate array elements or object values
- `.[n]`, `.[-n]` array index (out of range yields `null`)
- `keys` (sorted), `keys_unsorted`, `length` — with jq's semantics for
  strings (Unicode code points), numbers (absolute value), `null` (0),
  and an error for booleans
- `|` chaining, e.g. `.items[] | .name`, `.items | length`

Not supported: arithmetic, object/array construction, functions,
conditionals, `select`/`map`/etc., string interpolation, slices,
optional operator `?`, variables, compact/color output, and everything
else. Unsupported filters are rejected with an error naming the supported
subset, never silently mis-parsed.

Other deliberate differences from jq:

- Numbers are printed **as written** in the input (`1.50e2` stays
  `1.50e2`; jq normalises to `150`), so large integers keep full
  precision instead of going through a double.
- Strict JSON numbers: `01` is a parse error (jq accepts it as `1`).
- Field names in filters are ASCII identifiers; use `.["..."]` for
  anything else.
- The whole input is read into memory and parsed into a tree; nesting
  deeper than 512 levels is an error. No streaming.

## Build

```sh
# install Blood first: https://blood-lang.org/
blood test
blood build   # produces ./bloodjq (177 KiB on Linux x86-64)
```

The JSON parser, filter parser, evaluator, and pretty-printer are
hand-rolled in a single `main.blood` (Blood's std does have a `std.json`
module; writing the parser by hand was the point of the exercise and
keeps number formatting exact). Eight `blood test` cases cover the
filters above plus invalid JSON/filter handling.

## Benchmark — honest numbers

Corpus: one 18.9 MB JSON array of 200,000 small objects
(`{"id":…,"name":…,"tags":[…],"score":…,"active":…}`).
Same VM, 5 runs each, median wall time, input from file, output to
/dev/null. bloodjq output verified byte-identical to jq for both the
pretty-print and the `.[] | .id` cases.

| case | bloodjq | jq 1.7 |
|---|---|---|
| `.` (pretty-print) | 973 ms | 1,331 ms |
| `.[] \| .id` | 284 ms | 653 ms |
| `length` | 319 ms | 585 ms |

Yes, faster than jq on this corpus — with big caveats. bloodjq does far
less: no general filter language to compile, no number normalisation, a
fixed pretty format, and a parser specialised for exactly this job.
jq's numbers also include its full runtime startup. On inputs that need
anything outside the subset above, bloodjq simply refuses, where jq
would do the work. Treat this as "a narrow tool can be quick", not
"Blood beats jq".

What it does prove: a useful CLI with a real parser and jq-compatible
semantics for the common cases compiles to a **177 KiB** binary with
zero unsafe code, in a language that was eight days old when this was
written.

## License

MIT
