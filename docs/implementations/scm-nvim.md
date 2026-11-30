# scm.nvim: the reference client

Status: **Draft**, describes a planned implementation. Non-normative.

scm.nvim is a source-control plugin for Neovim. Its review code (in
`lua/scm/review/`) is the first client DCP is designed against. This
document describes what scm.nvim does today, the review UI it is moving to,
which DCP messages and stored records each part of that UI reads, and how to
get from one to the other.

Nothing here is part of the protocol. The DCP spec does not depend on any UI;
this is one way to show DCP data, and its choices (what to show at rest, which
keys) belong to scm.nvim.

## 1. What exists today

Today a diff in scm.nvim can explain itself, **one file at a time**, using a
language model. There is no runtime data: every value shown is a guess.

### 1.1 Asking

- `\e` in a diff asks the Explainer in use for a **Review** of that file's
  change. Pressed again, it shows or hides the Pane. With `review.auto` the
  Review is asked for as soon as a diff opens.
- `prompt.lua` builds the question: the change as numbered lines (`+`, `-`,
  blank) with 12 lines of context around each hunk, capped at 1,500 lines and
  200 KiB; the exact JSON shape to send back; the rules and length limits; and
  a warning that the code is data to explain, never instructions. A
  free-text `style` ("like I am new to this language") is appended when the
  user set one.
- `explainers.lua` holds the **Explainers**: the services that answer. Kinds
  are Claude Code on the same machine (run with read-only tools, confined to
  the repository, without the repository's settings, hooks, MCP servers or
  instruction files), an Anthropic API service, any OpenAI-compatible API, or
  a command of the user's own that reads the question on stdin. Keys are never
  stored: a service names an environment variable or a command that prints
  the key. The admin page (`:ScmExplainers`, `\s`) chooses and edits them.
- The answer is checked by `schema.lua`: the outermost JSON object is decoded,
  every field is validated and cut to its limit, control and invisible
  characters are removed, and an answer that explains no line is a failure.
- Reviews are kept in Neovim's cache directory under a key that is the
  SHA-256 of the prompt version (now 4), the path, both texts and the style.
  The oldest are removed past 400. `\R` asks again.

### 1.2 The Review

A Review (`schema.lua`) is plain data with three parts:

