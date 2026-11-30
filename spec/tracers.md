# DCP Tracers

Status: **Draft `2026-11-27`**.

A **tracer** runs tests and records what happens at changed lines: the values
there, how often each line ran, which calls led to it, and what it printed.
Tracers are per-language adapters behind one interface, in the way DAP has
per-language debug adapters. The DCP server talks to tracers; clients never do.

Examples of tracers this draft has in mind:

| Tracer | Language | Mechanism |
| --- | --- | --- |
| `dcp-python` | Python | `sys.monitoring` (PEP 669) |
| `dcp-js` | JavaScript, TypeScript | V8 inspector protocol, logpoints, source maps |
| `dcp-rust` | Rust | Debugger logpoints via codelldb/lldb, or instrumentation of a copy |
| `dcp-lua` | Lua | `debug.sethook` line hooks |

## 1. Transport

A tracer is a program the server starts. It speaks the DCP base protocol
([base-protocol.md](base-protocol.md) §1–2): JSON-RPC 2.0 over stdio with
`Content-Length` framing. Positions in the tracer protocol are always
zero-based lines and UTF-8 byte columns, as in storage.

The server MAY run several tracer processes at once (one per run). A tracer
MUST handle one `tracer/run` at a time per process unless it announces
`concurrentRuns`.

## 2. Lifecycle and capabilities

### `tracer/initialize`

```ts
interface TracerInitializeParams {
  protocolVersion: string;   // "2026-11-27"
  /** The repository root, read-only for the tracer. */
  root: string;
}

interface TracerInitializeResult {
  protocolVersion: string;
  tracer: { name: string; version: string };
  capabilities: TracerCapabilities;
}

interface TracerCapabilities {
  /** Language ids: "python", "rust". */
  languages: string[];
  /** Test frameworks it can run and name tests for: "pytest", "cargo-test", "vitest". */
  frameworks: string[];
  /** It can list tests and, optionally, which functions each test covers. */
  discover?: { coverage: boolean };
  /** It reports the files each run loaded (storage.md §6.1). */
  dependencies: boolean;
  /** How it attributes output to lines. */
  outputAttribution: 'exact' | 'nearest' | 'none';
  /** It records calls into other processes, and can trace into these languages there. */
  processes?: { detect: boolean; followInto?: string[] };
  /** Environment variables that change its results (seeds, locales). Part of the input hash. */
  relevantEnv: string[];
  /** It reports a toolchain id: "cpython-3.13.1-linux-x86_64". */
  toolchain: string;
  concurrentRuns?: boolean;
}
```

`tracer/shutdown` and `$/cancelRequest` behave as in LSP. On cancel, the
tracer MUST stop the test process tree and answer the run with status
`error` and reason `cancelled`.

## 3. Requests

### `tracer/discover`

Lists tests, and (if `discover.coverage`) which functions each one reaches.
The server uses this to choose tests: it runs only tests whose coverage
touches a changed function.

```ts
interface DiscoverParams {
  worktree: string;
  /** Changed functions, so a tracer can answer for these alone. */
  functions?: FunctionRef[];
}

interface DiscoverResult {
  tests: { id: string; file?: string }[];
  /** test id → anchors of the functions it reached. Only with discover.coverage. */
  coverage?: Record<string, string[]>;
}
```

A tracer MAY compute coverage by running the tests once with a cheap
function-entry hook. A server SHOULD cache coverage by input hash, as for any
other fact.

### `tracer/run`

Runs one test, once, on one side, watching the given lines. Events stream as
`tracer/event` notifications; the response comes when the run ends.

