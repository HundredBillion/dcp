# DCP Explainers and Authored Data

Status: **Draft `2026-11-27`**.

An **explainer** writes the claims in DCP: the story's gists and groups,
explanations of hunks and lines, and predicted values for lines no test
reaches. Any LLM can be an explainer. DCP fixes what an explainer is given and
what it must return, not which model it is.

A **coding agent** that made a change can also write claims about it directly.
These are `authored`.

## 1. Kinds of explainer

A server MAY support explainers in two ways:

1. **Built in.** The server calls a model API itself (any vendor, or a model on
   the same machine), configured by the user.
2. **External.** A program the server starts, speaking JSON-RPC over stdio
   with the base protocol, and answering `explainer/explain` (§2).

Either way, the server is responsible for the rules in §3 and §5. Swapping one
model for another MUST NOT need a change to any client.

## 2. `explainer/explain`

```ts
interface ExplainJob {
  /** What to write: a story, or explanations of some targets. */
  task: 'story' | 'explain' | 'ask';
  changeset: { base: string; head: string };
  /** The diff, as numbered lines per file (see below). */
  files: JobFile[];
  /** For "explain": the hunks and lines to explain, by anchor id. */
  targets?: string[];
  level: 'gist' | 'detail';
  /** For "ask": the question. */
  question?: string;
  /** How the reader wants things explained, in their own words. */
  style?: string;
  /** Facts the server already has, so the explanation can rest on them. */
  facts?: JobFacts;
  /** Authored claims, which an explanation SHOULD agree with or flag. */
  authored?: { target: string; gist: string; detail?: string }[];
  limits: { gist: number; detail: number; title: number };
  /** Markup the explainer may write in `detail`. */
  markup: ('plaintext' | 'markdown')[];
}

interface JobFile {
  path: string;
  language?: string;
  /**
   * Lines of the change with context, each with its anchor id when it is a
   * changed line: { kind: "+" | "-" | " ", line: number, anchor?: string, text: string }.
   */
  lines: { kind: '+' | '-' | ' '; line: number; anchor?: string; text: string }[];
}

interface JobFacts {
  /** Per changed line: run count, and up to three observed executions. */
  lines: { anchor: string; count: number; executions?: { iteration: number; values: [string, string][] }[] }[];
  /** First divergence per test, as one-line summaries. */
  divergence?: string[];
  /** The call tree of each group, as indented text. */
  callTrees?: string[];
}

interface ExplainResult {
  story?: {
    gist: string;
    groups: { title: string; gist: string; detail?: string; hunks: string[] }[];
  };
  explanations?: {
    target: string;           // an anchor id from the job
    gist: string;
    before?: string;
    detail?: string;
    predicted?: { when?: string; values: { name: string; value: string }[] };
  }[];
  answer?: string;            // for "ask"
  /** The model that wrote it, as the service reports it. */
  model?: string;
}
```

## 3. Rules for servers

- The server MUST validate every result: unknown fields are dropped, text is
  cut to the limits, targets that were not in the job are dropped, and a
  result that holds nothing usable is a failure (`ProducerFailed`).
- The server MUST strip control characters and invisible characters (C1
  controls, zero-width characters, bidirectional overrides, the byte-order
  mark) from every text field before storing it. See
  [security.md §5](security.md#5-untrusted-text).
- The server MUST drop `predicted` values for any line that has an observed
  execution, or that a test run reached. Predictions exist only where nothing
  ran.
- The server MUST record provenance for every claim: producer, model, prompt
  id and version (and SHOULD record a hash of the prompt template), style,
  and time.
- A prompt's version MUST change whenever the prompt changes in a way that
  could change answers. Claims made with an older prompt version are still
  valid and stay pinned; a client MAY offer to regenerate them.
- The server SHOULD give the explainer the facts it has (`facts`), so that
  explanations rest on observed values rather than guesses. An explanation
  written with facts is still a claim.
- The server SHOULD record, as `inputHash` in the claim's provenance, a hash
  of the job (files, targets, facts, style, prompt). A claim is not
  regenerated when this hash changes; it is pinned. A client MAY show that it
  was written from older facts.

## 4. Authored data

A coding agent knows why it made a change. DCP lets it say so, with
provenance `authored`, so that reviewers see intent from the source rather than
a model's reconstruction of it.

There are three ways to write authored data:

1. **Over the protocol**: `dcp/annotate` ([messages.md](messages.md#dcpannotate)).
2. **From the CLI**, for agents and commit hooks:

   ```sh
   dcp annotate --base origin/main --head HEAD --author my-agent/1.4 < intent.json
   ```

   `intent.json` has the shape of `AnnotateParams` without `changeset`.
   A `post-commit` hook is a natural place to call it.
3. **From commit messages**: a server MAY use commit subjects and bodies of
   the commits in `base..head` as an authored gist for the story, with the
   committer as the producer. It MUST NOT treat a commit message as anything
   but text to show.

Rules:

- Authored claims are stored like other claims (storage.md §7), with
  `provenance.kind: "authored"` and `producer` naming the agent or tool.
- A server SHOULD prefer an authored story to a predicted one, and SHOULD
  show authored explanations first.
- An explainer that writes later explanations SHOULD be given the authored
  claims, and SHOULD say where the code does not do what the author claims.
  This is one of the most useful things a review tool can surface.
- Authored is not the same as true. Clients MUST NOT present authored claims
  as verified.

## Open questions

1. **Standard prompt.** Should DCP publish a reference prompt (and its
   version) so that explanations from different servers are comparable, or
   leave prompts entirely to implementers?
2. **Contradiction findings.** When an explanation disagrees with an authored
   claim, should that be a `finding` of a defined kind, so that every client
   can show it the same way?
3. **Agent identity.** `producer` is self-reported. Is a signature (for
   example, a signed DCP commit) needed for authored data from CI agents?
