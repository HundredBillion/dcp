# Worked Example

Status: **Draft `2026-11-27`**. Non-normative.

One small Python change, followed through DCP from the diff to the stored
tree. SHAs and hashes are illustrative: blob and commit SHAs are shortened to
8 digits with `…`, and ids are made up but have the right shape.

## 1. The change

`cart.py` on **base** (`3f9a2c1e…`):

```python
1  def total(items, discount):
2      subtotal = sum(i.price * i.qty for i in items)
3      return subtotal - discount
4
5
6  def checkout(cart, discount):
7      return {"total": total(cart.items, discount)}
```

`cart.py` on **head** (`8b04d7aa…`):

```python
1  def total(items, discount):
2      subtotal = sum(i.price * i.qty for i in items)
3      if discount < 0:
4          raise ValueError("negative discount")
5      capped = min(discount, subtotal)
6      print(f"discount capped at {capped}")
7      return subtotal - capped
8
9
10 def checkout(cart, discount):
11     return {"total": total(cart.items, discount)}
```

The test, unchanged, loops three times:

```python
# tests/test_cart.py
from cart import Cart, Item, checkout

def test_total_never_negative():
    cart = Cart([Item(price=10, qty=2)])
    for discount in (0, 5, 50):
        assert checkout(cart, discount)["total"] >= 0
```

On base the third turn gives `20 - 50 = -30` and the test fails. On head the
discount is capped at the subtotal and it passes.

## 2. Anchors

| Id | Side | Blob | Range (storage) | Line |
| --- | --- | --- | --- | --- |
| `a3f1e2d4c5b60713` | head | `6b1f0c2a…` | `[2,0,3,0]` | 3 `if discount < 0:` |
| `a8b27c0d91e4f5a2` | head | `6b1f0c2a…` | `[3,0,4,0]` | 4 `raise ValueError(…)` |
| `a4d1c0e9b7f23a51` | head | `6b1f0c2a…` | `[4,0,5,0]` | 5 `capped = min(…)` |
| `a1b2c3d4e5f60718` | head | `6b1f0c2a…` | `[5,0,6,0]` | 6 `print(…)` |
| `a9e0b3cc12d4f871` | head | `6b1f0c2a…` | `[6,0,7,0]` | 7 `return subtotal - capped` |
| `a7700f2e19b4d6c3` | base | `2d7e9a41…` | `[2,0,3,0]` | 3 `return subtotal - discount` |
| `a6e5d4c3b2a19087` | head | `6b1f0c2a…` | `[0,0,1,0]` | `def total` (function) |
| `a55aa55aa55aa551` | head | `6b1f0c2a…` | `[9,0,10,0]` | `def checkout` (function) |
| `a0f9e8d7c6b5a493` | base | `2d7e9a41…` | `[0,0,1,0]` | `def total` (function, base) |

The hunk replaces base line 3 with head lines 3–7. Its id is
`h0c4b1d27e9a35f86`.

## 3. Generation

```sh
$ dcp review 3f9a2c1e..8b04d7aa
story      1 group, 1 step                          derived + predicted
tests      tests/test_cart.py::test_total_never_negative (covers total)
trace      head ×2 attempts, base ×2 attempts       4 runs
explain    cart.py                                  5 lines
untested   1 changed line no test runs: cart.py:4
differs    test_total_never_negative: return of total() is 0, was -30, at iteration 3
stored     refs/dcp/8b04d7aa…/3f9a2c1e…  refs/dcp-trace/8b04d7aa…/3f9a2c1e…
```

The server found `total()` changed, asked the tracer which tests reach it
(`tracer/discover`), ran the one test twice on each side in separate
worktrees, and asked the explainer for gists, giving it the observed values.

## 4. `dcp/story`

