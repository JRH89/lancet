# Lancet

**Blazing-fast incremental mutation testing for [Blood](https://github.com/anomalyco/blood) — written in pure, dependency-free Blood.**

*A lancet makes tiny, surgical incisions to test blood — `lancet` makes tiny, surgical mutations to your `.blood` code to prove whether your tests actually catch real bugs.*

## Why Lancet?

In most languages, mutation testing is painfully slow because every mutant triggers a full rebuild and test run. Blood flips that on its head:

- **Incremental `--db` store:** Lancet copies your project into an isolated temporary shadow workspace (never touching your real repo), warms a dedicated Blood store once, and patches one file at a time — so Blood only re-checks the mutated function.
- **Reachability-pruned test selection:** Lancet targets `blood test --fail-fast <file>` so unaffected tests are skipped automatically, and files with zero reachable tests are flagged immediately as `uncovered`.
- **Built for humans *and* coding agents:** Rich ANSI terminal diffs, `--json`, `--markdown` (for PR comments/CI), and a built-in **`lancet mcp`** stdio MCP server so AI coding agents can automatically hunt surviving mutants and write targeted tests until your mutation score hits 100%.
- **Zero external dependencies:** Pure `std` Blood (`v0.0.25+`), works completely offline.

## Quick start

```sh
# Build the native binary
blood build -o lancet

# Dry-run: list candidate mutations in a Blood project
./lancet list /path/to/blood-project

# Run mutation testing
./lancet run /path/to/blood-project

# Mutate only git-modified files and fail CI if score < 80%
./lancet run . --only-diff --min-score 80

# Emit Markdown for a PR comment or JSON for automation
./lancet run . --markdown
./lancet run . --json
```

## Mutations

Lancet includes a Blood-aware lexer and structural scanner that **never** mutates comments, string/raw-string literals, generic `<T>` type arguments, unary negation (`-1`), struct rest patterns (`..old`), `assert` / `dbg(...)` lines, or `test "..." { ... }` blocks.

| Kind (`--kind`) | Mutations |
|---|---|
| `boundary` | `<` ↔ `<=`, `>` ↔ `>=` |
| `negate` | `==` ↔ `!=`, `<` → `>=`, `<=` → `>`, `>` → `<=`, `>=` → `<` |
| `range` | `for i in 0..n` → `0..=n`, `..=` → `..` |
| `logic` | `&&` ↔ `\|\|` |
| `bool` | `true` ↔ `false` |
| `arith` | `+` ↔ `-`, `*` ↔ `/`, `%` → `*`, `+=` ↔ `-=` |
| `not` | `!expr` → `expr` |

## MCP Server (for coding agents)

Start the stdio MCP server with:

```sh
lancet mcp
```

Exposed tools:
- **`lancet_list`** — Dry-run scan returning candidate mutations for a Blood project/file/function.
- **`lancet_run`** — Execute incremental mutation testing in an isolated shadow workspace and return mutation score + surviving mutants (with exact file, line, function, and before/after diffs).

## Development

```sh
blood test
blood check
blood lint
blood build -o lancet
```

## License

MIT