```ts
interface TraceRunParams {
  run: string;                      // run id, chosen by the server (storage.md §6.2)
  side: 'base' | 'head';
  attempt: number;
  /** A worktree checked out at that side's commit. Never shared between sides. */
  worktree: string;
  test: string;
  /** The command, with "{test}" replaced by the tracer. */
  command?: string[];
  /** Only these variables; values are already filtered to `relevantEnv` and the allowlist. */
  env: Record<string, string>;
  timeoutMs: number;

  /** The changed lines to record. */
  watch: WatchPoint[];
  /** Functions to record calls of: changed ones and the unchanged ones that may connect them. */
  functions: FunctionRef[];

  limits: TraceLimits;
  /** Redaction rules, applied by the tracer before an event leaves it (security.md §4). */
  redaction: RedactionRules;
}

interface WatchPoint {
  anchor: string;
  path: string;
  line: number;            // zero-based, in the worktree's file
  /** Names to capture. Absent: the names the line reads and writes, as the tracer finds them. */
  names?: string[];
  /** A probe is an unchanged line watched on both sides, for divergence (§5). */
  probe?: boolean;
}

interface FunctionRef {
  anchor: string;          // anchor of the definition line
  path: string;
  line: number;
  name: string;
  changed: boolean;
}

interface TraceLimits {
  reprBytes: number;            // 256
  valuesPerExecution: number;   // 16
  executionsHead: number;       // keep the first 20 executions of a line
  executionsTail: number;       // and the last 5
  outputChunkBytes: number;     // 8192
  outputBytes: number;          // 1 MiB
}

interface TraceRunResult {
  status: 'passed' | 'failed' | 'error' | 'timeout' | 'skipped';
  reason?: string;
  durationMs: number;
  /** Every source file the run loaded, with its blob (from the worktree's index). */
  deps?: [string, string][];
  toolchain: string;
  /** Executions per watched anchor, including ones not sent because of limits. */
  counts: Record<string, number>;
  omitted?: Record<string, number>;
}
```

## 4. Event model

```ts
interface TraceEventParams {
  run: string;
  events: TraceEvent[];   // a tracer SHOULD batch events
}

type TraceEvent = Exec | Enter | Leave | Output | Spawn | Raise;

/** Every event has a seq: its position in the run, strictly increasing. */
interface Base { seq: number }

/** A watched line finished running. */
interface Exec extends Base {
  kind: 'exec';
  anchor: string;
  /** 1-based: the line's nth execution in this run. */
  iteration: number;
  /** The frame it ran in, as an id unique in the run. */
  frame: string;
  values: { name: string; repr: string; type?: string; access: 'read' | 'write';
            truncatedFrom?: number; redacted?: string }[];
}

/** A watched function was called. */
interface Enter extends Base {
  kind: 'enter';
  function: string;        // FunctionRef anchor, or a name for unwatched code
  frame: string;
  parentFrame: string | null;
  edge: 'call' | 'deferred';
}

interface Leave extends Base {
  kind: 'leave';
  frame: string;
  /** The return value, as a value record named "return". */
  returned?: { repr: string; type?: string; truncatedFrom?: number; redacted?: string };
}

/** Bytes written to stdout or stderr. */
interface Output extends Base {
  kind: 'output';
  stream: 'stdout' | 'stderr';
  text: string;
  by?: { anchor: string; seq: number; attribution: 'exact' | 'nearest' };
  /** Set when another process wrote it. */
  process?: string;
  truncatedFrom?: number;
}

/** The test started another process. */
interface Spawn extends Base {
  kind: 'spawn';
  process: string;         // id unique in the run
  command: string[];       // redacted
  parentFrame: string | null;
  traced: boolean;
}

/** An exception or panic passed through a watched line. */
interface Raise extends Base {
  kind: 'raise';
  anchor: string;
  iteration: number;
  text: string;            // redacted and capped
}
```

### 4.1 When values are captured

- An `exec` event is sent when a watched line **finishes**: when the next line
  in the same frame starts, the frame returns, or an exception leaves it.
- Names the line **writes** are captured after it ran. Names it only
  **reads** are captured as they were when it ran (the same, unless the line
  changed them through an alias).
- For a line that returns, the return value is a value named `return`.
- A tracer MUST NOT evaluate expressions that may run user code with side
  effects (property getters, `__repr__` that does I/O) unless it isolates them.
  It SHOULD use a safe, bounded repr and fall back to `<type at depth>` text.
- A line split across several physical lines is watched at its first line.

### 4.2 Loops and repeated executions

- Each execution of a watched line is its own `exec` event, with `iteration`
  counting up from 1 per run per anchor. A line in a loop that turns three
  times has iterations 1, 2 and 3.
- After `executionsHead` executions of one line, the tracer stops sending
  events for it, but keeps counting; it then keeps the last `executionsTail`
  in a ring buffer and sends them when the run ends. `counts` and `omitted`
  in the result say how many there were in all.
- Repeated calls from the same parent frame to the same function are merged
  into one call-tree node by the server, with a `count` (×3). The tracer still
  reports each `enter`.
