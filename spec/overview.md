# DCP Overview

Status: **Draft `2026-11-27`**. Everything here may change.

This document defines the concepts and roles of the Diff Context Protocol
(DCP). The other documents build on these terms:

| Document | Covers |
| --- | --- |
| [base-protocol.md](base-protocol.md) | Transport, JSON-RPC, lifecycle, capabilities, progress, errors, versioning |
| [messages.md](messages.md) | Every request and notification, with type definitions |
| [storage.md](storage.md) | The format stored in git, in the DCP store under `refs/dcp/` |
| [tracers.md](tracers.md) | The tracer adapter interface and event model |
| [explainers.md](explainers.md) | The explainer interface and authored data |
| [security.md](security.md) | Threat model and requirements |
| [bridges.md](bridges.md) | `dcp-lsp` and `dcp-mcp` (non-normative) |
| [example.md](example.md) | One change, end to end |

The key words MUST, MUST NOT, REQUIRED, SHALL, SHOULD, SHOULD NOT, RECOMMENDED,
MAY and OPTIONAL are to be read as described in RFC 2119 and RFC 8174, when
they appear in capitals.

## 1. The problem

A reviewer reads a diff and must rebuild, in their head, what the code does
when it runs. With LLM-written changes the diff is larger, arrives faster, and
carries no memory of why it was written. Tools that help exist, but each one
is welded to one surface and one language:

- A debugger shows runtime values, but only in one editor, for one language,
  and only while you drive it.
- An LLM can explain a diff, but the explanation lives in a chat window and
  is gone tomorrow.
- A coverage report shows which lines ran, but not with what values, and not
  next to the diff.

This is an M×N problem. M review surfaces (editors, web diff viewers, CI
reports, AI agents) need data from N sources (languages, test runners, LLMs).
LSP solved the same shape for language features. DCP aims to solve it for
**understanding changes**.

DCP has two core jobs:

1. **Durable context.** LLM-written explanations and line-by-line runtime
   data (the values and terminal output at each changed line) are saved
   durably next to the code, like a git commit. They can be pushed, fetched,
   and read later by any tool.
2. **Whole-changeset generation.** The data is produced for an entire
   changeset (a PR) the way a language server serves a whole repository: by a
   long-running server for interactive use, and by a CLI
   (`dcp review base..head`) for CI.

DCP is **independent of any user interface**. It says what data exists and
how to ask for it, never how to draw it.

## 2. Roles

```
 producers                       DCP server                    consumers
 ─────────                       ──────────                    ─────────
 tracer (dcp-python, …)  ──┐                              ┌──  editor plugin
 explainer (any LLM)     ──┼──▶  schedules, caches,  ◀────┼──  web diff viewer
 coding agent (authored) ──┘     merges, stores           ├──  CI report
                                 refs/dcp/<head>          └──  AI agent (via dcp-mcp)
```

- A **producer** creates DCP data. There are three kinds:
  - A **tracer** runs tests and records what happened at changed lines. It is
    a per-language adapter, in the way DAP has per-language debug adapters.
    See [tracers.md](tracers.md).
  - An **explainer** writes explanations. Any LLM can be an explainer. See
    [explainers.md](explainers.md).
  - A **coding agent** that made the change MAY record its own intent and
    explanations directly. This data is `authored`.
- A **consumer** reads DCP data and shows it or acts on it: an editor, a web
  viewer, a CI job, or an AI agent.
- The **DCP server** sits between them. It opens changesets, decides what to
  generate first, runs producers, caches their results, and reads and writes
  the stored format. A consumer talks to the server over the DCP wire protocol.
  A consumer MAY also read the stored format directly from git, with no server.

One program MAY play more than one role. A CI job, for example, runs the
server as a CLI, which runs the tracers and the explainer, and writes the
result to git.

## 3. Terminology

**Changeset.** The change under review: a pair of git commits, *base* and
*head*, written `base..head`. A changeset is identified by its `ChangesetId`,
which is the pair of full commit SHAs. The merge base is not computed by DCP;
the client names the base it means (for a PR, usually the merge base with the
target branch).

**Side.** Either `base` or `head`. A removed line exists on the base side
only; an added line on the head side only.

