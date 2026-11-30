# DCP Base Protocol

Status: **Draft `2026-11-27`**.

DCP reuses the base protocol of the Language Server Protocol (LSP 3.17).
Where this document says "as in LSP", the LSP 3.17 specification is
normative, and only the differences are written here. Reusing it means a
client that already speaks LSP (every major editor) can reuse its JSON-RPC
transport for DCP unchanged.

## 1. Transport

- A DCP server MUST support **stdio**: the client starts the server as a child
  process and talks over its standard input and output. Standard error is for
  logs and MUST NOT carry protocol messages.
- A server MAY also support a socket or a named pipe (`dcp serve --socket
  <path>`), as in LSP.
- A server MAY support WebSocket for browser clients. Each WebSocket message
  holds exactly one JSON-RPC message, with no `Content-Length` header.

### 1.1 Framing

As in LSP. Each message is a header part and a content part, separated by
`\r\n\r\n`:

```
Content-Length: 132\r\n
\r\n
{"jsonrpc":"2.0","id":1,"method":"dcp/story","params":{...}}
```

- `Content-Length` is REQUIRED and counts bytes of the content part.
- `Content-Type` is OPTIONAL and defaults to
  `application/vscode-jsonrpc; charset=utf-8`. Content MUST be UTF-8.

## 2. JSON-RPC

DCP uses JSON-RPC 2.0. Requests, responses and notifications have the shapes
LSP defines (`RequestMessage`, `ResponseMessage`, `NotificationMessage`).

- Method names that start with `dcp/` are DCP methods.
- Method names that start with `$/` are protocol-level, as in LSP. A server or
  client that receives a `$/` notification it does not know MUST ignore it. A
  `$/` request it does not know MUST get error `MethodNotFound`.
- Requests MAY be sent in both directions. In this draft the server sends only
  notifications and `window/workDoneProgress/create`.
- Batch messages (JSON arrays) MUST NOT be sent.

### 2.1 Base types

As in LSP: `integer`, `uinteger`, `decimal`, `LSPAny`, `LSPObject`,
`LSPArray`, `DocumentUri`, `URI`, `Position`, `Range`.

DCP adds:

```ts
/** A full 40-character (SHA-1) or 64-character (SHA-256) hex object name. */
type GitSha = string;

/** An RFC 3339 timestamp in UTC, e.g. "2026-11-27T10:15:00Z". */
type Timestamp = string;

/** A protocol version, a date: "YYYY-MM-DD". */
type ProtocolVersion = string;
```

## 3. Position encoding

As in LSP 3.17:

- Positions are zero-based `line` and `character`.
- `character` counts code units of the negotiated **position encoding**:
  `utf-16` (the default, and the one every server MUST support), `utf-8` or
  `utf-32`.
- The client lists the encodings it supports in
  `general.positionEncodings`, most preferred first. The server picks one and
  returns it in `capabilities.positionEncoding`. If the client sends no list,
  the encoding is `utf-16`.