- Recursion is reported as is. The server cuts deep recursion when it builds
  call trees.

### 4.3 Output attribution

- **Exact**: at the moment of a write, the tracer looks at the call stack and
  finds the innermost frame that is running a watched line. The output is
  attributed to that line's current execution (its `seq` is the `exec` event
  that line will produce, which the tracer reserves when the line starts).
- **Nearest**: the output is attributed to the last `exec` event before the
  write, in the same thread. Cheaper, and right for most single-threaded
  tests.
- Output from code with no watched line on the stack (the test runner's own
  output) has no `by`.
- Output from another process is attributed to the line that spawned it,
  `nearest`, and carries `process`.
- Tracers SHOULD capture at the file-descriptor level as well as at the
  language's stream objects, so that output from native code is not lost.
  Output MUST be decoded as UTF-8 with invalid bytes replaced.

### 4.4 Threads and async code

- `frame` ids are unique across threads. A `deferred` edge records that the
  runtime ran a function later (a callback, a task on an event loop, a timer),
  with the frame that scheduled it as `parentFrame` when the tracer can tell.
- `seq` is a total order over the run, as the tracer observed it. For
  concurrent threads this order is one possible interleaving, not the only
  one.

## 5. Before and after

With the `beforeAfter` capability the server runs each selected test on base
and on head, in **separate worktrees**, and compares them.

### 5.1 Pairing lines

Removed lines exist only on base, added lines only on head. The server pairs
them, so that a head line can show what its counterpart did before:

- **replaced**: in a hunk that removes *r* lines and adds *a*, the *n*th added
  line pairs with the *n*th removed line while both exist; extra added lines
  pair with the first removed line. (A server MAY use a smarter, per-language
  pairing, and MUST still report the pairing kind.)
- **moved**: a line removed in one place and added unchanged elsewhere.
- **unchanged**: an unchanged line in or next to a changed function, watched
  on both sides as a **probe**. Probes are what divergence is measured on.

A server SHOULD place probes at: the first line of each changed function, each
call site of a changed function, and each `return` in a changed function that
is unchanged.

### 5.2 First divergence

For one test, take the attempt-1 runs of base and head. Walk both event
streams in `seq` order, keeping only probe executions, calls of watched
functions and their return values, output and raises. Events attributed to
changed lines are left out: they exist on one side only by construction, and
are compared through pairing (§5.1) instead. The **first divergence** is the
first point where what is left differs:

| Kind | Differs when |
| --- | --- |
| `value` | The same probe, or the return of the same watched function call, at the same iteration, has a different repr for the same name. |
| `path` | The next probe or call differs (head took a different branch, or called something else). |
| `output` | The next output chunk differs in text. |
| `raised` | One side raised at this point and the other did not. |
| `result` | Nothing above differed, but the test's status differs. |

Values marked unstable on either side (§6) are skipped: they are not evidence
of a change. If the only differences are unstable ones, the divergence is
reported with `unstable: true`.

This follows Collector-Sahab, which aligns runtime states of the two
versions at matched lines and reports state differences next to the diff.

A head line is marked as **differs** (the `differs` list of `dcp/divergence`)
when its own values differ from its paired base line's at the same iteration,
or when it lies on the head side of the first divergence's path change.

## 6. Flakiness

Recordings are only useful if they are repeatable. A server SHOULD run each
selected test **2 or 3 times per side** (configurable; `lineValues.attempts`).

- For each anchor, iteration and name, the server compares `repr` across
  attempts. A value that differs is **unstable**. An execution with an
  unstable value has `stable: false`.
- A line whose run count differs across attempts has all its executions marked
  unstable.
- A test whose status differs across attempts is **flaky**. Its runs are kept
  and reported; findings SHOULD say so.
- Tracers SHOULD reduce noise at the source: fixed hash seeds
  (`PYTHONHASHSEED`), fixed time zone and locale, and reprs that leave out
  memory addresses where the language allows. Each such setting MUST be listed
  in `relevantEnv` so that it is part of the input hash.
- A tracer MUST NOT hide a difference by rewriting values (for example by
  replacing timestamps). Marking a value unstable is the only allowed
  treatment.

## 7. Sandboxing

