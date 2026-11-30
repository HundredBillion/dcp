# DCP launch and adoption plan

Status: draft. This is a working plan, not part of the spec.

## 1. The pitch

Coding agents now write a large share of the code people review. A diff shows
what text changed. It does not show why, in what order it matters, which lines
ever ran, or what values flowed through them. Today every review tool that
tries to fill that gap builds its own closed pipeline, and each one only works
in its own UI.

**DCP (Diff Context Protocol)** is an open protocol for the context around a
code change. Producers record that context: per-language tracers that capture
runtime values and terminal output at each changed line, LLM explainers, and
coding agents that write down their intent. Consumers show or use it: editors,
web and GitHub viewers, CI checks, and other agents. The data lives in git,
under `refs/dcp/<sha>`, so it travels with the code.

**The M×N sentence:** without DCP, every review tool must build its own tracer
and explainer for every language; with DCP, M consumers and N producers each
implement one protocol, so the work is M+N instead of M×N.

### Who it is for

| Audience | What they get |
|---|---|
| Developers reviewing agent-written PRs | The story of the change, real values on changed lines, run counts that flag untested code, all in the tool they already use. |
| Coding agent vendors | A standard place to record intent (`authored` explanations) and a way for their agent to check its own change against observed behaviour. |
| Review tool vendors | Runtime data and explanations they do not have to produce themselves, for every language a tracer exists for. |
| Editor maintainers | One client implementation, or none at all via the `dcp-lsp` bridge. |

### What the data is (summary)

- **Story:** the change split into groups by intent, ordered by run order.
- **Call tree** per group.
- **Explanations** per hunk or per line.
- **Values** per changed line, per execution.
- **Run counts** per changed line. Zero means untested.
- **Output** (stdout/stderr) attributed to the line that printed it.
- **Comparison** (optional): base vs head values for the same execution.
- **Provenance** on every item: `observed` (a tracer saw it), `predicted`
  (a model guessed it), `authored` (a person or agent wrote it).

The wire plumbing reuses LSP's base protocol: JSON-RPC 2.0 framing and
capability negotiation. The protocol is UI-independent. scm.nvim (a Neovim git
plugin) and Sprite (a GPU-rendered terminal/editor app that hosts it) are the
reference client and example implementation.

## 2. What LSP and MCP did

### LSP (2016)

Microsoft, with Red Hat and Codenvy, extracted LSP from what VS Code already
needed. It turned M editors × N languages into M+N. VS Code was the killer
client on day one. Reference libraries (`vscode-languageserver-node`) made
servers cheap to write. The best servers came from the language communities
themselves (gopls, clangd, rust-analyzer, pyright). Other editors followed over
years: Neovim's built-in client in 0.5 (2021), Eglot in Emacs 29, JetBrains in
2023. The spec was written after the implementation, and versions moved slowly,
from 2.0 to 3.17.

Its offline sibling, LSIF (2019), mirrored the shape of LSP requests and was
large on disk. Sourcegraph's SCIP (2022) replaced it with a compact,
symbol-based format designed for storage.

### MCP (November 2024)

Anthropic modelled MCP on LSP. It shipped a spec, Python and TypeScript SDKs,
reference servers, and Claude Desktop as a client on day one, with early
partners (Block, Zed, Replit, Sourcegraph). Competitors adopted it within
months: OpenAI (March 2025), Google (April 2025), Microsoft (Build 2025). It
added an Inspector tool, SDKs in about ten languages, a registry, a
date-versioned spec and an enhancement-proposal process. In December 2025 it
was donated to a Linux Foundation project, the Agentic AI Foundation.

### Lessons

| Lesson | What DCP does about it |
|---|---|
| Extract the protocol from a real product's needs. | Build inside scm.nvim/Sprite first. Write the spec from what works. |
| A killer client on day one. | scm.nvim/Sprite as reference client, plus `dcp-lsp` so every LSP editor is a client on day one. |
| M+N only pays off when both sides exist. | Ship producers (tracers, agent hook) and consumers (bridges, viewer) together in each phase. |
| Reference libraries make implementing cheap. | SDKs in TypeScript, Python and Rust before asking anyone to implement. |
| The best servers come from language communities. | Ship a few reference tracers, then invite language communities to own theirs. Conformance suite says what "correct" means. |
| Implementation first, spec second. | Two independent implementations before 1.0. |
| Version slowly and predictably. | Date-versioned spec; capabilities, not version bumps, for new features. |
| LSIF was a protocol dump and too big; SCIP won by designing for storage. | The stored format in `refs/dcp/*` is its own compact schema, not recorded JSON-RPC traffic. |
| Big partners at launch create momentum. | Agent vendors as producers are the main lever (Phase 3). |
| A debugging tool lowers the cost of trying. | DCP Inspector from Phase 1. |
| An open process and neutral home make competitors comfortable. | MIT license, public DEPs from the start, a foundation once a second company depends on DCP. |

