# DCP Messages

Status: **Draft `2026-11-27`**.

This document defines every DCP request and notification. Types are written
in TypeScript, as in the LSP specification. Base types (`Range`, `Position`,
`DocumentUri`, `ProgressToken`, `WorkDoneProgressParams`,
`PartialResultParams`) are LSP's. `GitSha`, `Timestamp` and
`ProtocolVersion` are defined in [base-protocol.md](base-protocol.md#21-base-types).

## Method index

| Method | Direction | Kind | Capability |
| --- | --- | --- | --- |
| [`dcp/review`](#dcpreview) | client → server | request | (always) |
| [`dcp/close`](#dcpclose) | client → server | notification | (always) |
| [`dcp/focus`](#dcpfocus) | client → server | notification | (always) |
| [`dcp/didChangeHead`](#dcpdidchangehead) | client → server | notification | (always) |
| [`dcp/changesetMoved`](#dcpchangesetmoved) | server → client | notification | (always) |
| [`dcp/dataChanged`](#dcpdatachanged) | server → client | notification | client `dataChanged` |
| [`dcp/invalidate`](#dcpinvalidate) | client → server | request | (always) |
| [`dcp/save`](#dcpsave) | client → server | request | `storage.write` |
| [`dcp/story`](#dcpstory) | client → server | request | `story` |
| [`dcp/callTree`](#dcpcalltree) | client → server | request | `callTree` |
| [`dcp/explain`](#dcpexplain) | client → server | request | `explanations` |
| [`dcp/ask`](#dcpask) | client → server | request | `explanations.ask` |
| [`dcp/runs`](#dcpruns) | client → server | request | `lineValues` or `runCounts` |
| [`dcp/lineValues`](#dcplinevalues) | client → server | request | `lineValues` |
| [`dcp/runCounts`](#dcpruncounts) | client → server | request | `runCounts` |
| [`dcp/output`](#dcpoutput) | client → server | request | `output` |
| [`dcp/annotate`](#dcpannotate) | client → server | request | `annotate` |
| [`dcp/divergence`](#dcpdivergence) | client → server | request | `beforeAfter.divergence` |
| [`dcp/diagram`](#dcpdiagram) | client → server | request | `diagrams` |
| [`dcp/findings`](#dcpfindings) | client → server | request | `findings` |
| [`dcp/testHints`](#dcptesthints) | client → server | request | `testHints` |

A request for a capability the server did not announce MUST fail with
`CapabilityNotSupported`.

---

## 1. Common types

### 1.1 Changesets and files

```ts
/** A changeset: always full commit SHAs, never branch names. */
interface ChangesetId {
  base: GitSha;
  head: GitSha;
}

type Side = 'base' | 'head';

/** A file on one side of the changeset. */
interface FileRef {
  /** Path relative to the repository root, with "/" separators. */
  path: string;
  side: Side;
  /** The git blob SHA of the file's content on that side. */
  blob: GitSha;
}
```

### 1.2 Anchors and locations

```ts
/**
 * A content anchor's id: "a" followed by 16 lowercase hex digits. It is
 * derived from the anchor's blob and line range (storage.md §4), so the same
 * place always has the same id, on every machine.
 */
type AnchorId = string;

/** A place in the code, as the client sees it. */
interface CodeLocation {
  anchor: AnchorId;
  path: string;
  side: Side;
  blob: GitSha;
  /** In the negotiated position encoding. */
  range: Range;
}
```

A changed line is identified by its `AnchorId`. A client MAY treat anchor ids
as opaque. A client that caches data across sessions SHOULD key it by anchor
id, because anchor ids survive rebases that leave a file unchanged.

### 1.3 Provenance

```ts
type ProvenanceKind = 'observed' | 'derived' | 'predicted' | 'authored';

interface Provenance {
  kind: ProvenanceKind;
  /** The tracer, explainer, agent or analyser that produced this. */
  producer: ProducerInfo;
  created: Timestamp;

  /** For claims written by a model. */
  model?: string;
  /** For claims written from a prompt: which prompt, and which version. */
  prompt?: { id: string; version: string; hash?: string };
  /** For claims: a free-text style the reader asked for, if any. */
  style?: string;

  /** For facts: the hash of the inputs that produced it (storage.md §6). */
  inputHash?: string;
  /** For observed facts: the runs it was recorded from. */
  runs?: RunId[];
}
```

`ProducerInfo` is defined in [base-protocol.md](base-protocol.md#52-server-capabilities).

Rules:

- Every `LineValues`, `Explanation`, `Story`, `Group`, `CallTree`,
  `CallNode`, `Finding` and `Diagram` MUST carry provenance (a node MAY
  inherit its tree's).
- A server MUST NOT return a `predicted` value for a line that has at least one
  `observed` execution in the requested runs.
- A client MUST show `predicted` values so that they cannot be mistaken for
  `observed` ones.

### 1.4 Text

```ts
interface Text {
  kind: 'plaintext' | 'markdown';
  value: string;
}
```

Short fields (`gist`, `title`) are always plain text on one line. Long fields
(`detail`) are `Text` in a format the client listed in
`explanations.markup`. All text from producers is untrusted; see
[security.md §5](security.md#5-untrusted-text).

### 1.5 Status

```ts
/**
 * - ready: the data is here.
 * - pending: it is being generated; expect dcp/dataChanged.
 * - failed: generation failed; `reason` says why.
 * - notRun: nothing was run to get it (no tracer, no trust, disabled).
 * - none: there is no such data (for example, no test reaches the line).
 */
type ItemStatus = 'ready' | 'pending' | 'failed' | 'notRun' | 'none';

interface StatusInfo {
  status: ItemStatus;
  /** A short machine-readable reason, e.g. "untrusted", "noTracer", "timeout". */
  reason?: string;
  message?: string;
}
```

### 1.6 Runs and executions

```ts
/** A run's id: unique inside its changeset, e.g. "r-head-3f9a-1". */
type RunId = string;

interface Run {
  id: RunId;
  /** The test's id as the test runner names it, e.g. "tests/test_cart.py::test_total". */
  test: string;
  side: Side;
  /** 1-based attempt number; tests run 2-3 times to find unstable values. */
  attempt: integer;
  status: 'passed' | 'failed' | 'error' | 'timeout' | 'skipped' | 'running';
  durationMs?: integer;
  /** The command that ran, after redaction. */
  command?: string[];
  inputHash: string;
  producer: ProducerInfo;
  started: Timestamp;
}

/** One time a watched line ran, inside one run. */
interface ExecutionRef {
  run: RunId;
  /** The event's sequence number in the run: orders events in run order. */
  seq: integer;
}
```

---

## 2. Changeset lifecycle

### `dcp/review`

Opens a changeset. The server resolves the revisions, computes the hunks,
loads any data stored under `refs/dcp/<head>`, and starts generation.

```ts
interface ReviewParams extends WorkDoneProgressParams {
  /** Any revision git can resolve: "origin/main", a SHA, "HEAD~3". */
  base: string;
  head: string;
  /** Limit the changeset to these paths (prefixes). */
  paths?: string[];
  options?: ReviewOptions;
}

interface ReviewOptions {
  /** Run tracers. Default: true if the repository is trusted. */
  trace?: boolean;
  /** Run base too, for before/after (needs beforeAfter). Default true when supported. */
  beforeAfter?: boolean;
  /** Attempts per test per side. Default: the server's `lineValues.attempts`. */
  attempts?: integer;
  /** Only these tests. Default: tests that cover changed functions. */
  tests?: string[];
  /** Generate explanations. Default true. */
  explain?: boolean;
  /** How the reader wants things explained, in their own words. */
  style?: string;
  /** Do not read stored data; generate fresh. Default false. */
  ignoreStored?: boolean;
}

interface ReviewResult {
  changeset: ChangesetId;
  files: ChangedFile[];
  /** What is available now, by data kind. */
  available: {
    story: StatusInfo;
    callTree: StatusInfo;
    explanations: StatusInfo;
    lineValues: StatusInfo;
    runCounts: StatusInfo;
    output: StatusInfo;
  };
  /** The commit under refs/dcp/<head> the data was loaded from, if any. */
  stored?: GitSha;
}

interface ChangedFile {
  path: string;
  /** For a rename: the path on the base side. */
  basePath?: string;
  change: 'added' | 'modified' | 'deleted' | 'renamed';
  baseBlob?: GitSha;
  headBlob?: GitSha;
  /** The language id, if known ("python", "rust", "typescript"). */
  language?: string;
  /** A binary or generated file DCP does not look inside. */
  skipped?: 'binary' | 'generated' | 'tooLarge';
  hunks: Hunk[];
}

interface Hunk {
  /** Stable id: "h" + 16 hex digits, derived from both sides' anchors. */
  id: string;
  /** Removed lines, if any. */
  base?: CodeLocation;
  /** Added lines, if any. */
  head?: CodeLocation;
  /** The anchor id of each changed line, base lines first, in line order. */
  lines: AnchorId[];
}
```

Opening a changeset that is already open returns the same result. A server
MAY hold several changesets open at once.

### `dcp/close`

Notification. The client no longer needs the changeset. The server MAY stop
generation for it. Data already generated MUST still be stored.

```ts
interface CloseParams {
  changeset: ChangesetId;
  /** Stop background generation too. Default false: finish and store. */
  cancel?: boolean;
}
```

### `dcp/focus`

Notification. Tells the server what the reader is looking at, so it can
generate that first. A server SHOULD raise the priority of the focused file,
then the focused group. Focus is a hint only.

```ts
interface FocusParams {
  changeset: ChangesetId;
  path?: string;
  side?: Side;
  range?: Range;
  group?: GroupId;
}
```

### `dcp/didChangeHead`

Notification. The head of an open changeset moved (a new commit, an amend, a
rebase). The server re-anchors stored data (storage.md §5), keeps all facts
and claims whose inputs did not change, and starts generation for the rest.

```ts
interface DidChangeHeadParams {
  changeset: ChangesetId;
  /** The new head revision. */
  head: string;
  /** A new base, if it moved too (for example after a rebase onto main). */
  base?: string;
  /** Old → new commit pairs from a rewrite, as git's post-rewrite hook gives them. */
  rewritten?: { from: GitSha; to: GitSha }[];
}
```

### `dcp/changesetMoved`

Notification, server → client. Sent after `dcp/didChangeHead` once the new
changeset is open. Requests with the old id then fail with `StaleHead`.

```ts
interface ChangesetMovedParams {
  from: ChangesetId;
  to: ChangesetId;
  /** The new files and hunks. */
  files: ChangedFile[];
  /** Claims that could not be re-anchored, and were dropped. */
  orphaned?: integer;
}
```

### `dcp/dataChanged`

Notification, server → client. New data is ready, or data changed. The client
SHOULD ask again for what it shows. Sent only if the client set
`dataChanged`. A server SHOULD batch these (no more than about 4 per second).

```ts
type DataKind = 'story' | 'callTree' | 'explanations' | 'lineValues' | 'runCounts'
  | 'output' | 'divergence' | 'diagrams' | 'findings' | 'testHints';

interface DataChangedParams {
  changeset: ChangesetId;
  kinds: DataKind[];
  /** Limit to these files; absent means any. */
  paths?: string[];
  /** Limit to these groups; absent means any. */
  groups?: GroupId[];
  /** True when generation of every kind for this changeset has finished. */
  complete?: boolean;
}
```

### `dcp/invalidate`

Request. Throws data away and regenerates it. Facts are regenerated only if
their inputs changed, unless `force` is set. Pinned claims are regenerated
only with `claims: true`.

```ts
interface InvalidateParams {
  changeset: ChangesetId;
  kinds: DataKind[];
  paths?: string[];
  tests?: string[];
  /** Regenerate facts even when their input hash is unchanged (for flaky data). */
  force?: boolean;
  /** Also regenerate pinned claims (explanations, predicted values). */
  claims?: boolean;
  /** A new style for regenerated claims. */
  style?: string;
}

type InvalidateResult = null;
```

### `dcp/save`

Request. Writes what has been generated so far to `refs/dcp/<head>` (and
`refs/dcp-trace/<head>` for traces) in the DCP store (storage.md §2). Servers
SHOULD save on their own as generation completes; this request forces it.

```ts
interface SaveParams {
  changeset: ChangesetId;
}

interface SaveResult {
  /** The ref and commit written. */
  ref: string;
  commit: GitSha;
  traceRef?: string;
  traceCommit?: GitSha;
}
```

DCP does not push. Pushing is the user's choice (see
[security.md §4](security.md#4-sharing-traces)).

---

## 3. Core data

### `dcp/story`

Request. The changeset's story: a gist, and its groups in reading order.

```ts
interface StoryParams extends WorkDoneProgressParams {
  changeset: ChangesetId;
}

type GroupId = string;  // "g" + digits, unique in the story
type StepId = string;   // "s" + digits, unique in the story

interface Story {
  changeset: ChangesetId;
  /** The whole change, in one line. */
  gist: string;
  detail?: Text;
  groups: Group[];
  /** Changed files in no group (generated files, lockfiles). Shown last. */
  ungrouped: string[];
  status: StatusInfo;
  provenance: Provenance;
}

interface Group {
  id: GroupId;
  /** 0-based reading position. Groups are returned sorted by it. */
  order: integer;
  /** How the order was decided. */
  orderBasis: 'run' | 'dependency' | 'authored';
  /** A few words: "Cap the discount". */
  title: string;
  /** One line: what this group does and why. */
  gist: string;
  detail?: Text;
  /** Groups that must be read (or run) before this one. */
  dependsOn: GroupId[];
  hunks: string[];
  steps: Step[];
  /** Summary counts so a client can mark a group without fetching more. */
  summary: {
    changedLines: integer;
    /** Changed lines that no test ran (run count 0). */
    untested: integer;
    /** Changed lines that behave differently than on base (beforeAfter). */
    differs?: integer;
  };
  provenance: Provenance;
}

interface Step {
  id: StepId;
  /** 0-based position inside the group: run order where known. */
  order: integer;
  /** The function or region: "total()". */
  name: string;
  /** The whole changed region. */
  location: CodeLocation;
  /**
   * The step's changed lines, in run order: by first execution, then lines
   * that never ran, in line order. A client steps through these with "next
   * changed line".
   */
  lines: AnchorId[];
  /** The node of the group's call tree that this step is. */
  node?: NodeId;
}
```

A story's structure (groups, steps, order) MAY be `derived` while its text is
`predicted`. In that case the `Story` provenance is that of the text, and
`orderBasis` says how the order was found. When an `authored` story exists, a
server SHOULD return it in preference to a `predicted` one.

### `dcp/callTree`

Request. For one group, how its steps are reached: an indented stack.

```ts
interface CallTreeParams extends WorkDoneProgressParams {
  changeset: ChangesetId;
  group: GroupId;
  /** Which side's runs to build it from. Default "head". */
  side?: Side;
  /** Include unchanged context nodes. Default true. */
  context?: boolean;
}

type NodeId = string;

interface CallTree {
  group: GroupId;
  side: Side;
  /**
   * The roots, in run order: usually tests or other entry points (a command,
   * a request handler). Children are also in run order: by first call.
   */
  roots: CallNode[];
  status: StatusInfo;
  provenance: Provenance;
}

interface CallNode {
  id: NodeId;
  /** "checkout()", "git status", "test_total_never_negative". */
  name: string;
  kind: 'test' | 'entry' | 'function' | 'process' | 'external';
  /** This function's body is changed by the changeset. */
  changed: boolean;
  /** Unchanged; shown only to connect changed nodes. */
  context: boolean;
  /**
   * How the parent reaches this node:
   * - call: a direct call.
   * - deferred: the runtime runs it later (callback, event loop, queue, timer).
   * - process: another process (a child process, a service, a database).
   */
  edge: 'call' | 'deferred' | 'process';
  /** How many times the parent called this node, per call of the parent. 3 means "×3". */
  count?: integer;
  /** If the count differs between the parent's calls: the smallest and largest. */
  countRange?: [integer, integer];
  location?: CodeLocation;
  /** For kind "process": what we know of it. */
  process?: { command?: string; pid?: integer; traced: boolean };
  /** The story step this node is, if it is one. */
  step?: StepId;
  /** How many output chunks this node and its children wrote. */
  outputChunks?: integer;
  /** Overrides the tree's provenance (an observed tree may hold derived nodes). */
  provenance?: Provenance;
  children: CallNode[];
}
```

Rules:

- A call tree MUST include every changed function in the group that ran, and
  enough context nodes to connect each one to a root.
- Repeated calls with the same callee from the same parent MUST be merged into
  one node with a `count`. Recursion is shown to a depth the server chooses,
  then cut with a node of kind `function` named `…` and `context: true`.
- A node of `edge: "process"` that the server could not trace into has
  `process.traced: false` and no children.
- When no run reaches the group, the tree is `derived` (static) and its
  `count`s are absent.

### `dcp/explain`

Request. Explanations of hunks and lines, as pinned claims.

```ts
interface ExplainParams extends WorkDoneProgressParams, PartialResultParams {
  changeset: ChangesetId;
  /** A file to explain. */
  path?: string;
  /** Or specific anchors (lines or hunks). */
  anchors?: AnchorId[];
  /** "gist" alone is cheaper; "detail" includes it. Default "gist". */
  level?: 'gist' | 'detail';
  /** Generate now if missing. Default true. If false, return only what exists. */
  generate?: boolean;
}

type ClaimId = string;  // "c" + 16 hex digits

interface Explanation {
  id: ClaimId;
  target: ExplanationTarget;
  /** One line, plain text, no full stop: "cap the discount at the subtotal". */
  gist: string;
  /** For a line that replaced code: what that code did before, in one line. */
  before?: string;
  /** Two or three sentences, or more. Only with level "detail". */
  detail?: Text;
  status: StatusInfo;
  provenance: Provenance;
}

type ExplanationTarget =
  | { kind: 'hunk'; hunk: string; location: CodeLocation }
  | { kind: 'line'; location: CodeLocation }
  | { kind: 'group'; group: GroupId }
  | { kind: 'changeset' };
```

Several explanations MAY exist for one target (two explainers, or an authored
one and a predicted one). The server returns them all, `authored` first, then
newest first. A client SHOULD show the first and MAY offer the rest.

### `dcp/ask`

Request. A free-text question about one location. The answer is a claim; a
server MAY store it. Needs `explanations.ask`.

```ts
interface AskParams extends WorkDoneProgressParams {
  changeset: ChangesetId;
  location: CodeLocation;
  question: string;
  style?: string;
}

type AskResult = Explanation;  // target is the line; the answer is in `detail`
```

### `dcp/runs`

Request. The runs recorded for a changeset. Line values and output refer to
runs by id; this request says what each id is.

```ts
interface RunsParams {
  changeset: ChangesetId;
  side?: Side;
  test?: string;
}

type RunsResult = Run[];
```

### `dcp/lineValues`

Request. Values at changed lines, per execution, per run.

```ts
interface LineValuesParams extends WorkDoneProgressParams, PartialResultParams {
  changeset: ChangesetId;
  /** A file, and optionally a range in it. */
  path?: string;
  side?: Side;
  range?: Range;
  /** Or specific lines. */
  anchors?: AnchorId[];
  /** Only these runs, or only these tests. Default: every head run, plus base runs with beforeAfter. */
  runs?: RunId[];
  tests?: string[];
  /** The most executions to return per line per run. Default 20. */
  maxExecutions?: integer;
  /** Also return the paired base values for head lines (needs beforeAfter). Default true when supported. */
  before?: boolean;
}

interface LineValues {
  location: CodeLocation;
  status: StatusInfo;
  executions: Execution[];
  /** Executions left out by maxExecutions or by the stored cap, per run. */
  omitted?: { run: RunId; count: integer }[];
  /** Only when no observed execution exists. */
  predicted?: PredictedValues;
  /** With beforeAfter: the base lines this head line is paired with, and their values. */
  before?: BeforeValues;
}

interface Execution extends ExecutionRef {
  /** 1-based: this is the nth time the line ran in this run. */
  iteration: integer;
  /** The call tree node this ran under, if known. */
  node?: NodeId;
  values: Value[];
  /**
   * False when another attempt of the same test, at the same iteration, saw
   * different values. Absent when only one attempt ran.
   */
  stable?: boolean;
  /** An exception or panic passed through this line at this execution. */
  raised?: string;
}

interface Value {
  /** A variable, an expression, or "return". */
  name: string;
  /** The value in the language's own notation, cut to the size limit. */
  repr: string;
  type?: string;
  /** Whether the line reads this name or writes it. */
  access?: 'read' | 'write';
  /** repr was cut; this is its full length in bytes. */
  truncatedFrom?: integer;
  /** The value was hidden by a redaction rule; `repr` is "[redacted]". */
  redacted?: string;
  /** This value differed between attempts. */
  unstable?: boolean;
}

interface PredictedValues {
  /** When the prediction applies: "after the first run of this line". */
  when?: string;
  values: Value[];
  provenance: Provenance;  // kind is always "predicted"
}

interface BeforeValues {
  /** The base lines this line is paired with (see tracers.md §5). */
  pairedWith: CodeLocation[];
  pairing: 'replaced' | 'moved' | 'unchanged';
  executions: Execution[];
}
```

Rules:

- `executions` MUST be sorted by `run`, then `seq`.
- A server MUST NOT return values for a line from runs of the other side,
  except in `before`.
- `status.status` is `none` with `reason: "untested"` when no run reached the
  line. This is the same fact `dcp/runCounts` reports as 0.

### `dcp/runCounts`

Request. How many times each changed line ran.

```ts
interface RunCountsParams {
  changeset: ChangesetId;
  path?: string;
  /** Default "head". */
  side?: Side;
}

interface RunCountsResult {
  lines: RunCount[];
  /** Totals for the request, for a summary. */
  summary: { changedLines: integer; ran: integer; untested: integer; notRun: integer };
}

interface RunCount {
  location: CodeLocation;
  /**
   * - ran: at least one run executed it.
   * - untested: tests ran, and none reached it. A first-class warning.
   * - notRun: no tests ran for it (no tracer, no trust, disabled, failed).
   */
  status: 'ran' | 'untested' | 'notRun';
  reason?: string;
  /** Executions summed over attempt 1 of every test, so attempts do not multiply counts. */
  total: integer;
  byTest: { test: string; count: integer }[];
}
```

A client MUST NOT show `notRun` as untested: one means "no test reaches
this", the other "we did not look".

### `dcp/output`

Request. Output chunks, linked both ways to the lines that wrote them.

```ts
interface OutputParams extends WorkDoneProgressParams, PartialResultParams {
  changeset: ChangesetId;
  /** Output written by these lines (code → output). */
  anchors?: AnchorId[];
  /** Or by one execution. */
  execution?: ExecutionRef;
  /** Or all output of these runs, in order (output → code). */
  runs?: RunId[];
  /** Only these streams. Default both. */
  streams?: ('stdout' | 'stderr')[];
  /** The most chunks to return. Default 200. */
  limit?: integer;
  /** Continue after this chunk (from a previous result). */
  after?: ExecutionRef;
}

interface OutputChunk extends ExecutionRef {
  stream: 'stdout' | 'stderr';
  /** The text, UTF-8, with invalid bytes replaced. Control sequences kept as written. */
  text: string;
  /** The line that wrote it, and the execution of that line. */
  writtenBy?: {
    location: CodeLocation;
    execution: ExecutionRef;
    /**
     * - exact: a watched line was on the call stack at the write.
     * - nearest: the last watched line that ran before the write.
     */
    attribution: 'exact' | 'nearest';
  };
  /** The process that wrote it, when not the test's own. */
  process?: NodeId;
  truncatedFrom?: integer;
  redacted?: string[];
}

type OutputResult = OutputChunk[];
```

A chunk's own `seq` orders it among the run's other events, so a client can
interleave output with executions. A chunk with no `writtenBy` came from code
DCP did not watch (for example the test runner's own banner).

### `dcp/annotate`

Request. A coding agent (or a person through a tool) records `authored`
claims. The server stores them as pinned claims with provenance `authored`.
See [explainers.md §4](explainers.md#4-authored-data).

```ts
interface AnnotateParams {
  changeset: ChangesetId;
  author: ProducerInfo;
  /** A story as the author intended it. Groups name their hunks. */
  story?: { gist: string; groups: { title: string; gist: string; detail?: Text; hunks: string[] }[] };
  explanations?: {
    target: ExplanationTarget;
    gist: string;
    before?: string;
    detail?: Text;
  }[];
}

interface AnnotateResult {
  accepted: ClaimId[];
  /** Items that could not be anchored (an unknown hunk, a line not in the diff). */
  rejected: { index: integer; reason: string }[];
}
```

---

## 4. Optional capabilities

### `dcp/divergence`

Request. Needs `beforeAfter.divergence`. For each test that ran on both
sides, where head first behaves differently from base.

```ts
interface DivergenceParams {
  changeset: ChangesetId;
  tests?: string[];
  path?: string;
}

interface Divergence {
  test: string;
  /** False when base and head behaved the same in every compared respect. */
  diverges: boolean;
  /** The first difference in run order. */
  first?: {
    kind: 'value' | 'path' | 'output' | 'raised' | 'result';
    base?: { execution: ExecutionRef; location: CodeLocation };
    head?: { execution: ExecutionRef; location: CodeLocation };
    /** e.g. { name: "return", base: "-30", head: "0" } for kind "value". */
    value?: { name: string; base: string; head: string };
    /** One line, derived, no model: "return is 0, was -30, at iteration 3". */
    summary: string;
  };
  /** Head lines whose behaviour differs from base, for a "differs" marker. */
  differs: AnchorId[];
  /** Differences seen only in some attempts: not trustworthy. */
  unstable?: boolean;
  provenance: Provenance;  // "observed"
}

type DivergenceResult = Divergence[];
```

### `dcp/diagram`

Request. Needs `diagrams`. A diagram of a group, in a text format.

```ts
interface DiagramParams {
  changeset: ChangesetId;
  group: GroupId;
  format: DiagramFormat;
  kind?: 'sequence' | 'flow' | 'state' | 'data';
}

interface Diagram {
  format: DiagramFormat;
  kind: string;
  /** The diagram's source. SVG MUST be sanitized by the client (security.md §5). */
  source: string;
  /** Diagram elements that refer to code. */
  links?: { label: string; location: CodeLocation }[];
  provenance: Provenance;
}
```

### `dcp/findings`

Request. Needs `findings`. Risks and review findings, anchored to lines.

```ts
interface FindingsParams {
  changeset: ChangesetId;
  path?: string;
}

interface Finding {
  id: ClaimId;
  location: CodeLocation;
  severity: 'info' | 'warning' | 'error';
  /** e.g. "untested", "behaviourChange", "unstable", "security", "perf". */
  kind: string;
  message: string;
  detail?: Text;
  /** The facts this finding rests on. */
  evidence?: ExecutionRef[];
  provenance: Provenance;
}

type FindingsResult = Finding[];
```

### `dcp/testHints`

Request. Needs `testHints`. Which tests cover which changed functions, and
tests worth adding for untested lines.

```ts
interface TestHintsParams {
  changeset: ChangesetId;
}

interface TestHintsResult {
  covers: { test: string; anchors: AnchorId[]; provenance: Provenance }[];
  suggestions: {
    /** The untested lines this test would reach. */
    anchors: AnchorId[];
    description: string;
    /** A sketch of the test, in the file's language. */
    sketch?: string;
    provenance: Provenance;  // "predicted"
  }[];
}
```

---

## 5. Typical sequence

```
→ initialize {protocolVersions:["2026-11-27"], capabilities:{…}, trust:{runCode:true}}
← {protocolVersion:"2026-11-27", capabilities:{story:true, lineValues:{languages:["python"]}, …}}
→ initialized
→ dcp/review {base:"origin/main", head:"HEAD"}
← {changeset:{base:"…", head:"…"}, files:[…], available:{story:{status:"pending"}, …}}
← $/progress {phase:"story"}
← dcp/dataChanged {kinds:["story","callTree"]}
→ dcp/story {changeset}
← {gist:"…", groups:[…]}
→ dcp/focus {changeset, path:"cart.py"}
→ dcp/callTree {changeset, group:"g1"}
← $/progress {phase:"trace", test:"tests/test_cart.py::test_total_never_negative"}
← dcp/dataChanged {kinds:["lineValues","runCounts","output"], paths:["cart.py"]}
→ dcp/lineValues {changeset, path:"cart.py"}
→ dcp/output {changeset, anchors:["a5c1…"]}
← dcp/dataChanged {kinds:[…], complete:true}
→ dcp/close {changeset}
```

See [example.md](example.md) for the full payloads of one change.

## Open questions

1. **Pull vs push.** This draft has the client pull after `dcp/dataChanged`.
   Pushing full data (as LSP's `publishDiagnostics` does) is simpler for thin
   clients but wastes bandwidth on lines nobody looks at. Should there be an
   opt-in push mode for the focused file?
2. **Value structure.** `repr` is a flat string. Structured values (fields,
   list items, expandable like DAP's `variablesReference`) would help large
   objects, but make storage and redaction harder. v1 keeps strings.
3. **Group identity across regeneration.** `GroupId`s are positions in one
   story. If a story is regenerated, a client's "read" marks may point at the
   wrong group. Should group ids be derived from their hunk sets?
4. **`dcp/ask` storage.** Are answers to free-text questions shared claims
   (stored and pushed) or private to the asker?
5. **Pairing for `before`.** Pairing head lines with base lines is
   heuristic for rewritten code. Should the pairing method be negotiable?
