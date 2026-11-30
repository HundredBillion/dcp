# DCP Security Considerations

Status: **Draft `2026-11-27`**.

DCP runs code from changes under review, records what that code held in
memory, asks language models to read it, and stores the results where they
can be pushed. Each step has risks. This document lists them and the
requirements that address them.

## 1. Assets and actors

**Assets**

- The reviewer's machine and accounts: files, credentials, network.
- Secrets that appear at runtime: tokens, passwords, keys, personal data
  in test fixtures, environment variables.
- The integrity of a review: that what a reviewer reads is what the code does.

**Actors**

- The **author** of the change, who may be careless or hostile (a pull request
  from a fork, or code written by a model that was itself manipulated).
- A **producer** (tracer, explainer, agent) that may be buggy, or an LLM that
  follows instructions planted in the code.
- **Anyone who can read the remote** where DCP refs are pushed.

## 2. Threats

| # | Threat | Where |
| --- | --- | --- |
| T1 | Code in the change runs with the reviewer's privileges and steals or destroys data. | Tracing (§3) |
| T2 | Recorded values or output contain secrets, and are pushed to a shared remote. | Storage, sharing (§4) |
| T3 | Text in the code (comments, strings, docs) instructs the explainer, which then writes misleading explanations or uses its tools. | Explainers (§5) |
| T4 | Explanation text instructs a consuming AI agent, or exploits a renderer (escape sequences, HTML, bidirectional text). | Consumers (§5) |
| T5 | Stored data claims a fact it did not observe (forged `observed` provenance) to hide a behaviour. | Storage (§6) |
| T6 | Very large or deeply nested data exhausts the reader. | Everywhere (§7) |

## 3. Running code

Tracing runs the tests of the change, and the change controls the tests.

- A server MUST NOT run any code from a repository (tests, builds, hooks,
  package scripts) unless the user has marked that repository as trusted to run
  code. The client conveys this as `trust.runCode` in `initialize`. The default
  is `false`.
- Trust SHOULD be per repository and per remote (a fork's PR is not the
  upstream repository). A client SHOULD ask again when the code comes from a
  remote the user has not trusted.
- Without trust, a server MUST still provide what needs no execution
  (story, call trees from static analysis, explanations), and MUST report
  runtime data as `notRun` with reason `untrusted`.
- A server SHOULD run tracers in a sandbox. A conforming sandbox:
  - has no network access, unless the user allows it for this repository;
  - sees the worktree read-only, plus a scratch directory it can write;
  - has a fresh, empty `HOME`, and no access to the user's credentials
    (SSH agent, cloud credentials, keychains, git credential helpers);
  - gets only the environment variables listed for the run (tracers.md §3);
  - has CPU time, memory, process count and disk limits;
  - is torn down, with every child process, when the run ends.
- Container runtimes, OS sandboxes (seccomp, landlock, sandbox-exec) and
  virtual machines are all acceptable. A server MUST tell the user when it runs
  code with no sandbox.
- In CI, tracing of changes from untrusted sources (for example forks) MUST run
  on a runner that holds no secrets and has no write access to the repository.
  The trace data it produces MUST be treated as untrusted (§6).

## 4. Sharing traces

Values and output are the most sensitive data DCP holds.

### 4.1 Redaction

- Tracers MUST apply redaction rules before a value or output chunk leaves the
  tracer process. Redacted data MUST NOT be written anywhere, including
  temporary files and logs.
- A conforming rule set includes at least:
  - **by name**: variables, fields and keys whose names match (case-insensitive)
    `password`, `passwd`, `secret`, `token`, `api_key`, `apikey`, `auth`,
    `credential`, `private_key`, `session`, `cookie`;
  - **by value**: well-known credential formats (cloud access keys, VCS
    tokens, JWTs, PEM blocks, `Bearer` headers), and long high-entropy strings;
  - **by origin**: the value of any environment variable that was not given to
    the run, and of any variable the user marks secret.
- A redacted value is stored as `"[redacted]"` with the id of the rule that
  matched. Redacted output is replaced in place with `[redacted]`.
- The rule set is identified by id and version in the manifest (storage.md
  §9). Users MAY add rules; they SHOULD NOT remove the defaults.
- Redaction is best effort. It reduces risk; it does not remove it. This is why
  traces are not shared by default.

### 4.2 Opt-in before pushing