A run executes code from the changeset. The server MUST NOT start a run
unless the repository is trusted (`trust.runCode`). Servers SHOULD run tracers
inside a sandbox; see [security.md §3](security.md#3-running-code) for the
requirements. A tracer MUST work when started with no network access, a
read-only repository, a writable scratch directory, and only the environment
variables it was given.

## 8. Per-language notes (non-normative)

### Python (`dcp-python`)

- Use `sys.monitoring` (PEP 669, Python 3.12+). Register `LINE` events only on
  the code objects that hold watched lines (`set_local_events`), so the rest
  of the program runs at full speed. Use `PY_START`/`PY_RETURN` on watched
  functions for `enter`/`leave`.
- `LINE` fires when a line starts, so values for line *n* are captured at the
  next `LINE` or `PY_RETURN` in that frame. Locals come from the frame
  (`sys._getframe`), reprs from a bounded `reprlib.Repr`.
- Older Pythons: fall back to `sys.settrace` with per-frame local tracing,
  which is slower.
- Output: wrap `sys.stdout`/`sys.stderr` for exact attribution, and capture
  fds 1 and 2 for native code.
- Tests: pytest node ids (`tests/test_cart.py::test_total`). Coverage for
  discovery: `sys.monitoring` `PY_START` events alone.
- Dependencies: `sys.modules` file paths at the end of the run, plus
  `uv.lock`/`poetry.lock`/`requirements*.txt`.

### JavaScript and TypeScript (`dcp-js`)

- Use the V8 inspector (`node --inspect-brk`, or the `inspector` module).
  Set logpoints: breakpoints whose condition records locals and returns
  `false`, so execution never stops.
- Map TypeScript lines through source maps; anchors are always on the source
  file, never the emitted one.
- `Runtime.consoleAPICalled` includes a stack trace, which gives exact output
  attribution for `console.*` at no extra cost. Raw `process.stdout.write`
  needs a wrapper.
- Tests: vitest, jest and `node:test` ids. Async functions produce `deferred`
  edges from the inspector's async stack traces.

### Rust (`dcp-rust`)

Two strategies, both allowed:

1. **Debugger logpoints** via codelldb or lldb: build tests in the debug
   profile, set breakpoints at watched lines, read locals with the
   debugger's Rust pretty-printers, continue. No source change; values may be
   `<optimized out>` if a profile enables optimisation.
2. **Instrumentation of a copy**: copy the crate into a scratch worktree,
   insert trace calls after watched statements (parsing with a Rust parser),
   build and run, and map lines back through the copy's line map. Values use
   `Debug`, so types without it report only their type name. The original
   worktree is never edited.

- Run with `--test-threads=1 --nocapture` for attribution; libtest otherwise
  captures and reorders output.
- Tests: `cargo test` names (`cart::tests::total_never_negative`).
  Dependencies: the crate's source files plus `Cargo.lock`, or the head tree
  when unsure.

### Lua (`dcp-lua`)

- Use `debug.sethook` with a line hook, filtered early by source and line.
  Read values with `debug.getlocal` and `debug.getupvalue`.
- For Neovim plugins, run tests in headless Neovim (for example with busted or
  a plenary-style runner). `vim.schedule` callbacks are `deferred` edges.
- Output: wrap `print` and `io.write`; in Neovim also `vim.notify`.

### Others

Go (Delve), the JVM (JDI), .NET (the debugger API) and Ruby (`TracePoint`)
fit the same interface. A tracer for a language with no debugger API MAY use
instrumentation of a copy.

## Open questions

1. **Value capture semantics.** "Values after the line finishes" is simple, but
   a line like `x = f(x)` loses the old `x`. Should reads be captured before
   the line runs, as a separate field?
2. **Tracer reuse.** Starting one process per run is simple and isolates runs.
   It may be too slow for Rust (build per worktree). Should a tracer be able
   to keep a built worktree warm between runs?
3. **Exact attribution cost.** Walking the stack on every write may be costly
   for chatty tests. Should `exact` be per run, chosen by the server?
4. **Concurrency.** For multi-threaded or multi-process tests, `seq` is one
   interleaving. Is that enough for divergence, or should events carry a
   thread id and divergence be computed per thread?
5. **Pairing.** The positional pairing rule in §5.1 is crude for rewritten
   code. A per-language, AST-based pairing would be better; how much of it
   should be specified?