## 3. The market today

All of the following is background as stated in internal notes; not
re-verified for this document.

- **Closed, static + LLM review tools:** CodeRabbit Change Stack (cohorts into
  ordered layers, range-anchored summaries, selective diagrams), Devin Review
  (Guide view, grouped hunks), Amp ordered diffs, Greptile diagrams. None show
  runtime values. Each works only in its own UI.
- **Runtime prior art:** CodeTracer/DeepReview (claims values on changed lines
  in PRs; early stage), Collector-Sahab and didiffff (research), Wallaby and
  Quokka (live values in the editor), Pernosco, Replay.io and rr (record and
  replay debugging).
- **Review data in git:** git-appraise stores reviews as git objects.

DCP's position: it does not compete with these tools. It gives them a shared
data layer. A closed tool that reads and writes DCP gets other people's tracers
for free.

## 4. Principles

1. **Small core, optional capabilities.** The core is story, explanations and
   provenance. Values, run counts, output, call trees and comparison are
   capabilities a producer advertises and a consumer requests.
2. **Provenance is never optional.** A consumer must always be able to tell
   `observed` from `predicted` from `authored`.
3. **Data lives with the code.** It is kept in a DCP store beside the
   repository (`.git/dcp`), so it never clutters the repository's refs or
   history, and is pushed to and fetched from the same remote under
   `refs/dcp/*`. No server is needed to read it.
4. **Storage format ≠ wire format.** The stored format is compact, indexed by
   file and line, and stable. The wire protocol is for live sessions.
5. **Easy to implement.** If a tracer takes more than a weekend to get to
   "values on changed lines", the SDK is not good enough.

## 5. Phased roadmap

No dates. A phase ends when its exit criteria are met.

### Phase 0: Dogfood inside scm.nvim/Sprite

Goal: prove the data is useful on real agent-written changes.

Deliverables:

- Draft data model (story, groups, explanations, values, run counts, output,
  provenance) as a JSON schema in `spec/`.
- Storage under `refs/dcp/<sha>`: write, read, push, fetch.
- One tracer. Lua first, so scm.nvim traces its own test suite.
- A Claude Code plugin/hook producer: at commit time it writes `authored`
  explanations from the agent's intent and kicks off a trace.
- scm.nvim/Sprite reads and shows the data: story view, values inline, run
  counts, attributed output.
- `dcp review base..head` CLI, local only.

Exit criteria:

- The author has reviewed at least 20 real agent-written changes with DCP data
  and kept using it.
- At least one bug was caught because of a zero run count or an unexpected
  value.
- The storage format survived a breaking change and a migration was written.

### Phase 1: Bridges, SDK, Inspector

Goal: make DCP visible outside one editor, and make producers cheap to write.

Deliverables:

- `dcp-lsp`: serves DCP data as LSP hover, inlay hints and diagnostics
  (e.g. "never ran" as a hint). Works in Neovim, VS Code, Helix, Zed and
  JetBrains without a dedicated client.
- `dcp-mcp`: an MCP server so agents can query DCP data, e.g. "which of my
  changed lines never ran?" or "what did `total` hold at line 42?".
- TypeScript SDK (producer and consumer side). Python and Rust follow in
  Phase 2.
- DCP Inspector: open a repo, list `refs/dcp/*`, browse stories and values,
  validate against the schema, watch live JSON-RPC traffic.
- Reference tracers for Python and TypeScript.

Exit criteria:

- A developer not involved in the project sees values in VS Code through
  `dcp-lsp` in under five minutes from a clean machine (see section 6).
- An agent uses `dcp-mcp` to find and fix an untested line in its own change.
- Python and TypeScript tracers handle their own test suites.

### Phase 2: Public spec, conformance, second client

