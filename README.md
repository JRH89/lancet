# Lancet

**Blazing-fast incremental mutation testing, interactive TUI explorer, and MCP server for [Blood](https://github.com/anomalyco/blood) — written in pure, dependency-free Blood.**

*A lancet makes tiny, surgical incisions to test blood — `lancet` makes tiny, surgical mutations to your `.blood` code to prove whether your test suite actually catches real bugs.*

## Why Lancet?

In most languages, mutation testing is painfully slow because every mutant triggers a full rebuild and full test run. Blood flips that on its head — and Lancet exploits every Blood-native superpower:

- **Symbol-level reachability targeting:** Resolves each function's qualified Blood symbol (`pkg.module.fn`) via `blood map --sig --json` and runs `blood test --fail-fast <symbol>` so unrelated tests in the same file are skipped automatically.
- **Parallel shadow workspaces (`-j N` / `-j auto`):** Runs mutants concurrently across isolated `TempDir` shadow workspaces with warmed `--db` stores via `std.tasks.PoolTasks` and lock-free `Atomic` work stealing. Your working tree is **never modified**.
- **Cone-hash incremental cache:** Uses Blood's exact reaching-test dependency `cone` hashes to cache mutant verdicts under `~/.cache/lancet/`. When you add a test to kill a survivor, only affected functions re-run; untouched functions hit the cache in 0ms.
- **Interactive TUI (`lancet ui`):** Full-screen pure-Blood terminal explorer on `/dev/tty` with filter tabs (`[s]` survivors, `[c]` caught, `[a]` all, `[u]` other), inline red/green diffs, and live **`r` single-mutant re-run**.
- **Built-in MCP server (`lancet mcp`):** Speaks JSON-RPC 2.0 over stdio so AI coding agents can automatically hunt surviving mutants and write targeted tests until your mutation score hits 100%.
- **Zero external dependencies:** Pure `std` Blood (`v0.0.25+`), compiles cleanly offline to a ~1.1 MB native binary.

## Quick start

```sh
# Build the native binary
blood build -o lancet

# Dry-run: list candidate mutations in a Blood project
./lancet list /path/to/blood-project

# Run mutation testing across all CPU cores
./lancet run /path/to/blood-project -j auto

# Open the interactive TUI explorer after running
./lancet ui /path/to/blood-project -j auto

# Mutate only git-modified files and gate CI at 80%
./lancet run . --only-diff --min-score 80

# Emit Markdown (for PR comments) or JSON (for CI/automation)
./lancet run . --markdown
./lancet run . --json
```

## Mutations (10 categories)

Lancet uses a Blood-aware lexer and structural scanner that **never** mutates comments, strings / raw strings, generic `<T>` arguments, unary negation (`-1`), struct rest patterns (`..old`), `assert` / `dbg(...)`, `needs`/`fails`, or `test "..." { ... }` blocks.

| Kind (`--kind`) | Mutations |
|---|---|
| `boundary` | `<` ↔ `<=`, `>` ↔ `>=` |
| `negate` | `==` ↔ `!=`, `<` → `>=`, `<=` → `>`, `>` → `<=`, `>=` → `<` |
| `range` | `for i in 0..n` → `0..=n`, `..=` → `..` |
| `logic` | `&&` ↔ `\|\|` |
| `bool` | `true` ↔ `false` |
| `arith` | `+` ↔ `-`, `*` ↔ `/`, `%` → `*`, `+=` ↔ `-=` |
| `not` | `!expr` → `expr` |
| `cond` | `if cond {` → `if true {` and `if false {` (skips `is` bindings) |
| `pattern` | Non-binding `is .None` ↔ `is .Some(_)`, `is .Ok` ↔ `is .Err(_)` |
| `bitwise` | `<<` ↔ `>>`, `&` ↔ `\|`, `^` → `&` |

## Suppressing equivalent mutants (`// lancet:ignore`)

```blood
// Suppress an entire function
// lancet:ignore-fn
pub fn debug_helper(n: u64) -> u64 { n + 1 }

pub fn example(a: u64, b: u64) -> u64 {
    let cap = a + b // lancet:ignore (trailing comment ignores this line)
    // lancet:ignore[arith] (comment above ignores specific kinds on next line)
    let x = a + 1
    if x < cap { x } else { cap }
}
```

## Project configuration (`lancet.json`)

Place a `lancet.json` file in your project root (or pass `--config PATH`). CLI flags always override config defaults.

```json
{
  "exclude_files": ["generated.blood"],
  "exclude_fns": ["debug_dump"],
  "kinds": ["boundary", "negate", "logic", "arith", "cond"],
  "jobs": 4,
  "timeout_sec": 15,
  "min_score": 80,
  "cache": true,
  "symbol_targeting": true,
  "fail_on_survivor": false
}
```

## Interactive TUI (`lancet ui`)

| Key | Action |
|---|---|
| `j` / `k` or `↓` / `↑` | Move selection |
| `g` / `G` | Jump to top / bottom |
| `s` | Filter: **Survived** only |
| `c` | Filter: **Caught** (killed + timeout) |
| `a` | Filter: **All** |
| `u` | Filter: **Other** (unviable + uncovered) |
| `r` | **Re-run selected mutant live** and refresh score |
| `q` / `Esc` / `Ctrl-C` | Quit and restore terminal |

## MCP Server (`lancet mcp`)

Add Lancet to your coding agent's MCP config:

```json
{
  "mcpServers": {
    "lancet": {
      "command": "/path/to/lancet",
      "args": ["mcp"]
    }
  }
}
```

Exposed tools:
- **`lancet_list`** — Dry-run scan returning candidate mutations for a Blood project/file/function.
- **`lancet_run`** — Run incremental mutation testing (`path`, `file`, `fn_filter`, `kinds`, `limit`, `max_per_fn`, `timeout_sec`, `jobs`, `use_cache`, `only_diff`) and return the mutation score + surviving mutants with inline diffs.

## Development

```sh
blood test
blood check
blood lint
blood build -o lancet
```

## License

MIT
