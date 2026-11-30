# DCP: Diff Context Protocol

**Status: draft `2026-11-27`. Nothing is stable yet.**

DCP is an open protocol for **understanding code changes**, especially changes
written by LLMs. It does for reviewing a change what the Language Server
Protocol did for editing code: one protocol between many tools that produce
understanding and many tools that show it.

## What it gives a reviewer

For every changed line of a pull request:

- **What it did at runtime**: the values at that line, each time it ran, in
  each test, recorded from a real run.
- **What it printed**: stdout and stderr, each piece linked to the line and the
  execution that wrote it, so you can go from code to output and back.
- **Whether anything runs it**: a run count per line. Zero means no test
  reaches it, and DCP treats that as a warning.
- **What changed in behaviour**: the same tests on base and head, and the first
  point where they differ (optional).
- **Why**: a short explanation and a longer one, from any LLM, or from the
  coding agent that made the change.

And for the change as a whole, a **story**: the hunks grouped by intent, in the
order they run, each group with the call tree that reaches it.

Every value and every sentence says where it came from: `observed` (recorded
from a run), `derived` (computed from the code), `predicted` (an LLM's guess,
only where no test reaches) or `authored` (written by the agent that made the
change).

## Why a protocol

```
   review surfaces                                 sources
   ───────────────                                 ───────
   editor plugins  ─┐                         ┌─  tracers (Python, Rust, JS, Lua…)
   web diff viewers ─┤                         ├─  explainers (any LLM)
   CI reports       ─┼──────────  DCP  ────────┼─  coding agents (authored intent)
   AI agents        ─┘                         └─  test runners
```

Without a shared protocol, each of the M review surfaces needs its own
integration with each of the N sources: M×N integrations. With DCP, each side
implements the protocol once: M+N.

## Two core jobs

1. **Saved durably, like a commit.** Explanations and runtime data are stored
   as git objects in a DCP store beside the repository (`.git/dcp`), anchored
   to file content rather than to line numbers. They can be pushed, fetched
   and merged, they survive rebases, and they never clutter the repository's
   refs or history. Changes not yet committed get data too, named by their
   tree.
2. **Generated for the whole change.** A long-running server (`dcp serve`)
   works through a PR the way a language server works through a repository:
   the story first, then the file you are looking at, then the rest. A CLI
   (`dcp review base..head`) does the same in CI.

## How it is built

- **Wire protocol**: LSP's base protocol. JSON-RPC 2.0, `Content-Length`
  framing, `initialize` with capability negotiation, LSP position encodings,
  `$/progress`, partial results. Versioned by date, like MCP.
- **Small core, optional extras**: story, call tree, explanations, line
  values, run counts and output are core. Before/after, diagrams, findings and
  test hints are optional capabilities.
- **Stored format**: compact JSON and JSONL files in a git tree, separate from
  the wire messages (the lesson of LSIF and SCIP).
- **Tracers**: per-language adapters behind one interface, like DAP's debug
  adapters.
- **Explainers**: any LLM. No vendor lock-in.
- **Bridges**: `dcp-lsp` gives any LSP editor hovers, inlay hints and
  diagnostics; `dcp-mcp` lets AI agents query and write DCP data.
- **Safety**: no code runs without the user's trust; traces are redacted and
  never pushed by default; all model-written text is untrusted data.

## Repository layout

| Path | Contents |
| --- | --- |
| [`spec/overview.md`](spec/overview.md) | Concepts, terminology, roles, lifecycle. Start here. |
| [`spec/base-protocol.md`](spec/base-protocol.md) | Transport, JSON-RPC, lifecycle, capabilities, progress, errors, versioning. |
| [`spec/messages.md`](spec/messages.md) | Every request and notification, with type definitions. |
| [`spec/storage.md`](spec/storage.md) | The format stored in git: refs, trees, anchors, re-anchoring, merging, limits. |
| [`spec/tracers.md`](spec/tracers.md) | The tracer adapter interface and event model; before/after; flakiness. |
| [`spec/explainers.md`](spec/explainers.md) | The explainer interface, and authored data from coding agents. |
| [`spec/security.md`](spec/security.md) | Threat model and requirements. |
| [`spec/bridges.md`](spec/bridges.md) | `dcp-lsp` and `dcp-mcp` (non-normative). |
| [`spec/example.md`](spec/example.md) | One small change, end to end. |
| [`docs/implementations/scm-nvim.md`](docs/implementations/scm-nvim.md) | scm.nvim, the reference client for Neovim. |
| [`docs/launch-plan.md`](docs/launch-plan.md) | How the protocol will be launched. |

## Status

This is a first draft. Every spec file ends with its open questions; those are
the places where feedback is most useful. No implementation is complete yet.
scm.nvim, a Neovim plugin, is the reference client and is described in
[docs/implementations/scm-nvim.md](docs/implementations/scm-nvim.md).

## Prior art

LSP, MCP, DAP, LSIF and SCIP for protocol and format design; git notes and
git-appraise for storing review data in git; Collector-Sahab for showing
runtime state differences next to a diff; PEP 669 for low-cost tracing; and
record-and-replay debuggers for the value of recorded executions.

## License

MIT. See [LICENSE](LICENSE).
