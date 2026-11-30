# DCP Storage Format

Status: **Draft `2026-11-27`**. `storageVersion: 1`.

DCP data is saved as git objects in the repository's **DCP store**: a bare
git repository of its own, kept inside the repository's git directory (§2).
It can be pushed, fetched and read with plain git, by any tool, with no DCP
server running, and it never shows among the repository's refs or in its
history.

The stored format is **not** a dump of protocol messages. LSIF stored LSP-shaped
messages and proved large and slow to query; SCIP replaced it with a compact
format designed for storage. DCP's stored format is designed the same way:
compact records, short ids, one table of anchors, and a layout that merges
without conflicts.

## 1. Requirements summary

- Data MUST be stored as git objects in the DCP store (§2.1), under the refs
  in §2.2 and §2.3. Nothing is written to the working tree, to the
  repository's refs, or to the commits under review.
- Places in code MUST be stored as content anchors (§4), never as file and
  line alone.
- Facts MUST be keyed by their input hash (§6). Claims MUST be pinned with
  provenance (§7).
- Two copies of the same ref made on different machines MUST merge without
  conflicts (§8).
- Runtime values and output MUST be stored apart from everything else, under
  a ref that is not pushed by default (§2.2, [security.md §4](security.md#4-sharing-traces)).
- Data for a working copy that is not committed MUST be stored under the
  working-copy refs (§2.3), and MUST NOT be pushed.

## 2. The DCP store and its refs

### 2.1 The DCP store

The DCP store is a bare git repository at `<git-common-dir>/dcp`:

```sh
store="$(git rev-parse --path-format=absolute --git-common-dir)/dcp"   # e.g. .git/dcp
git --git-dir="$store" for-each-ref refs/dcp/
```

- The first writer creates it (`git init --bare`). A reader MUST treat a
  missing store as "no data".
- All worktrees of a repository share one store, because it is under the
  common git directory, not a worktree's own.
- Everything in this document that names a ref names a ref of the store. The
  repository itself gets no DCP refs and no DCP objects.

Why a store of its own: refs in the repository itself, even outside
`refs/heads/`, show in `git log --all`, in graph views (gitk, tig, lazygit),
and in `git push --mirror`, and their objects grow the repository's packs. In
a store of their own, none of this happens, and deleting the store forgets all
DCP data and touches nothing else.

The store MUST NOT list the repository's objects in `objects/info/alternates`,
and it needs none of them. Nothing in the store links to an object of the
repository at the git level: anchors (§4) name blobs only as text. With
alternates, git would skip writing an object the repository already has, and
the repository's garbage collection could later delete it from under the
store.

A reader therefore reads DCP files from the store and file contents from the
repository: an anchor's blob, and the trees that say which path holds it, are
the repository's.

### 2.2 Refs

| Ref | Holds | Pushed by default |
| --- | --- | --- |
| `refs/dcp/<head-sha>/<base-sha>` | Story, call trees, explanations, run index, run counts, findings, diagrams | Yes, if the user pushes `refs/dcp/*` |
| `refs/dcp-trace/<head-sha>/<base-sha>` | Line values, output, divergence | No: opt-in |

- `<head-sha>` and `<base-sha>` are full commit SHAs.
- Each ref points at a **DCP commit** (§3). A ref stores exactly one changeset.
- The base is part of the name because explanations and stories depend on it,
  and one head is often reviewed against more than one base (a PR that is
  retargeted, a stack). Files that do not depend on the base (head-side runs)
  are byte-identical across bases, so git stores them once.
- To find data for a head when the base is not known, a reader lists
  `refs/dcp/<head-sha>/*`.

### 2.3 Working copies

Changes not committed yet have no commit to name their data by. DCP names it
by the **tree** of the working copy instead:

| Ref | Holds | Pushed |
| --- | --- | --- |
| `refs/dcp-wip/<tree-sha>/<base-sha>` | As `refs/dcp/…` | Never |
| `refs/dcp-wip-trace/<tree-sha>/<base-sha>` | As `refs/dcp-trace/…` | Never |

- `<tree-sha>` is the tree of the working copy as it is on disk, untracked
  files included and ignored files left out: copy the index to a temporary
  index file, then `git add --all` and `git write-tree` with
  `GIT_INDEX_FILE` set to it. The same content always gives the same tree.
  The real index and HEAD are not touched.
- A writer MAY create objects in the repository to do this, as
  `git stash create` does, and MAY make a commit of the tree to check it out
  (a tracer needs one). It MUST NOT point a ref at them; git's garbage
  collection removes them in time.
- The DCP commit has the trailers of §3, with `Dcp-Head` set to the commit
  HEAD was at, and one more: `Dcp-Tree: <tree-sha>`.
- Its manifest has `workingCopy` (§9): the tree, and the blob of every file
  the change touches, so a reader can tell which files were edited since.

#### 2.3.1 Finding data

A reader shows one of three views of a branch: its **commits** (base..HEAD),
its **staged** changes (HEAD..index), or its **unstaged** changes
(index..the files on disk). It reads, best first:

| View | Data read |
| --- | --- |
| Commits | `refs/dcp/<HEAD>/<base>`; else `refs/dcp-wip/<tree of HEAD>/<base>`, stored before that exact content was committed; else the newest `refs/dcp-wip/*/<base>` whose `Dcp-Head` is HEAD. |
| Staged, unstaged | The newest `refs/dcp-wip/*/<base>` whose `Dcp-Head` is HEAD; then `refs/dcp/<HEAD>/<base>` for the blobs the first has no data for (the side before an unstaged change is often HEAD's content). |

In every view, a reader MUST use a fact or claim only where the file's blob on
the side shown is the anchor's blob. A file whose blob differs from the one
its `workingCopy.files` gives is **stale**. A reader shows no facts for it,
rather than facts of other content, and SHOULD say that it was edited since
it was traced. Other files keep theirs.

#### 2.3.2 Promotion

When HEAD's tree is the tree of a working copy's data, that data describes the
commit. A writer **promotes** it: it writes `refs/dcp/<HEAD>/<base>` (and the
trace ref) as a new DCP commit whose parent is the working copy's commit, with
the manifest's `head` set to HEAD, `workingCopy` removed and `promotedFrom`
added, and then deletes the working-copy refs.

- A writer MUST promote before it pushes (§2.4), so a commit's data is
  shared under the commit's name.
- Readers do not depend on promotion: the commits view finds the data by
  tree (§2.3.1).
- A changed commit message, or an amend that changes no files, keeps the
  tree, so its data is still found.

#### 2.3.3 Pruning

A writer SHOULD keep only the newest few working copies' data per base
(default 5), and delete what it has promoted.

### 2.4 Sharing

Nothing is shared unless the user pushes it. On a remote, the data lives in
the remote repository itself, under the same ref names: a hosting service
gives one repository per project. A plain clone or fetch asks only for
`refs/heads/*` and `refs/tags/*`, so it never downloads DCP data.

```sh
dcp push origin                  # refs/dcp/*: stories, explanations, counts
dcp push origin --with-traces    # and refs/dcp-trace/*: only after review (security.md §4)
dcp fetch origin                 # the remote's refs/dcp/* into the store's
                                 # refs/dcp-remote/origin/*, then merged (§8)

# The same with plain git:
git --git-dir="$store" push "$(git remote get-url origin)" 'refs/dcp/*:refs/dcp/*'
git --git-dir="$store" fetch "$(git remote get-url origin)" '+refs/dcp/*:refs/dcp-remote/origin/*'
```

- A remote's data is fetched to a separate namespace and merged by DCP, never
  force-fetched over local data.
- Working-copy refs (§2.3) MUST NOT be pushed.

## 3. The DCP commit

- The commit's tree holds the layout in §3.1 or §3.2.
- Its parent is the previous commit of the same ref, if any, so the ref keeps
  a history of regenerations. A merge (§8) has two or more parents.
- Its author and committer SHOULD be a generic identity (default
  `DCP <dcp@invalid>`), not the user's, so that pushed DCP data does not carry
  personal details. A writer MAY let the user configure this.
- Its message is `dcp: <base-sha>..<head-sha>` followed by git trailers:

```
dcp: 3f9a2c1e..8b04d7aa

Dcp-Storage-Version: 1
Dcp-Base: 3f9a2c1e…
Dcp-Head: 8b04d7aa…
```

The DCP commit MUST NOT have the reviewed commits as parents. They are not in
the store (§2.1), and DCP data must never appear in a branch's history.
(Readers MUST NOT rely on DCP refs to keep the reviewed commits alive; see §10
for garbage collection.)

### 3.1 Tree of `refs/dcp/<head>/<base>`

```
manifest.json                 changeset, producers, versions, what is present
anchors.json                  the anchor table (§4)
story/<claim-id>.json         one story, with its call trees (one file per producer)
explain/<path>.json           explanation claims for one changed file
runs/<run-id>.json            one run: what ran, its inputs, per-line counts (no values)
counts.json                   derived index of run counts (§8.3)
findings/<claim-id>.json      optional: one finding each
diagrams/<claim-id>.json      optional: one diagram each
```

### 3.2 Tree of `refs/dcp-trace/<head>/<base>`

```
manifest.json
trace/<test-key>/<run-id>.jsonl    executions and values, one run per file
output/<test-key>/<run-id>.jsonl   output chunks, one run per file
divergence.json                    derived: first divergence per test (beforeAfter)
```

- `<path>` is the file's path on the head side (or the base side for a
  deleted file), with `.json` added. `explain/src/cart.py.json` holds claims
  for `src/cart.py`.
- `<test-key>` is the first 16 hex digits of the SHA-256 of the test id. It
  keeps file names short and safe. The test id itself is in `runs/<run-id>.json`.
- `<run-id>` is defined in §6.2.
- `<claim-id>` is defined in §7.

All JSON is UTF-8, without a byte-order mark. Files that are hashed (§6, §7)
use the JSON Canonicalization Scheme (RFC 8785) for the bytes that are hashed;
the stored file MAY be formatted differently.

## 4. Content anchors

An anchor names a place in code by content: **a blob SHA and a range in that
blob**.

```json
{ "blob": "e69de29bb2d1d6434b8b29ae775ad8c2e48c5391", "range": [2, 0, 3, 0] }
```

- `range` is `[startLine, startByte, endLine, endByte]`: zero-based lines,
  UTF-8 byte offsets in the line, half-open (the end is not included).
  A whole-line anchor for line 2 is `[2, 0, 3, 0]`.
- Storage never uses UTF-16. The server converts to the negotiated position
  encoding on the wire.

### 4.1 Anchor ids

```
anchorId = "a" + hex(sha256("dcp-anchor\0" + blob + "\0" + join(range, ",")))[0:16]
```

The same place always has the same id, on every machine. Ids are used
everywhere else in the tree; `anchors.json` is the only place that spells
anchors out:

```json
{
  "a4d1c0e9b7f23a51": { "blob": "6b1f…", "range": [2, 0, 3, 0] },
  "a9e0b3cc12d4f871": { "blob": "6b1f…", "range": [3, 0, 4, 0] }
}
```

An anchor holds no path and no side. The same blob may sit at two paths, and a
file's path may change while its content stays. The path and side of a claim
or fact are stored with it, as hints; the anchor is the truth.

### 4.2 Why content anchors

- A file:line pair breaks on any edit above the line. A blob and range breaks
  only if that exact content is gone.
- When a rebase leaves a file's content unchanged, every anchor in it is still
  valid, with the same id. Nothing needs to be rewritten for that file.
- A reader can check an anchor: `git cat-file blob <blob>` and read the range.

## 5. Re-anchoring

When commits are rewritten (rebase, amend, squash), data stored for the old
head is carried to the new head. This works like `notes.rewriteRef` for git
notes: git's `post-rewrite` hook gives old → new commit pairs, and
`dcp rewrite` (run from that hook, or by the server on `dcp/didChangeHead`)
writes `refs/dcp/<new-head>/<new-base>` from `refs/dcp/<old-head>/<old-base>`.

The new base is the old base if it is still an ancestor of the new head;
otherwise the merge base of the new head with the branch the client names
(the PR's target). A writer MUST record the old ref in the new manifest's
`rewrittenFrom`.

For each file in the changeset:

1. **Blob unchanged.** Every anchor in it is unchanged. Claims are copied as
   they are. This is the common case after a rebase onto an unrelated change.
2. **Blob changed.** The writer diffs the old blob against the new blob. A
   claim's anchor is mapped to the new blob if its whole range falls on lines
   the diff leaves unchanged; the claim gets a new anchor id and keeps its id
   history in `reanchoredFrom`. Otherwise the claim is **orphaned**: it is
   not copied, and the count of orphaned claims is recorded in the manifest.
3. **File gone from the changeset.** Its claims are dropped.

Facts are never re-anchored by diffing. A fact is valid only for its inputs.
A run is copied to the new ref only if every entry of its dependency set
(§6.1) has the same blob at the new head; otherwise it is dropped and must be
regenerated. Because anchors in an unchanged blob keep their ids, a copied
run's records need no rewriting.

The story is copied if every hunk it names still exists (by hunk id, which is
derived from anchors). Otherwise it is dropped and regenerated; its
explanations, if anchored to lines, survive by the rules above.

## 6. Facts

Facts are line values, output, run counts, and call trees built from runs.
They are reproducible: the same inputs give the same facts (up to
flakiness, which [tracers.md §6](tracers.md#6-flakiness) handles).

### 6.1 Input hash

```
inputHash = "i" + hex(sha256(JCS({
  "tracer":  { "name": "dcp-python", "version": "0.1.0" },
  "toolchain": "cpython-3.13.1-linux-x86_64",
  "test": "tests/test_cart.py::test_total_never_negative",
  "command": ["python", "-m", "pytest", "-q", "{test}"],
  "env": { "PYTHONHASHSEED": "0" },
  "watch": ["a4d1c0e9b7f23a51", "a9e0b3cc12d4f871"],
  "deps": [["src/cart.py", "6b1f…"], ["tests/test_cart.py", "90ac…"], ["uv.lock", "17de…"]]
})))[0:16]
```

- `env` holds only the variables the tracer declares relevant (tracers.md
  §2), never the whole environment.
- `deps` is the **dependency set**: every source file the run loaded, with its
  blob, as the tracer reports it, plus lockfiles. A tracer that cannot report
  what it loaded MUST give the head tree SHA instead (`[["", "<tree-sha>"]]`),
  which is correct but invalidates on any change.
- `watch` is the set of anchors watched. Watching more lines makes a new
  fact.

A server MUST NOT run a test again if a run with the same input hash and
attempt number exists, unless asked (`dcp/invalidate` with `force`).

### 6.2 Run ids

```
runId = "r" + inputHash[1:9] + "-" + side[0] + attempt + "-" + random(4 hex)
e.g. "r3c9e11a0-h1-7f2a"
```

The random part makes two machines' runs of the same inputs distinct, so both
are kept on merge (which also gives free evidence of flakiness).

### 6.3 `runs/<run-id>.json`

```ts
interface StoredRun {
  id: string;
  test: string;
  side: 'base' | 'head';
  attempt: number;
  status: 'passed' | 'failed' | 'error' | 'timeout' | 'skipped';
  inputHash: string;
  inputs: {/* the object hashed in §6.1 */};
  durationMs: number;
  started: string;           // RFC 3339
  /** Executions per anchor in this run. Anchors watched but never reached are listed with 0. */
  counts: Record<string, number>;
  /** Per-line executions left out by the size cap (§11). */
  omitted?: Record<string, number>;
  /** Call edges among watched and connecting functions, for call trees. */
  calls?: StoredCall[];
}

interface StoredCall {
  /** A function, by the anchor of its definition line, or a name for unanchored code. */
  callee: string;
  caller: string | null;     // null for the test itself
  edge: 'call' | 'deferred' | 'process';
  /** Calls from this caller to this callee in the whole run. */
  count: number;
  firstSeq: number;          // orders calls in run order
}
```

Run records hold no values and no output, so they are safe to push with
`refs/dcp/*`. A command line in `inputs` MUST be redacted (security.md §4).

### 6.4 `trace/<test-key>/<run-id>.jsonl`

One JSON object per line. The first line is a header; the rest are events in
`seq` order. Keys are short because these files are the largest.

```jsonl
{"t":"run","run":"r3c9e11a0-h1-7f2a","test":"tests/test_cart.py::test_total_never_negative","side":"head","attempt":1}
{"t":"x","s":5,"a":"a4d1c0e9b7f23a51","i":1,"n":"n2","v":[["discount","0","int",0],["subtotal","20","int",0],["capped","0","int",1]]}
{"t":"x","s":6,"a":"a1b2c3d4e5f60718","i":1,"n":"n2","v":[["capped","0","int",0]]}
{"t":"x","s":8,"a":"a9e0b3cc12d4f871","i":1,"n":"n2","v":[["subtotal","20","int",0],["capped","0","int",0],["return","20","int",1]]}
{"t":"end","s":29,"status":"passed"}
```

| Key | Meaning |
| --- | --- |
| `t` | Record type: `run` (header), `x` (execution), `raise` (an exception or panic passed through a watched line), `end`. |
| `s` | `seq`: the event's position in the run, shared with output records. |
| `a` | Anchor id of the line. |
| `i` | Iteration: this is the line's nth execution in the run, 1-based. |
| `v` | Values: `[name, repr, type, access]`; access `0` = read, `1` = write. Optional fifth item: an object of flags, `{"tr": <full byte length>}` if truncated, `{"rd": "<rule-id>"}` if redacted. |
| `n` | Optional: call node id (matches `calls` in the run record). |
| `x` | For `raise`: the exception text, redacted and capped. |

Unstable values are not marked in the trace: stability is a comparison
between runs, and is computed on read (tracers.md §6).

### 6.5 `output/<test-key>/<run-id>.jsonl`

```jsonl
{"t":"run","run":"r3c9e11a0-h1-7f2a"}
{"t":"o","s":7,"st":1,"x":"discount capped at 0\n","by":["a1b2c3d4e5f60718",6],"at":"e"}
{"t":"o","s":16,"st":1,"x":"discount capped at 5\n","by":["a1b2c3d4e5f60718",15],"at":"e"}
```

| Key | Meaning |
| --- | --- |
| `s` | `seq`, in the same sequence as the trace's events. |
| `st` | Stream: `1` stdout, `2` stderr. |
| `x` | Text, UTF-8, invalid bytes replaced with U+FFFD. |
| `by` | `[anchorId, seq]`: the line and the execution that wrote it. Absent when no watched line did. |
| `at` | Attribution: `e` exact, `n` nearest. |
| `p` | Optional: a process node id, when another process wrote it. |
| `tr`, `rd` | As in §6.4. |

The pair (`trace`, `output`) of one run shares one `seq` space, so a reader
can interleave them in run order, and can go from a line to its output
(filter `by`) and from output to its line (read `by`).

## 7. Claims

Claims are explanations, stories, predicted values, findings and diagrams.
They are written by models or people, are not reproducible, and are pinned
once made.

```
claimId = "c" + hex(sha256(JCS(claim without "id"))) [0:16]
```

Because the id covers the content and the provenance, two machines that make
different claims for the same line get different ids, and both are kept.

### 7.1 `explain/<path>.json`

```ts
interface ExplainFile {
  path: string;
  claims: StoredExplanation[];  // sorted by id
}

interface StoredExplanation {
  id: string;
  /** "line" or "hunk"; group and changeset explanations live in the story. */
  target: 'line' | 'hunk';
  anchor: string;               // anchor id
  side: 'base' | 'head';
  gist: string;
  before?: string;
  detail?: { kind: 'plaintext' | 'markdown'; value: string };
  /** Predicted values, only for lines no test reaches. */
  predicted?: { when?: string; values: [string, string, string?][] };
  provenance: StoredProvenance;
  /** Anchor ids this claim had before re-anchoring (§5), oldest first. */
  reanchoredFrom?: string[];
}

interface StoredProvenance {
  kind: 'derived' | 'predicted' | 'authored';
  producer: { name: string; version?: string };
  model?: string;
  prompt?: { id: string; version: string; hash?: string };
  style?: string;
  created: string;
  /** The hash of what the producer was shown (the diff, the files): see explainers.md §3. */
  inputHash?: string;
}
```

### 7.2 `story/<claim-id>.json`

```ts
interface StoredStory {
  id: string;
  gist: string;
  detail?: { kind: string; value: string };
  groups: {
    id: string;
    order: number;
    orderBasis: 'run' | 'dependency' | 'authored';
    title: string;
    gist: string;
    detail?: { kind: string; value: string };
    dependsOn: string[];
    hunks: string[];             // hunk ids
    steps: { id: string; order: number; name: string; anchor: string; lines: string[] }[];
  }[];
  ungrouped: string[];
  /** Call trees by group id. Counts come from runs; absent for a derived tree. */
  callTrees: Record<string, StoredCallNode[]>;
  provenance: StoredProvenance;
}

interface StoredCallNode {
  id: string;
  name: string;
  kind: 'test' | 'entry' | 'function' | 'process' | 'external';
  changed: boolean;
  context: boolean;
  edge: 'call' | 'deferred' | 'process';
  count?: number;
  countRange?: [number, number];
  anchor?: string;
  step?: string;
  provenance?: 'observed' | 'derived' | 'predicted';
  children: StoredCallNode[];
}
```

A hunk id is `"h" + hex(sha256("dcp-hunk\0" + baseAnchorId + "\0" + headAnchorId))[0:16]`,
with an empty string for a missing side.

When several story files exist, a reader picks one: an `authored` story first,
then the newest `predicted` one. A writer MAY delete stories it supersedes, in
a new commit.

## 8. Merging

Two machines can produce data for the same changeset: a laptop and CI, or two
reviewers. Their refs then point at different commits. DCP merges them with
no conflicts by construction.

### 8.1 Prior art

git-appraise stores reviews as git notes (under `refs/notes/devtools/`), one
JSON object per line, and merges notes with git's `cat_sort_uniq` strategy:
concatenate, sort, drop duplicate lines. Merges never conflict, at the cost
of having no order and no deletion. DCP takes the same "union, never
conflict" approach, but at the level of **files in a tree** rather than lines
in a note: every file is either content-addressed or holds records with
content-addressed ids, so a union is always safe.

### 8.2 Rules

A merge of commits *A* and *B* for the same ref produces a commit with
parents *A* and *B* whose tree is built file by file:

| File | Merge rule |
| --- | --- |
| `runs/<id>.json`, `trace/…/<id>.jsonl`, `output/…/<id>.jsonl` | Union by file name. The same name never has different content (run ids are unique). If it does, the writer MUST keep *A*'s and record a warning in the manifest. |
| `story/<id>.json`, `findings/<id>.json`, `diagrams/<id>.json` | Union by file name (the name is a content hash). |
| `explain/<path>.json` | Union of `claims` by `id`, sorted by `id`. |
| `anchors.json` | Union by key. Values are identical by construction. |
| `counts.json`, `divergence.json` | Derived: recomputed from the merged runs (§8.3). |
| `manifest.json` | Rebuilt: producers are the union; `created` is the merge time; `mergedFrom` lists the parents. |
| Unknown files | Union by name; if both sides have different content, keep *A*'s and warn. |

A merge MUST NOT delete anything. Deletion happens only in a non-merge commit
made by one writer.

### 8.3 Derived indexes

`counts.json` and `divergence.json` are caches. They can always be rebuilt
from `runs/` and `trace/`. After a merge, or when a reader finds that an index
names a different set of runs than `runs/` holds, it MUST rebuild or ignore
the index.

```ts
interface CountsIndex {
  runs: string[];            // run ids this index was built from, sorted
  /** Per anchor: total executions over attempt 1 of each test (the lowest attempt present), and per test. */
  lines: Record<string, { total: number; byTest: Record<string, number> }>;
  /** Changed lines watched by some run but never reached. */
  untested: string[];
}
```

Counts use one attempt per test (the lowest attempt number present, per side
and machine), so repeats for flakiness do not multiply counts. When two
machines both ran attempt 1, the index uses the earlier `started` run; the
others still count as evidence of stability.

## 9. Versioning and compatibility

`manifest.json`:

```ts
interface Manifest {
  storageVersion: 1;
  protocolVersion: string;     // the DCP version of the writer, e.g. "2026-11-27"
  base: string;                // full SHA
  head: string;                // full SHA
  created: string;             // RFC 3339
  producers: { name: string; version?: string; role: 'tracer' | 'explainer' | 'agent' | 'server' }[];
  /** What this tree holds, so a reader need not list it. */
  contains: string[];          // e.g. ["story", "explain", "runs", "counts"]
  /** The redaction rules applied to traces (security.md §4), by id and version. */
  redaction?: { rules: string; version: string };
  /** The ref this was re-anchored from, if any (§5). */
  rewrittenFrom?: { head: string; base: string; orphaned: number };
  /** For a working copy's data (§2.3): its tree, and the blob of each file the change touches. */
  workingCopy?: { tree: string; files: Record<string, string> };
  /** For data promoted from a working copy's (§2.3.2). */
  promotedFrom?: { tree: string; base: string };
  mergedFrom?: string[];
  warnings?: string[];
}
```

- `storageVersion` is an integer. It changes only when an existing reader
  would misread the data. Adding fields or files does not change it.
- A reader MUST ignore fields and files it does not know.
- A reader MAY read data with a higher `storageVersion`, and MUST warn that
  some data may be missing or misread.
- A writer MUST NOT write to a ref whose `storageVersion` is higher than its
  own. It MAY create a sibling commit history only by replacing the ref when
  the user asks.
- A writer that merges MUST keep files it does not understand (§8.2).

## 10. Garbage collection

DCP refs keep DCP objects alive, but not the reviewed commits. A ref whose
head commit no longer exists is dead. `dcp gc` SHOULD delete DCP refs whose
head is unreachable from any branch or tag and is older than a configured age
(default 90 days), and DCP refs whose head is missing. It SHOULD also delete
working-copy refs whose `Dcp-Head` is gone, then run `git gc` in the store.

The repository's garbage collection never touches the store, and the store's
never touches the repository (§2.1).

## 11. Size limits

Writers MUST enforce these limits. A reader SHOULD reject a file that breaks
them, and MAY treat the rest of the tree as valid.

| Limit | Default | Hard maximum |
| --- | --- | --- |
| `repr` of one value | 256 bytes | 4 KiB |
| Values per execution | 16 | 64 |
| Executions kept per line per run | first 20 and last 5 | 1,000 |
| One output chunk | 8 KiB | 64 KiB |
| Output per run | 1 MiB | 16 MiB |
| One trace file | 8 MiB | 64 MiB |
| `gist` / `title` | 120 characters | 240 characters |
| `detail` | 2,000 characters | 16,000 characters |
| Whole `refs/dcp` tree | 16 MiB | 128 MiB |
| Whole `refs/dcp-trace` tree | 64 MiB | 512 MiB |

When executions are dropped, the run record's `omitted` says how many. When a
value or chunk is cut, `tr` gives its full length. Limits are per changeset
and configurable downward by the user, upward only to the hard maximum.

## Open questions

1. **Ref naming.** The design started with `refs/dcp/<head-sha>`. This draft
   uses `refs/dcp/<head-sha>/<base-sha>` because stories depend on the base.
   Is one ref per head, with bases as subtrees, better for hosting services
   that list refs?
2. **Hosting support.** Hosted git services may not show or even accept
   arbitrary refs. A fallback (an orphan branch `dcp-data`, or notes) may be
   needed. It would live in the remote only: locally the data stays in the
   store either way.
3. **Re-anchoring changed lines.** Claims on a line that was edited are
   orphaned. A fuzzy match (same text nearby) would keep more, but risks
   attaching an explanation to code it does not describe.
4. **Ref count.** One ref per reviewed changeset could mean thousands of refs
   in an active repository. Packing them (a single `refs/dcp` commit whose tree
   holds `<head>/<base>/…`) trades merge simplicity for fewer refs.
5. **SHA-256 repositories.** Anchor ids hash blob names, so they differ
   between SHA-1 and SHA-256 forms of the same repository. Acceptable?
6. **Sharing a working copy's data.** It is never pushed, so two people
   reviewing changes that are not committed cannot share it. Is that ever
   needed, beyond committing first?
7. **Deleting claims.** Merges never delete. How does a team retract a wrong
   explanation that has been pushed? A tombstone record is one option.