Goal: show DCP is a protocol, not one product's internal format.

Deliverables:

- Public spec draft, first dated version (e.g. `2026-MM-DD` style).
- DEP process documented and the first DEPs filed in public.
- Conformance test suite: fixture repos with known changes, expected stored
  data, and a runner that checks a producer or a consumer.
- Python and Rust SDKs. Rust tracer.
- A second client, built from the spec alone. Either a VS Code extension with
  a story view, or a web/GitHub viewer that reads `refs/dcp/*` from a repo.
- Docs site (section 10).

Exit criteria:

- The second client passes the consumer conformance suite without reading
  scm.nvim's code.
- At least one tracer written by someone outside the project passes the
  producer suite.
- No breaking change to the stored format for one full spec cycle.

### Phase 3: Outreach and CI

Goal: get DCP data produced where agent PRs are made, and shown where they are
reviewed.

Deliverables:

- GitHub Action: runs `dcp review base..head` on each PR, pushes
  `refs/dcp/*`, posts a summary check (groups, untested changed lines, new
  output).
- Long-running DCP server mode for whole-PR generation in CI or on a team box.
- Producer integrations for other coding agents, offered as small PRs or
  plugins, writing `authored` explanations.
- Outreach to review tool vendors: show them their UI rendering DCP values
  from a tracer they did not write.
- Write-ups: one per language community, asking them to own their tracer.

Exit criteria:

- At least two coding agents (from different vendors) can write DCP data,
  officially or via a maintained plugin.
- At least one review tool outside this project reads DCP data.
- The Action runs in at least 25 public repos not run by the project.

### Phase 4: Governance and 1.0

Goal: make DCP safe for competitors to depend on.

Deliverables:

- Steering group with members from at least two organisations.
- Move the spec and reference code to a neutral foundation once a second
  company depends on DCP in a shipped product.
- Spec 1.0: core frozen; capabilities versioned independently.
- Compatibility policy: what a 1.0 consumer must accept from later producers.

Exit criteria:

- Two independent implementations on each side (producers and consumers) pass
  conformance.
- A second company ships DCP support in a product.
- Governance documents are accepted by the steering group.

## 6. The first five minutes

LSP and MCP feel easy because the first success comes fast. Target this:

```sh
# 1. Install (one binary, plus the tracer for your language)
brew install dcp          # or: cargo install dcp / npm i -g dcp
pip install dcp-trace-python

# 2. Generate data for your branch
cd my-repo
dcp review main..HEAD     # runs tests under the tracer, writes refs/dcp/<sha>

# 3. See it
dcp open                  # terminal summary: groups, untested lines, output
# or in an editor: enable dcp-lsp and hover a changed line
```

What the developer should see within those five minutes:

- A list of groups in run order, each with a one-line explanation.
- Hovering a changed line shows the values it held in each run.
- Changed lines that never ran are flagged.
- Output appears next to the line that printed it.
- Every item is labelled `observed`, `predicted` or `authored`.

Rules that protect this experience:

- No account, no server, no config file required for the first run.
- `dcp review` detects the test command for common setups and asks only if it
  cannot.
- If tracing fails, the story and explanations still appear, and the failure
  is shown, not hidden.
- `dcp doctor` explains what is missing in plain words.

## 7. Adoption metrics

| Metric | Why it matters |
|---|---|
| Repos with `refs/dcp/*` pushed (public, via the Action or search) | Real use, not stars. |
| Independent producers and consumers passing conformance | The M+N claim made real. |
| Coding agents writing `authored` data | The main distribution lever. |
| Weekly active `dcp-lsp` / `dcp-mcp` installs (opt-in telemetry only) | Reach of the bridges. |
| Time from install to first values seen (measured in user tests) | Health of the first five minutes. |
| Bugs caught by zero run counts or values (user reports) | Proof the data is worth the cost. |
| Outside DEPs filed and merged | Community ownership. |
| Share of changed lines with `observed` data in traced PRs | Tracer coverage and quality. |