```json
{
  "changeset": { "base": "3f9a2c1e…", "head": "8b04d7aa…" },
  "gist": "The cart total can no longer go below zero: the discount is capped at the subtotal",
  "groups": [
    {
      "id": "g1",
      "order": 0,
      "orderBasis": "run",
      "title": "Cap the discount",
      "gist": "total() refuses a negative discount and never subtracts more than the subtotal",
      "dependsOn": [],
      "hunks": ["h0c4b1d27e9a35f86"],
      "steps": [
        {
          "id": "s1",
          "order": 0,
          "name": "total()",
          "location": {
            "anchor": "a3f1e2d4c5b60713", "path": "cart.py", "side": "head", "blob": "6b1f0c2a…",
            "range": { "start": { "line": 2, "character": 0 }, "end": { "line": 7, "character": 0 } }
          },
          "lines": ["a3f1e2d4c5b60713", "a4d1c0e9b7f23a51", "a1b2c3d4e5f60718", "a9e0b3cc12d4f871", "a8b27c0d91e4f5a2"],
          "node": "n2"
        }
      ],
      "summary": { "changedLines": 6, "untested": 1, "differs": 1 },
      "provenance": {
        "kind": "predicted",
        "producer": { "name": "dcp-explain", "version": "0.1.0" },
        "model": "example-model-1",
        "prompt": { "id": "dcp.story", "version": "1" },
        "created": "2026-11-27T10:15:04Z"
      }
    }
  ],
  "ungrouped": [],
  "status": { "status": "ready" },
  "provenance": {
    "kind": "predicted",
    "producer": { "name": "dcp-explain", "version": "0.1.0" },
    "model": "example-model-1",
    "prompt": { "id": "dcp.story", "version": "1" },
    "created": "2026-11-27T10:15:04Z"
  }
}
```

The step's `lines` are in run order: line 3 first, then 5, 6, 7; line 4 never
ran, so it comes last. `changedLines` counts the removed base line too.

## 5. `dcp/callTree` for `g1`

```json
{
  "group": "g1",
  "side": "head",
  "roots": [
    {
      "id": "n0", "name": "test_total_never_negative", "kind": "test",
      "changed": false, "context": true, "edge": "call",
      "children": [
        {
          "id": "n1", "name": "checkout()", "kind": "function",
          "changed": false, "context": true, "edge": "call", "count": 3,
          "children": [
            {
              "id": "n2", "name": "total()", "kind": "function",
              "changed": true, "context": false, "edge": "call", "count": 1,
              "step": "s1", "outputChunks": 3, "children": []
            }
          ]
        }
      ]
    }
  ],
  "status": { "status": "ready" },
  "provenance": {
    "kind": "observed",
    "producer": { "name": "dcp-python", "version": "0.1.0" },
    "created": "2026-11-27T10:15:09Z",
    "runs": ["r3c9e11a0-h1-7f2a"]
  }
}
```

Read as an indented stack: the test calls `checkout()` three times (×3), and
each call calls the changed `total()` once. `checkout()` is unchanged context.

## 6. `dcp/lineValues` for line 7, with before

```json
[
  {
    "location": {
      "anchor": "a9e0b3cc12d4f871", "path": "cart.py", "side": "head", "blob": "6b1f0c2a…",
      "range": { "start": { "line": 6, "character": 0 }, "end": { "line": 7, "character": 0 } }
    },
    "status": { "status": "ready" },
    "executions": [
      { "run": "r3c9e11a0-h1-7f2a", "seq": 8,  "iteration": 1, "node": "n2", "stable": true,
        "values": [ { "name": "subtotal", "repr": "20", "type": "int", "access": "read" },
                    { "name": "capped", "repr": "0", "type": "int", "access": "read" },
                    { "name": "return", "repr": "20", "type": "int", "access": "write" } ] },
      { "run": "r3c9e11a0-h1-7f2a", "seq": 17, "iteration": 2, "node": "n2", "stable": true,
        "values": [ { "name": "subtotal", "repr": "20", "type": "int", "access": "read" },
                    { "name": "capped", "repr": "5", "type": "int", "access": "read" },
                    { "name": "return", "repr": "15", "type": "int", "access": "write" } ] },
      { "run": "r3c9e11a0-h1-7f2a", "seq": 26, "iteration": 3, "node": "n2", "stable": true,
        "values": [ { "name": "subtotal", "repr": "20", "type": "int", "access": "read" },
                    { "name": "capped", "repr": "20", "type": "int", "access": "read" },
                    { "name": "return", "repr": "0", "type": "int", "access": "write" } ] }
    ],
    "before": {
      "pairedWith": [
        { "anchor": "a7700f2e19b4d6c3", "path": "cart.py", "side": "base", "blob": "2d7e9a41…",
          "range": { "start": { "line": 2, "character": 0 }, "end": { "line": 3, "character": 0 } } }
      ],
      "pairing": "replaced",
      "executions": [
        { "run": "r5d02b7e4-b1-c03e", "seq": 4,  "iteration": 1, "stable": true,
          "values": [ { "name": "subtotal", "repr": "20" }, { "name": "discount", "repr": "0" },
                      { "name": "return", "repr": "20" } ] },
        { "run": "r5d02b7e4-b1-c03e", "seq": 9,  "iteration": 2, "stable": true,
          "values": [ { "name": "subtotal", "repr": "20" }, { "name": "discount", "repr": "5" },
                      { "name": "return", "repr": "15" } ] },
        { "run": "r5d02b7e4-b1-c03e", "seq": 14, "iteration": 3, "stable": true,
          "values": [ { "name": "subtotal", "repr": "20" }, { "name": "discount", "repr": "50" },
                      { "name": "return", "repr": "-30" } ] }
      ]
    }
  }
]
```