The stored format does not use the negotiated encoding. It stores line
numbers and UTF-8 byte columns (see [storage.md §4](storage.md#4-content-anchors)).
The server converts.

Most DCP data is line-based. A `Range` that covers whole lines has
`character: 0` at the start and either `character: 0` on the line after the
last, or the end of the last line.

## 4. Lifecycle

```
client                                server
  │ initialize ─────────────────────▶  │
  │ ◀──────────────── InitializeResult │
  │ initialized ────────────────────▶  │
  │ dcp/review ─────────────────────▶  │  (open a changeset)
  │ ◀──────────────────── ReviewResult │
  │ ◀──────────────── $/progress …     │  (generation runs)
  │ ◀──────────────── dcp/dataChanged  │
  │ dcp/story, dcp/explain, … ──────▶  │
  │ dcp/close ──────────────────────▶  │
  │ shutdown ───────────────────────▶  │
  │ exit ───────────────────────────▶  │
```

### 4.1 `initialize`

The first request. Until the server has answered it, the client MUST NOT send
other requests, and the server MUST answer any other request with error
`ServerNotInitialized` (-32002).

```ts
interface InitializeParams extends WorkDoneProgressParams {
  /** The process id of the client, so the server can exit if it dies. */
  processId: integer | null;

  clientInfo?: { name: string; version?: string };

  /** The DCP versions the client supports, newest first. */
  protocolVersions: ProtocolVersion[];

  /** The repository's working tree root. */
  rootUri: DocumentUri;

  capabilities: ClientCapabilities;

  /** Options for this server, from the client's configuration. */
  initializationOptions?: LSPAny;

  /**
   * Whether the user has allowed this server to run code from this repository
   * (tests, builds). See security.md §3. Default false.
   */
  trust?: { runCode: boolean };
}

interface InitializeResult {
  /** The version the server chose: one of `protocolVersions`. */
  protocolVersion: ProtocolVersion;
  capabilities: ServerCapabilities;
  serverInfo?: { name: string; version?: string };
}
```

If the server supports none of `protocolVersions`, it MUST answer with error
`UnsupportedProtocolVersion` and list the versions it does support in
`error.data.supported`.

### 4.2 `initialized`, `shutdown`, `exit`

As in LSP. After `shutdown` the server MUST answer every request with
`InvalidRequest`. On `exit` it MUST stop; it SHOULD stop any tracer and
explainer processes it started, and it MUST remove any temporary worktrees.

## 5. Capabilities

Both sides announce what they support. A feature not announced MUST NOT be
used. Absent fields mean "not supported".

### 5.1 Client capabilities

```ts
interface ClientCapabilities {
  general?: {
    /** Position encodings, most preferred first. Default ["utf-16"]. */
    positionEncodings?: ('utf-8' | 'utf-16' | 'utf-32')[];
  };

  window?: {
    /** The client can show work-done progress the server starts. */
    workDoneProgress?: boolean;
  };

  /** The client accepts `dcp/dataChanged` notifications. */
  dataChanged?: boolean;

  /** The client accepts partial results (§7). */
  partialResults?: boolean;

  explanations?: {
    /**
     * Formats the client can show, most preferred first. `plaintext` MUST be
     * supported by every client. See security.md §5 for markdown rules.
     */
    markup?: ('plaintext' | 'markdown')[];
  };

  /** The client understands these optional capabilities. */
  optional?: {
    beforeAfter?: boolean;
    diagrams?: { formats: DiagramFormat[] };
    findings?: boolean;
    testHints?: boolean;
  };

  experimental?: LSPAny;
}
```

### 5.2 Server capabilities

```ts
interface ServerCapabilities {
  /** The chosen encoding. Default "utf-16". */
  positionEncoding?: 'utf-8' | 'utf-16' | 'utf-32';

  /** The diff algorithm used to find hunks. Default "myers" (git's default). */
  diffAlgorithm?: 'myers' | 'minimal' | 'patience' | 'histogram';

  // ── Core ──────────────────────────────────────────────────────────

  story?: boolean | StoryOptions;
  callTree?: boolean | CallTreeOptions;
  explanations?: boolean | ExplanationOptions;
  lineValues?: boolean | LineValueOptions;
  runCounts?: boolean;
  output?: boolean | OutputOptions;

  // ── Optional ──────────────────────────────────────────────────────

  beforeAfter?: boolean | BeforeAfterOptions;
  diagrams?: DiagramOptions;
  findings?: boolean | FindingOptions;
  testHints?: boolean;

  // ── Other ─────────────────────────────────────────────────────────

  /** The server can read and write this repository's DCP store (storage.md §2). */
  storage?: { read: boolean; write: boolean };

  /** The server accepts `dcp/annotate` (authored claims). */
  annotate?: boolean;

  experimental?: LSPAny;
}

interface StoryOptions {
  /** Groups are ordered by recorded run order when traces exist. */
  runOrder?: boolean;
}

interface CallTreeOptions {
  /** Nodes for other processes (child processes, services). */
  processes?: boolean;
  /** Deferred edges (callbacks, event loops, queues, timers). */
  deferred?: boolean;
}

interface ExplanationOptions {
  /** Formats the server can write. */
  markup: ('plaintext' | 'markdown')[];
  /** The explainers this server can use. */
  explainers: ProducerInfo[];
  /** The server accepts a free-text `style` with dcp/explain. */
  style?: boolean;
  /** The server can answer a free-text question about a line (dcp/ask). */
  ask?: boolean;
}

interface LineValueOptions {
  /** Languages with a tracer, as language ids ("python", "rust"). */
  languages: string[];
  /** How many attempts each test runs per side, by default. */
  attempts?: integer;
  /** The server can give predicted values where no test reaches a line. */
  predicted?: boolean;
}

interface OutputOptions {
  /** "exact": by call stack at write time. "nearest": the last watched line before the write. */
  attribution: 'exact' | 'nearest';
}

interface BeforeAfterOptions {
  /** The server computes the first divergence. */
  divergence?: boolean;
}

type DiagramFormat = 'mermaid' | 'dot' | 'svg';

interface DiagramOptions {
  formats: DiagramFormat[];
}

interface FindingOptions {
  /** The kinds of finding the server produces. */
  kinds: string[];
}

interface ProducerInfo {
  /** e.g. "dcp-python", "dcp-explain". */
  name: string;
  version?: string;
  /** For an explainer: the model, e.g. "claude-opus-5-5". */
  model?: string;
}
```

A server that sets `lineValues` but cannot run code (because
`trust.runCode` is false) MUST still announce it, and MUST report each line
as `notRun` with reason `untrusted` (see [messages.md](messages.md#dcpruncounts)).
This lets a client tell "no data because no trust" from "no tracer".

## 6. Progress

As in LSP: work-done progress and partial-result progress both use
`$/progress` with a `ProgressToken`.

- The client MAY pass a `workDoneToken` in any request. The server reports
  progress on it with `begin`, `report` and `end`.
- The server MAY start its own progress with `window/workDoneProgress/create`,
  if the client set `window.workDoneProgress`. A server SHOULD do this for
  background generation, with one token per changeset.
- `$/cancelRequest` cancels a request, as in LSP. A cancelled request returns
  `RequestCancelled` (-32800). Cancelling a request MUST NOT cancel background
  generation of the same data; use `window/workDoneProgress/cancel` for that.

DCP adds a structured `phase` to report values, so a client can show useful
status without parsing message text:

```ts
interface DcpWorkDoneProgressReport extends WorkDoneProgressReport {
  /** What the server is doing now. */
  phase?: 'story' | 'explain' | 'build' | 'trace' | 'compare' | 'store';
  /** The file the phase is working on, if any. */
  path?: string;
  /** The test being run, if any. */
  test?: string;
}
```

## 7. Partial results

As in LSP. A request whose result is a list MAY take a `partialResultToken`.
The server then sends parts of the result with `$/progress` and finally
answers the request with an empty list (or the remainder).

DCP uses partial results for data that streams: line values, output, and
explanations of a large file. The parts of one request MUST NOT overlap: the
client appends them.

Partial results end when the request ends. For data that keeps arriving
afterwards (a test still running in the background), the server sends
`dcp/dataChanged` and the client asks again.

## 8. Errors

As in JSON-RPC and LSP: `ParseError` (-32700), `InvalidRequest` (-32600),
`MethodNotFound` (-32601), `InvalidParams` (-32602), `InternalError`
(-32603), `ServerNotInitialized` (-32002), `UnknownErrorCode` (-32001),
`RequestFailed` (-32803), `ServerCancelled` (-32802), `ContentModified`
(-32801), `RequestCancelled` (-32800).

DCP reserves -32900 to -32999:

| Code | Name | Meaning |
| --- | --- | --- |
| -32900 | `UnsupportedProtocolVersion` | No shared protocol version. `data.supported` lists the server's. |
| -32901 | `ChangesetNotFound` | The `ChangesetId` is not open, or a commit does not exist. |
| -32902 | `NotReady` | The data is still being generated. `data.retryAfterMs` MAY say when to ask again. A client SHOULD prefer `dcp/dataChanged` to polling. |
| -32903 | `CapabilityNotSupported` | The method needs a capability the server did not announce. |
| -32904 | `Untrusted` | The request needs to run code and the repository is not trusted. |
| -32905 | `ProducerFailed` | A tracer or explainer failed. `data.producer` and `data.message` say which and why. |
| -32906 | `TooLarge` | The result would exceed a size limit. `data.limit` names it. |
| -32907 | `StaleHead` | The changeset's head moved since it was opened. Send `dcp/didChangeHead`. |
| -32908 | `StorageFailed` | Reading or writing `refs/dcp` failed. |

A server SHOULD answer with data it has plus a per-item status (for example
`status: "pending"` on a line) rather than fail a whole request with
`NotReady`. `NotReady` is for requests where there is nothing yet to return.

## 9. Versioning

- The protocol is versioned by date, as MCP is: `2026-11-27`. A new version is
  published only when the protocol changes in a way a client or server could
  notice.
- Inside one version, new optional fields MAY be added to results. A client
  MUST ignore fields it does not know. A server MUST ignore unknown fields in
  params.
- New methods and new optional capabilities MAY be added inside one version,
  behind a capability. Nothing that is REQUIRED changes inside one version.
- `experimental` capabilities and methods named `dcp/x-<vendor>/<name>` are for
  vendor extensions. They MUST NOT be needed to make sense of core data.
- The stored format has its own `storageVersion` (an integer), independent of
  the protocol version. See [storage.md §9](storage.md#9-versioning-and-compatibility).

## Open questions

1. **Server-to-client requests.** Should a server be able to ask the client to
   confirm running code (a `window/showMessageRequest`-style trust prompt), or
   is `trust` in `initialize` enough?
2. **One server, many changesets.** This draft allows several open changesets
   per connection. Is that worth the complexity, or should one connection hold
   one changeset?
3. **WebSocket framing** for browser viewers is described loosely here. A
   hosted (HTTP) binding may be better specified as its own companion
   document, the way MCP specifies Streamable HTTP.
4. **Should positions on the wire be line-only?** Most DCP data is per line.
   Keeping full LSP `Range` costs little and helps sub-line values, but every
   client must convert.