## 8. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Tracing is slow or expensive on big test suites. | Trace only changed lines; sample repeated executions; cap values per line; run in CI, not on the laptop; cache by content hash. |
| Secrets in traces (tokens, keys, personal data in values or output). | Redaction in the SDK by default (patterns plus entropy checks); a deny-list per repo; `refs/dcp/*` not pushed by default until the user opts in; a size and pattern check in the Action before push. |
| Flaky values (time, randomness, addresses, ordering). | Mark values known to vary; normalise addresses and timestamps; comparison mode diffs shapes, not raw text; record run seed where possible. |
| LLM explanations are wrong or vague. | Provenance makes `predicted` visible; prefer `authored` from the agent that wrote the code; check explanations against observed values where possible; let reviewers flag bad ones. |
| Out-shipped by a closed vendor with a better UI. | Do not compete on UI. Offer vendors free tracers in return for reading DCP. Data in git means users keep it if they switch tools. |
| Name collision or confusion (see section 9). | Check before Phase 2; have a fallback name ready. |
| Spec churn scares implementers. | Small core; capabilities for new features; date versions; conformance suite as the contract. |
| Stored data bloats repos. | Compact format; one ref per commit; prune policy; data is optional to fetch (refs outside `refs/heads`). |
| Single maintainer / bus factor. | Seek co-maintainers from Phase 2; foundation in Phase 4. |
| Hosting platforms do not show custom refs. | Web viewer and Action do not depend on platform support; they read refs themselves. |

## 9. Governance, licensing and naming

### Licensing and process

- MIT license for the spec, SDKs, tracers, bridges and tools from day one.
- Public repo from day one. Issues and design discussion in public.
- Spec versions are dated (as MCP does), not semver.
- DCP Enhancement Proposals (DEPs): numbered, one per file, with status
  `draft → accepted → final` or `rejected`. Any change to the core or the
  stored format needs a DEP.
- No contributor license agreement; use a DCO sign-off.
- Neutral foundation once a second company depends on DCP. Candidates: the
  Linux Foundation (where MCP went), or a similar neutral host. Decide in
  Phase 4.

### Naming and branding checklist

- [ ] Check "DCP" and "Diff Context Protocol" for clashes in developer tools:
      package registries (npm, PyPI, crates.io, Homebrew), GitHub orgs, and
      existing protocols or products.
- [ ] Note known meanings: DCP is also the Digital Cinema Package format used
      in film distribution. Other uses of the acronym are likely; not checked
      for this draft.
- [ ] Reserve package names: `dcp`, `dcp-lsp`, `dcp-mcp`, `dcp-trace-*`, and
      SDK names in each registry. If `dcp` is taken, use a consistent prefix
      such as `diffctx`.
- [ ] Reserve a domain and a GitHub org.
- [ ] Trademark search before any foundation move.
- [ ] Pick a fallback name before Phase 2 in case of a serious clash.
- [ ] Simple logo and a one-line tagline.

## 10. Docs site outline

1. **Home:** the pitch, the M×N sentence, a short demo clip.
2. **Quick start:** the first five minutes, per language.
3. **Concepts:** story, groups, call tree, explanations, values, run counts,
   output, comparison, provenance.
4. **Storage:** `refs/dcp/<sha>` layout, pushing and fetching, pruning.
5. **Protocol:** base protocol, capabilities, methods, notifications.
6. **Spec:** each dated version, with a changelog.
7. **Guides:**
   - Write a tracer.
   - Write a consumer.
   - Add DCP to a coding agent.
   - Run DCP in CI.
   - Redact secrets.
8. **Tools:** CLI, Inspector, `dcp-lsp`, `dcp-mcp`, GitHub Action.
9. **SDKs:** TypeScript, Python, Rust.
10. **Implementations:** producers and consumers, with conformance status.
11. **Conformance:** how to run the suite and get listed.
12. **Governance:** DEPs, maintainers, how decisions are made.
13. **FAQ:** relation to LSP, MCP, SCIP and existing review tools.

## 11. Immediate next steps

1. Write the draft data model and stored format in `spec/`, with an example
   change from a real scm.nvim PR.
2. Implement `refs/dcp/<sha>` write/read/push/fetch in scm.nvim.
3. Build the Lua tracer against scm.nvim's own test suite.
4. Build the Claude Code hook that writes `authored` explanations at commit
   time and starts a trace.
5. Show values, run counts and output in scm.nvim/Sprite; review 20 changes
   with it and log what helped.
6. Run the naming checklist and reserve package names.
7. Sketch `dcp-lsp` (hover + inlay hints + "never ran" diagnostics) as the
   first bridge.