Only attempt 1 is shown; with two attempts of equal values, `stable` is
`true`. Line 7 is paired with the base line it replaced, so a client can show
`return 0, was -30` at iteration 3.

For untested line 4 the result has no executions, but has a prediction:

```json
{
  "location": { "anchor": "a8b27c0d91e4f5a2", "path": "cart.py", "side": "head", "blob": "6b1f0c2a…",
                "range": { "start": { "line": 3, "character": 0 }, "end": { "line": 4, "character": 0 } } },
  "status": { "status": "none", "reason": "untested" },
  "executions": [],
  "predicted": {
    "when": "if total() were called with discount = -5",
    "values": [ { "name": "discount", "repr": "-5" } ],
    "provenance": { "kind": "predicted", "producer": { "name": "dcp-explain", "version": "0.1.0" },
                    "model": "example-model-1", "prompt": { "id": "dcp.explain", "version": "1" },
                    "created": "2026-11-27T10:15:12Z" }
  }
}
```

## 7. `dcp/output` for line 6

```json
[
  {
    "run": "r3c9e11a0-h1-7f2a", "seq": 7, "stream": "stdout",
    "text": "discount capped at 0\n",
    "writtenBy": {
      "location": { "anchor": "a1b2c3d4e5f60718", "path": "cart.py", "side": "head", "blob": "6b1f0c2a…",
                    "range": { "start": { "line": 5, "character": 0 }, "end": { "line": 6, "character": 0 } } },
      "execution": { "run": "r3c9e11a0-h1-7f2a", "seq": 6 },
      "attribution": "exact"
    }
  },
  { "run": "r3c9e11a0-h1-7f2a", "seq": 16, "stream": "stdout", "text": "discount capped at 5\n",
    "writtenBy": { "location": { "anchor": "a1b2c3d4e5f60718", "path": "cart.py", "side": "head", "blob": "6b1f0c2a…",
      "range": { "start": { "line": 5, "character": 0 }, "end": { "line": 6, "character": 0 } } },
      "execution": { "run": "r3c9e11a0-h1-7f2a", "seq": 15 }, "attribution": "exact" } },
  { "run": "r3c9e11a0-h1-7f2a", "seq": 25, "stream": "stdout", "text": "discount capped at 20\n",
    "writtenBy": { "location": { "anchor": "a1b2c3d4e5f60718", "path": "cart.py", "side": "head", "blob": "6b1f0c2a…",
      "range": { "start": { "line": 5, "character": 0 }, "end": { "line": 6, "character": 0 } } },
      "execution": { "run": "r3c9e11a0-h1-7f2a", "seq": 24 }, "attribution": "exact" } }
]
```

The chunk at `seq` 7 was written by the execution of line 6 at `seq` 6. The
link goes both ways: from line 6 a client finds these chunks; from the text
"discount capped at 20" it finds line 6, iteration 3.

## 8. `dcp/divergence`