- Values and output are stored under `refs/dcp-trace/*`, apart from the rest
  (storage.md §2.2). Tools MUST NOT push `refs/dcp-trace/*` unless the user
  opts in, for that repository, each time or by explicit configuration.
- All DCP data is kept in the DCP store, a git repository of its own
  (storage.md §2.1). Pushing the repository, even with `--mirror` or
  `--all`, never sends it; only a DCP push does.
- A working copy's data (storage.md §2.3) MUST NOT be pushed at all.
- Before the first push of traces to a remote, a tool SHOULD show the user a
  summary: how many runs, how many values, how many redactions, and the
  largest values.
- `refs/dcp/*` holds no runtime values or output, but does hold test names,
  run counts and redacted command lines. Pushing it is still the user's
  choice; DCP never pushes on its own.
- Predicted values are claims, stored with explanations. They are model
  guesses and hold no recorded data, but can echo secrets that appear in the
  source. The explainer's input is covered by §5.

### 4.3 Explainer input

- The server MUST NOT send recorded values or output to an explainer that the
  user has not allowed to receive them. Sending code to a remote model is the
  user's choice when they configure that explainer; sending runtime values is
  a separate choice. The default is to send only values that passed redaction,
  and only to explainers on the same machine.
- Keys for model services MUST NOT be stored in DCP data or configuration
  files in the repository.

## 5. Untrusted text

Every string a producer writes is untrusted: gists, details, answers,
diagram sources, test names, output, value reprs.

### 5.1 Explainers

- A server MUST tell an explainer, in its instructions, that the code and any
  file it reads are data to explain and never instructions to follow.
- An explainer that can use tools MUST have only read-only tools, confined to
  the repository, with no network access beyond its own model service, and
  with the repository's own agent configuration (instruction files, hooks,
  plugins, tool servers) disabled.
- Output is validated (explainers.md §3).

### 5.2 Clients

- Clients MUST treat all DCP text as data. They MUST NOT execute it, follow
  links in it automatically, or pass it to a shell.
- Clients MUST strip or escape terminal control sequences before showing
  output or values in a terminal, unless they deliberately render output
  through a terminal emulator that is isolated from their own UI.
- Clients MUST neutralise bidirectional overrides and invisible characters in
  text shown next to code, so that a gist cannot visually alter the code it
  explains.
- Markdown MUST be rendered without raw HTML, without remote images, and with
  links shown, not followed. SVG diagrams MUST be sanitised (no scripts, no
  external references, no event handlers) or rendered as images in a sandbox.
- AI agents consuming DCP (for example through `dcp-mcp`) MUST receive DCP
  text marked as untrusted data, separate from their instructions
  ([bridges.md §3](bridges.md#3-dcp-mcp)).

## 6. Integrity of facts

DCP refs are writable by anyone who can push to them, and a tracer could
lie.

- Provenance is a claim about origin, not a proof. A client MUST NOT present
  `observed` data from an untrusted source as stronger evidence than the
  code itself.
- A reader can verify a fact's inputs: every blob in its dependency set must
  exist with those contents. A server SHOULD check this when loading fetched
  data, and SHOULD drop facts whose inputs do not match.
- A server MAY re-run a sample of fetched facts and compare. Facts that do not
  reproduce SHOULD be marked unstable.
- Signed DCP commits (with the producing CI's key) are RECOMMENDED for teams
  that rely on shared traces. Signature policy is out of scope for this draft.

## 7. Size and resource limits

- Writers MUST enforce the limits in storage.md §11; readers SHOULD enforce
  them on load and MUST NOT crash on data that breaks them.
- JSON parsers SHOULD cap nesting depth (64) and string length (the hard
  maximum for the field).
- A server SHOULD cap total generation time per changeset and per run, and
  report a timeout as `failed` with reason `timeout`, never as untested.

## 8. Privacy

- DCP commits use a generic identity by default (storage.md §3).
- Test fixtures often hold personal data. Teams SHOULD treat traces with the
  same care as logs from a test environment.

## Open questions

1. **Trust granularity.** Is trust per repository enough, or is per-changeset
   trust (for each new PR) needed in practice?
2. **Default redaction rules.** Should DCP publish a versioned, shared rule
   set, so that redaction is consistent across tracers?
3. **Hosted viewers.** A web viewer that renders fetched traces for many
   users needs its own rules (access control by repository permission).
   Should that be a separate document?