**Anchor.** A place in the code, given by content, not by file and line: a
git blob SHA plus a range inside that blob. Because the blob is content
addressed, an anchor stays valid as long as that exact file content exists,
whatever path it has and whatever commit holds it. The wire protocol also
carries a path and an LSP range, so a client can use anchors without reading
blobs. See [storage.md §4](storage.md#4-content-anchors).

**Hunk.** A contiguous run of removed and added lines, as `git diff` reports
it. DCP uses git's default diff algorithm unless the server says otherwise
(`diffAlgorithm` in server capabilities).

**Changed line.** A line added on the head side, or removed on the base side.
DCP records runtime data only for changed lines, plus the call sites needed
to connect them.

**Story.** The changeset told as a sequence of **groups**, ordered so that it
can be read top to bottom. There is one story per changeset.

**Group.** A set of hunks that serve one intent ("cap the discount at the
subtotal"). Groups are ordered by run order when traces exist, and by
dependency order otherwise. Each group has a short gist and an optional
longer detail.

**Step.** One stop inside a group: a changed function, or a changed region
inside a function. Steps are ordered in run order: the order in which a test
reaches them. A reader moves through a group step by step.

**Call tree.** For each group, an indented stack of calls showing how its
steps are reached. It holds the changed functions, plus unchanged functions
that connect them (flagged as **context**). Other processes are distinct
nodes. A call that repeats is shown once with a count (for example ×3).

**Run.** One execution of one test command, on one side, as one attempt.
A run has a `RunId`. Tests are usually run 2 or 3 times per side to detect
unstable values; each attempt is its own run.

**Execution.** One time that a watched line runs inside a run. A line in a
loop that turns 3 times has 3 executions in that run. An execution is
identified by `(RunId, seq)`, where `seq` is the event's sequence number in
the run.

**Line value.** The values of the variables a changed line reads or writes, as
recorded at one execution (or predicted, when nothing runs the line).

**Run count.** How many times a changed line ran, summed over runs and broken
down by test. A count of **0 means untested**: no test reaches the line. DCP
treats this as a first-class warning, not as missing data.

**Output chunk.** A piece of stdout or stderr, attributed to the line and the
execution that wrote it. Attribution goes both ways: from a line to the output
it caused, and from output to the line that printed it.

**Divergence.** (Optional capability `beforeAfter`.) When the same test runs
on base and head, the **first divergence** is the earliest point, in run
order, where head behaves differently from base: a different value at a
matched line, a different path, or different output.

**Fact.** Data recorded from code or from a real run: line values, run counts,
output chunks, call trees built from recordings. Facts are reproducible. They
are keyed by a hash of their inputs (blob SHAs, toolchain, test command,
environment), so the same inputs give the same key.

**Claim.** Text or data written by a model or a person: explanations,
groupings, predicted values. Claims are not reproducible, so a claim is
**pinned** once generated: it is stored with its provenance and is not
regenerated unless asked.

**Provenance.** Every value and every explanation carries one of:

| Kind | Meaning | Fact or claim |
| --- | --- | --- |
| `observed` | Recorded from a real run by a tracer. | Fact |
| `derived` | Computed deterministically from the code with no run, such as a static call graph. | Fact |
| `predicted` | An LLM's guess. Allowed only where no test reaches the line, or for prose. | Claim |
| `authored` | Written by the coding agent (or person) that made the change. | Claim |

`derived` is an addition to the three kinds first proposed; see Open
questions. Explanations also carry the model, the prompt and its version, and
the time they were made.

## 4. What DCP v1 provides

The **core** is small. Every consumer that claims DCP support MUST understand
all six core data kinds, and SHOULD degrade gracefully when a server provides
only some of them:

| Core capability | What it gives |
| --- | --- |
| `story` | The changeset's gist, groups and steps, in reading order. |
| `callTree` | Per group, the stack of calls that reaches each step. |
| `explanations` | Per hunk and per line: a short gist and a longer detail. |
| `lineValues` | Per changed line, per execution, per run: variable values. |
| `runCounts` | How often each changed line ran; 0 marks it untested. |
| `output` | stdout/stderr chunks, each linked to a line and an execution. |

**Optional** capabilities extend the core. A server advertises the ones it
supports in `initialize`:

| Optional capability | What it gives |
| --- | --- |
| `beforeAfter` | The same tests on base and head; values and output for both; the first divergence. |
| `diagrams` | Diagrams of a group (for example sequence or state diagrams) as text formats. |
| `findings` | Risks and review findings anchored to lines, with severity. |
| `testHints` | Which tests cover which changed functions; tests worth adding. |

## 5. Lifecycle

### 5.1 Interactive (server)

1. The client starts the server (usually `dcp serve`, over stdio) and sends
   `initialize`. They agree on a protocol version, a position encoding and
   capabilities.
2. The client opens a changeset with `dcp/review`. The server reads any data
   already stored under `refs/dcp/<head>` (or for the working copy, under
   `refs/dcp-wip/<tree>`) and returns at once with what it has.
3. The server generates the rest in priority order (see §6). It reports
   progress with `$/progress` and tells the client about new data with
   `dcp/dataChanged`.
4. The client asks for what it shows: `dcp/story`, then `dcp/callTree` for the
   current group, then `dcp/explain`, `dcp/lineValues`, `dcp/runCounts` and
   `dcp/output` for the file in view. It tells the server what it is looking at
   with `dcp/focus`, which raises that file's priority.
5. When head moves (a new commit, a rebase), the client sends
   `dcp/didChangeHead`. The server reuses everything whose inputs did not
   change and regenerates the rest.
6. The server writes results to the DCP store as they complete. The client MAY ask for
   an explicit `dcp/save`.
7. The client sends `dcp/close`, then `shutdown` and `exit`.

### 5.2 Batch (CLI)

```
dcp review origin/main..HEAD            # generate and store under refs/dcp/<head>
dcp review origin/main..HEAD --no-trace # story and explanations only, runs no code
dcp show HEAD                           # print what is stored, as JSON
dcp push origin                         # push refs/dcp/<head> (traces only with --with-traces)
dcp fetch origin                        # fetch refs/dcp/* and merge it (storage.md §8)
```

The CLI runs the same generation as the server, to completion, and exits
non-zero only on failure to generate (not on findings). A CI job that wants to
fail on untested lines reads the result (`dcp show --untested`) and decides.

The exact CLI is non-normative in this draft; the stored format it writes is
normative.

## 6. Generation (non-normative guidance with some requirements)

Generation is expensive: it runs tests and asks LLMs. A server SHOULD work in
this order:

1. **Story and call trees, statically** (seconds). Parse the diff, find the
   changed functions, build a static call graph, group hunks. Provenance
   `derived` for structure; `predicted` for any LLM-written gists.
2. **The file the client is viewing** (from `dcp/focus`): explanations, then
   traces of the tests that reach it.
3. **Everything else**, in the background, in story order.

Further requirements and guidance:

- A server MUST cache results by a hash of their inputs: the blob SHAs
  involved, the toolchain and tool versions, the test command, and the
  environment variables the tracer declares as relevant. A server MUST NOT
  regenerate a fact whose input hash is unchanged, unless asked with
  `dcp/invalidate`.
- On a new commit, generation SHOULD be incremental: only groups whose blobs
  changed are regenerated.
- A server SHOULD run only the tests whose coverage touches changed
  functions. It MAY use a coverage map from an earlier run, or a test hint from
  the `testHints` capability, to choose them.
- A tracer MUST record only changed lines, the call edges that connect
  them, and (with `beforeAfter`) a few unchanged probe lines used to compare
  base and head (tracers.md §5). It MUST NOT record every line of every file.
- With `beforeAfter`, base and head MUST run in separate worktrees, so that one
  side's build output never leaks into the other's.
- A server SHOULD run each selected test 2 or 3 times per side and mark values
  that differ between attempts as unstable (see
  [tracers.md §6](tracers.md#6-flakiness)).
- Running tests runs untrusted code. See [security.md](security.md) before
  enabling tracing by default.

## 7. Design principles

- **Facts over guesses.** A predicted value is shown only where no test
  reaches the line, and always labelled as predicted. A consumer MUST be able to
  tell `observed` from `predicted` for every value.
- **Small core, optional extras.** A tracer-less server that only writes
  explanations is still a valid DCP server.
- **UI-agnostic.** Messages carry data and anchors, never layout or colour.
- **Reuse what works.** The wire protocol is LSP's base protocol. The storage is
  git's object format, in a store of its own beside the repository's. Tracer
  adapters follow the DAP adapter model.
- **Compact storage, separate from the wire.** LSIF dumped protocol messages
  to disk and proved large and slow to query; SCIP replaced it with a compact,
  purpose-built format. DCP's stored format is designed for storage, and the
  wire protocol is designed for interaction.

## 8. Prior art

- **LSP** (Language Server Protocol): base protocol, capability negotiation,
  position encodings, progress and partial results.
- **MCP** (Model Context Protocol): date-based versioning; the `dcp-mcp`
  bridge.
- **DAP** (Debug Adapter Protocol): per-language adapters behind one
  interface.
- **LSIF and SCIP**: the lesson that stored indexes need their own format.
- **git notes** and **git-appraise**: storing review data in git, merging it
  across machines. git-appraise stores reviews and comments as JSON lines in
  git notes under `refs/notes/devtools/`, merged with the `cat_sort_uniq`
  strategy so that two machines' additions combine without conflicts.
- **Collector-Sahab** (a research tool that augments code diffs with runtime
  state differences between the two versions): the before/after comparison
  and the idea of showing where execution first diverges.
- **PEP 669** (`sys.monitoring`): low-overhead tracing in Python.
- Omniscient and record-replay debuggers (rr, Pernosco): the value of
  recorded executions over live stepping.

## Open questions

1. **`derived` provenance.** The design started with three kinds (`observed`,
   `predicted`, `authored`). A static call graph is neither observed nor
   guessed. This draft adds `derived`. Is a fourth kind worth it, or should
   static data be `observed` with a `method: "static"` field?
2. **Story ordering without traces.** "Dependency order" needs a definition
   that works across languages. Is callee-before-caller right, or
   caller-before-callee (closer to run order)?
3. **Multi-repo changesets.** A change spanning several repositories (or
   submodules) has no single `base..head`. Out of scope for v1?
4. **Granularity of "intent".** Who decides group boundaries when an authored
   story and a predicted story disagree? This draft prefers `authored`.