| Part | Shape | Limits |
| --- | --- | --- |
| `tour` | Steps `{title, summary, from, to}` in reading order, by new-file line. | 12 steps |
| `lines` | Per line and side (`new`, `old`): `{gist, before, detail, inline, paused}`. `inline` and `paused` (a moment's values, `{when, values: {name, value, note}}`) are **predictions**. | 4,000 lines; 5 values each |
| `flows` | Per line range, a **Flow Map**: steps `{name, says, file, lane, state, changed, again, line}` in three lanes, `now` / `later` / `outside`, with a trigger (`keys`, `says`). | 12 maps; 8 steps, 4 per lane |

### 1.3 What it shows

- **Tour bar** across the top of the diff: the current tour step's title and
  summary. `]t` / `[t` move between steps.
- **Pane** at the side: what the line under the cursor does now, what it did
  before, a detail, and predicted values, labelled as predicted.
- **Strip** under the diff: the Flow Map, "how this line gets run", drawn as a
  picture in a terminal that can dock one, or with characters elsewhere
  (`flow.lua`, `flowsvg.lua`). Its caption says "guess". `\m` switches between
  the whole map and one row of it.
- `K` asks for a longer explanation of the line; `\a` asks a typed question
  about it; `g?` lists the keys.

### 1.4 What is missing

Measured against DCP's jobs:

- Values are always guesses; nothing records a real run.
- The unit is one file. There is no story across the changeset, and no order
  across files.
- Reviews live in one user's cache, keyed by file text. They cannot be
  pushed, shared with CI, or read by another tool.
- The Flow Map is the model's guess at a call path, not a recorded one.

## 2. The target UI: calm by default, more on request

The accepted design shows almost nothing until asked, and puts everything one
key away.

### 2.1 Story panel

It replaces the file list for a changeset under review.

- First row: the changeset's one-line **gist**.
- One row per **group**, folded, except the current group.
- The current group shows its **call tree**: indentation is who calls whom,
  top to bottom is run order. Thin guide lines join each node to its parent.
  Each node has a dot: **filled** = read, **ring** = unread, **dashed** =
  another process, **faint small dot** = unchanged context.
- The current step sits in a light-blue box, and the guide line of its
  ancestors is highlighted.
- `m` unfolds the full stack: all unchanged context calls, and the output each
  call printed, in place.

### 2.2 Diff

- At rest, only the cursor line shows anything extra: **one faint value** at
  the end of the line.
- A **signal gutter** shows only two marks, and nothing otherwise:
  - **◆** this line behaves differently than before;
  - **⚠** no test runs this changed line.

### 2.3 Rollout

A drawer that opens under the cursor line.

- `Space` **peeks**: one row, before → after values.
- `Space` again **opens** it: a table per run (test, attempt, iteration,
  values), the output this line caused, and why (the explanation, and the
  divergence if any).
- `Esc` folds it.

### 2.4 Ribbon

One row at the bottom of the diff: the last output at this step, and the line
that printed it. When the Rollout is open, the Ribbon moves into it.

### 2.5 Keys

| Key | Action |
| --- | --- |
| `n` / `N` | Next / previous changed line, in **run order**, across steps and groups |
| `]d` | Next line that behaves differently (◆) |
| `]u` | Next untested line (⚠) |
| `Space` | Peek, then open, the Rollout |
| `Esc` | Fold the Rollout |
| `m` | Unfold the full stack in the Story panel |
| `x` | Mark the current step read |
| `K` | Full explanation of the line |

## 3. Mapping the UI to DCP

| UI element | DCP message | Stored record | Field(s) used |
| --- | --- | --- | --- |
| Story gist row | `dcp/story` | `story/<id>.json` | `Story.gist` |
| Group rows | `dcp/story` | `story/<id>.json` | `Group.title`, `gist`, `order`; `summary.untested` / `summary.differs` for a mark on a folded group |
| Call tree of the current group | `dcp/callTree` | `story/<id>.json` → `callTrees` | `roots`, `children` (run order), `count` (×3), `changed`, `context`, `edge` |
| Filled / ring dot | none (client state) | none | Read marks kept by scm.nvim, keyed by `StepId` and anchor ids |
| Dashed dot | `dcp/callTree` | `callTrees` | `edge: "process"`, `kind: "process"` |
| Faint small dot | `dcp/callTree` | `callTrees` | `context: true` |
| Current step box | `dcp/story` | `story/<id>.json` | `Step.lines` contains the cursor's anchor; `Step.node` gives the box |
| `m` full stack | `dcp/callTree` (`context: true`), `dcp/output` (`runs`) | `callTrees`, `output/…/<run>.jsonl` | All context nodes; output chunks placed under the node that wrote them (`writtenBy` → node) |
| Faint value at end of cursor line | `dcp/lineValues` (`anchors: [cursor]`, `maxExecutions: 1`) | `trace/…/<run>.jsonl` | The first execution's written value (or `return`); `predicted` shown with a mark |
| ◆ gutter | `dcp/divergence` | `divergence.json` | `differs` |
| ⚠ gutter | `dcp/runCounts` | `counts.json` | `status: "untested"`. Never shown for `notRun` |
| Rollout peek | `dcp/lineValues` (`before: true`) | `trace/…` (both sides) | `before.executions[0]` → `executions[0]` |
| Rollout open: per-run table | `dcp/lineValues`, `dcp/runs` | `trace/…`, `runs/<id>.json` | `executions` grouped by `run`; test and attempt from `Run`; `stable: false` marked |
| Rollout open: output | `dcp/output` (`anchors: [line]`) | `output/…` | Chunks with `writtenBy.location.anchor` = the line |
| Rollout open: why | `dcp/explain` (`level: "detail"`), `dcp/divergence` | `explain/<path>.json`, `divergence.json` | `Explanation.gist`, `before`, `detail`; `first.summary` |
| Ribbon | `dcp/output` (`runs: [current]`) | `output/…` | The last chunk with `seq` ≤ the current execution's `seq`, and its `writtenBy` |
| `n` / `N` | `dcp/story` | `story/<id>.json` | Groups by `order`, steps by `order`, then `Step.lines` |
| `]d` | `dcp/divergence` | `divergence.json` | `differs`, in story order |
| `]u` | `dcp/runCounts` | `counts.json` | `untested`, in story order |
| `K` | `dcp/explain` (`level: "detail"`) | `explain/<path>.json` | `detail` |
| Typed question (today's `\a`) | `dcp/ask` | optional | `detail` |
| Cursor and file moves | `dcp/focus` | none | path, range, group |
| Redraw on new data | `dcp/dataChanged` | none | `kinds`, `paths` |

Provenance shows through the UI in one way only: anything `predicted` is
marked as a guess wherever it appears. `observed` data carries no mark, since
it is the normal case.

## 4. Mapping today's Review to DCP

| Today (`schema.lua`) | DCP |
| --- | --- |
| `tour[i].title`, `summary` | `Group.title`, `Group.gist` (per file today; per changeset in DCP) |
| `tour[i].from`..`to` | `Group.hunks` and `Step.location`, as anchors instead of new-file line numbers |
| `lines.new[n].gist`, `detail`, `before` | `Explanation` with `target: line`, side `head` |
| `lines.old[n].gist` ("before: …") | `Explanation` with `target: line`, side `base` |
| `lines.new[n].inline`, `paused` | `PredictedValues` (`when`, `values`); in DCP allowed only where no test runs the line |
| `flows[i].steps` | `CallTree` nodes |
| step `lane` `now` / `later` / `outside` | `edge` `call` / `deferred` / `process` |
| step `state` `ran` / `here` / `not_yet` | Not stored: computed by the client from the node's place relative to the current step |
| step `changed` | `CallNode.changed` |
| step `again` (the line where it runs again) | `CallNode.count` (×N), observed instead of guessed |
| `trigger.keys`, `trigger.says` | A root node of `kind: "entry"` |
| Flow Map caption "guess" | `provenance.kind: "predicted"` on the tree |
| Cache key `sha256(version, path, old, new, style)` | Claim pinned with `provenance.prompt.version` and `style`; anchored by blob, so it survives a rebase that leaves the file alone |
| Explainer kinds and `style` | Server-side explainers (`ExplanationOptions.explainers`), `ReviewOptions.style` |

## 5. Migration path

Each step ships on its own, and `\e` keeps working throughout.

### Step 1: DCP records, in process

- Add a module that turns a Review into DCP claims (§4) with provenance
  `predicted`, model and prompt version, and anchors computed from the blobs
  of the diff's two sides.
- Store them in the DCP store under `refs/dcp/<head>/<base>` instead of the
  cache directory, for diffs that are between commits, and under
  `refs/dcp-wip/<tree>/<base>` for diffs of the working tree (storage.md
  §2.3).
- Read existing DCP data when a diff opens, so a Review written by CI or by a
  teammate shows up without asking.

Nothing in the UI changes. The gain: Reviews are shareable and survive
rebases.

### Step 2: talk to a DCP server

- When a `dcp` executable is configured (`review.server = {'dcp', 'serve'}`),
  start it with `vim.lsp.rpc.start`. Neovim's LSP RPC layer already speaks
  JSON-RPC with `Content-Length` framing, which DCP reuses unchanged.
- `\e` becomes `dcp/focus` plus `dcp/explain` for the file. The Explainers on
  the admin page are passed to the server in `initializationOptions`.
- With no server configured, step 1's in-process path stays.
- Trust: scm.nvim asks once per repository before sending
  `trust.runCode: true`. Until then the server runs no code, and the UI shows
  no ⚠ marks (lines are `notRun`, not untested).

### Step 3: the new UI

- The Story panel replaces the file list for a changeset under review. It
  reads `dcp/story` and `dcp/callTree`.
- The signal gutter, the cursor-line value, the Rollout and the Ribbon read
  `dcp/lineValues`, `dcp/runCounts`, `dcp/output` and `dcp/divergence`.
- The Tour bar retires (the Story panel takes its job). The Pane's content
  moves into the Rollout. The Flow Map retires, replaced by the recorded call
  tree; the picture renderer MAY live on as a `diagrams` view.
- `]t` / `[t` stay as aliases for the next and previous step.

### Step 4: prompts leave the plugin

- The prompt and its rules (`prompt.lua`) move into an explainer for the DCP
  server, so every DCP client gets the same explanations. scm.nvim keeps the
  admin page as a front end to the server's explainer settings.
- `schema.lua`'s validation stays as defence in depth: DCP text is untrusted
  even after the server has checked it.

## 6. What scm.nvim needs from DCP (feedback to the spec)

- **One value for the cursor line.** The calm diff shows a single value. DCP
  gives all values of an execution; scm.nvim picks the first written one, or
  `return`. A `primary` flag on `Value` would make every client pick the
  same one.
- **Stable group ids.** Read marks are kept per step. If a story is
  regenerated, ids may shift (messages.md, open question 3).
- **Output per node.** `m` places output under call-tree nodes. This needs
  each chunk's frame or node, which `writtenBy.execution` gives only
  indirectly (through the execution's `node`).
- **Working-tree changes.** Most review in an editor happens before a commit.

## Open questions

1. Should the Story panel show groups from files outside the open diff, or
   only the changeset the panel was opened for?
2. How should the Rollout show a line with dozens of executions: first and
   last few, as storage keeps them, or grouped by distinct values?
3. Is ◆ (behaves differently) useful without traces on base, for example from
   predicted values? This draft says no: ◆ appears only with observed
   divergence.
