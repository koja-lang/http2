# Agent Guide

This is a [Koja](https://kojalang.org) project. Koja is a statically
typed, compiled language with Ruby-inspired syntax, value semantics,
and Erlang-style concurrency.

## This package

`HTTP2` is the HTTP/2 wire protocol (RFC 9113) and HPACK (RFC 7541)
as a value. It opens no socket, starts no process, and reads no
clock. The public surface is `ClientConnection`, `ServerConnection`,
their `Event` enums, `Collector`, `Collector.Error`,
`Collector.Message`, `HPACK.Decoder`, `HPACK.Encoder`, `HPACK.Field`,
`Settings`, `StreamID`, `ErrorCode`, `Error`, and the `PREFACE`
constant.

Every other type is internal. A type that a public field or a public
signature names cannot be `priv`, so it is public with `@doc false`.
Nothing outside this package should use one. `Frame`, `Mapping`, and
`HPACK.Huffman` are `priv`.

Hide a type with `@doc false` only when a caller has no use for it.
A type that stands alone, as the HPACK codec does, gets a `@doc`.

`Connection` in `src/connection.koja` is the core that both public
connection types wrap. `src/connection/receiving.koja` and
`src/connection/sending.koja` extend it with the frame handlers and
the output path. `Frame` is the codec for the ten frame types.
`HPACK.Decoder` and `HPACK.Encoder` hold the header compression
state. `Stream` and `Window` hold the state and the flow control of
one stream. `Mapping` converts between header fields and
`HTTP.Request` or `HTTP.Response`.

`read` does not fail. A stream error queues RST_STREAM and gives a
`Reset` event. A connection error queues GOAWAY and gives a `Closed`
event. The private constants at the top of `src/connection.koja` cap
rapid resets and queued replies.

Tests mirror `src/`. `test/support/wire.koja` builds frames and opens
a core connection, `test/support/messages.koja` builds requests and
responses, and `test/support/pair.koja` joins a client and a server
with no network. `test/loop_test.koja` runs whole exchanges through
that pair. `koja test` compiles every file under `test/`, so a `priv`
declaration there is visible to every test file, and `priv` functions
in `src/` are visible to tests. Give each test helper a name that no
other test file uses.

`CHANGELOG.md` follows Keep a Changelog.

## Look up documentation

`koja doc <symbol>` prints the full doc for any stdlib or project
symbol, like `koja doc List.append`. `koja doc search <query>`
lists every symbol whose name or doc mentions the query.

The standard library sources are extracted to `~/.koja/stdlib/`,
one directory per compiler build. Read or grep them there when the
docs are not enough.

## Commands

Set `KOJA_DIAGNOSTICS=short` to print each diagnostic on one line.

- `koja check` type checks without compiling
- `koja test` runs `test "description"` blocks from `src/` and
  `test/`. `assert expr` fails the test when `expr` is false, and
  `fail "message"` fails it outright. Reaching `end` passes.
- `koja run` builds and executes the project
- `koja format` formats the project in place (`--check` to verify)

## Language essentials

- No `let`, `var`, `mut`, or semicolons. Assignment creates a
  variable, and blocks close with `end`.
- No `else if`. Use `cond` for multi-branch conditionals.
- Values never alias. A mutating function takes `self` and returns a
  new value, so rebind the result: `list = list.append(42)`.
- `-> T ! E` declares a fallible function. `try expr` unwraps or
  propagates the error, `fail e` returns an error, and
  `expr rescue e -> handler end` handles it inline.
- Files in one package share a namespace. Same-package code needs no
  imports. Use `alias Pkg.Type` to shorten external package paths.