```json
[
  {
    "test": "tests/test_cart.py::test_total_never_negative",
    "diverges": true,
    "first": {
      "kind": "value",
      "base": { "execution": { "run": "r5d02b7e4-b1-c03e", "seq": 15 },
                "location": { "anchor": "a0f9e8d7c6b5a493", "path": "cart.py", "side": "base", "blob": "2d7e9a41…",
                              "range": { "start": { "line": 0, "character": 0 }, "end": { "line": 1, "character": 0 } } } },
      "head": { "execution": { "run": "r3c9e11a0-h1-7f2a", "seq": 27 },
                "location": { "anchor": "a6e5d4c3b2a19087", "path": "cart.py", "side": "head", "blob": "6b1f0c2a…",
                              "range": { "start": { "line": 0, "character": 0 }, "end": { "line": 1, "character": 0 } } } },
      "value": { "name": "return", "base": "-30", "head": "0" },
      "summary": "total() returns 0, was -30, at iteration 3"
    },
    "differs": ["a9e0b3cc12d4f871"],
    "provenance": { "kind": "observed", "producer": { "name": "dcp-server", "version": "0.1.0" },
                    "created": "2026-11-27T10:15:20Z",
                    "runs": ["r5d02b7e4-b1-c03e", "r3c9e11a0-h1-7f2a"] }
  }
]
```

Iterations 1 and 2 behave the same on both sides. The output written by line
6 is not compared, because it comes from a changed line. The first difference
is the return value of `total()` on the third turn of the loop.

## 9. The stored tree

```
$ store="$(git rev-parse --path-format=absolute --git-common-dir)/dcp"
$ git --git-dir="$store" ls-tree -r --name-only refs/dcp/8b04d7aa…/3f9a2c1e…
anchors.json
counts.json
explain/cart.py.json
manifest.json
runs/r3c9e11a0-h1-7f2a.json
runs/r3c9e11a0-h2-91bd.json
runs/r5d02b7e4-b1-c03e.json
runs/r5d02b7e4-b2-4a10.json
story/c51e0a9d2b7f4c83.json

$ git --git-dir="$store" ls-tree -r --name-only refs/dcp-trace/8b04d7aa…/3f9a2c1e…
divergence.json
manifest.json
output/4e1a9c07d3b2f685/r3c9e11a0-h1-7f2a.jsonl
output/4e1a9c07d3b2f685/r3c9e11a0-h2-91bd.jsonl
trace/4e1a9c07d3b2f685/r3c9e11a0-h1-7f2a.jsonl
trace/4e1a9c07d3b2f685/r3c9e11a0-h2-91bd.jsonl
trace/4e1a9c07d3b2f685/r5d02b7e4-b1-c03e.jsonl
trace/4e1a9c07d3b2f685/r5d02b7e4-b2-4a10.jsonl
```

Base runs print nothing, so they have no output files.

`manifest.json`:

```json
{
  "storageVersion": 1,
  "protocolVersion": "2026-11-27",
  "base": "3f9a2c1e…",
  "head": "8b04d7aa…",
  "created": "2026-11-27T10:15:21Z",
  "producers": [
    { "name": "dcp-server", "version": "0.1.0", "role": "server" },
    { "name": "dcp-python", "version": "0.1.0", "role": "tracer" },
    { "name": "dcp-explain", "version": "0.1.0", "role": "explainer" }
  ],
  "contains": ["anchors", "story", "explain", "runs", "counts"],
  "redaction": { "rules": "dcp-default", "version": "1" }
}
```

`runs/r3c9e11a0-h1-7f2a.json`:

```json
{
  "id": "r3c9e11a0-h1-7f2a",
  "test": "tests/test_cart.py::test_total_never_negative",
  "side": "head",
  "attempt": 1,
  "status": "passed",
  "inputHash": "i3c9e11a0b2d4f681",
  "inputs": {
    "tracer": { "name": "dcp-python", "version": "0.1.0" },
    "toolchain": "cpython-3.13.1-linux-x86_64",
    "test": "tests/test_cart.py::test_total_never_negative",
    "command": ["python", "-m", "pytest", "-q", "{test}"],
    "env": { "PYTHONHASHSEED": "0" },
    "watch": ["a1b2c3d4e5f60718", "a3f1e2d4c5b60713", "a4d1c0e9b7f23a51", "a8b27c0d91e4f5a2", "a9e0b3cc12d4f871"],
    "deps": [["cart.py", "6b1f0c2a…"], ["tests/test_cart.py", "90ac41e7…"], ["uv.lock", "17de03b5…"]]
  },
  "durationMs": 412,
  "started": "2026-11-27T10:15:07Z",
  "counts": {
    "a3f1e2d4c5b60713": 3,
    "a8b27c0d91e4f5a2": 0,
    "a4d1c0e9b7f23a51": 3,
    "a1b2c3d4e5f60718": 3,
    "a9e0b3cc12d4f871": 3
  },
  "calls": [
    { "callee": "a55aa55aa55aa551", "caller": null, "edge": "call", "count": 3, "firstSeq": 2 },
    { "callee": "a6e5d4c3b2a19087", "caller": "a55aa55aa55aa551", "edge": "call", "count": 3, "firstSeq": 3 }
  ]
}
```

`trace/4e1a9c07d3b2f685/r3c9e11a0-h1-7f2a.jsonl` (first turn of the loop,
then the end):

```jsonl
{"t":"run","run":"r3c9e11a0-h1-7f2a","test":"tests/test_cart.py::test_total_never_negative","side":"head","attempt":1}
{"t":"x","s":4,"a":"a3f1e2d4c5b60713","i":1,"n":"n2","v":[["discount","0","int",0]]}
{"t":"x","s":5,"a":"a4d1c0e9b7f23a51","i":1,"n":"n2","v":[["discount","0","int",0],["subtotal","20","int",0],["capped","0","int",1]]}
{"t":"x","s":6,"a":"a1b2c3d4e5f60718","i":1,"n":"n2","v":[["capped","0","int",0]]}
{"t":"x","s":8,"a":"a9e0b3cc12d4f871","i":1,"n":"n2","v":[["subtotal","20","int",0],["capped","0","int",0],["return","20","int",1]]}
{"t":"end","s":29,"status":"passed"}
```

`output/4e1a9c07d3b2f685/r3c9e11a0-h1-7f2a.jsonl`:

```jsonl
{"t":"run","run":"r3c9e11a0-h1-7f2a"}
{"t":"o","s":7,"st":1,"x":"discount capped at 0\n","by":["a1b2c3d4e5f60718",6],"at":"e"}
{"t":"o","s":16,"st":1,"x":"discount capped at 5\n","by":["a1b2c3d4e5f60718",15],"at":"e"}
{"t":"o","s":25,"st":1,"x":"discount capped at 20\n","by":["a1b2c3d4e5f60718",24],"at":"e"}
```

`explain/cart.py.json` (one of five claims shown):

```json
{
  "path": "cart.py",
  "claims": [
    {
      "id": "c2f8a61d0e4b9c37",
      "target": "line",
      "anchor": "a4d1c0e9b7f23a51",
      "side": "head",
      "gist": "never take off more than the cart is worth",
      "before": "the whole discount was taken off, even past zero",
      "detail": { "kind": "plaintext", "value": "min() keeps the smaller of the discount and the subtotal. With a 20 subtotal, a 50 discount becomes 20, so the total is 0 instead of -30." },
      "provenance": {
        "kind": "predicted",
        "producer": { "name": "dcp-explain", "version": "0.1.0" },
        "model": "example-model-1",
        "prompt": { "id": "dcp.explain", "version": "1", "hash": "9d0e…" },
        "created": "2026-11-27T10:15:12Z",
        "inputHash": "i8a7b6c5d4e3f2a10"
      }
    }
  ]
}
```

The explanation's detail uses the observed numbers because the explainer was
given them (explainers.md §3). It is still a claim: provenance `predicted`.

## 10. Sharing

```sh
dcp push origin                       # story, explanations, counts: no values
# Traces only after the user opts in (security.md §4):
dcp push origin --with-traces
```

A teammate fetches, and their viewer reads the same tree. If CI also ran
`dcp review` for this changeset, `dcp merge origin` unions the two: the four
local runs and CI's runs are all kept (different run ids), the explanation
claims are unioned by id, and `counts.json` is rebuilt.
