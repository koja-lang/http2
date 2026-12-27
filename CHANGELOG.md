# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-27

Requires Koja 0.22.0.

### Changed

- Updated to use Koja 0.22 syntax.

## [0.1.0] - 2026-11-29

Requires Koja 0.21.2.

### Added

- `ServerConnection`, the server end of one HTTP/2 connection as a value. `read` takes the bytes that arrived and returns events, `respond` queues a whole `HTTP.Response`, and `take_output` returns the bytes to send.
- `ClientConnection`, the client end. `request` queues a whole `HTTP.Request` and returns the `StreamID` that names it in later events.
- `ServerConnection.Event` and `ClientConnection.Event`. A message arrives as its head, then `Data` events, then `End`. `Reset` reports a stream that ended early, and `Closed` reports the end of the connection with an `ErrorCode`.
- `UnsupportedMethod`, the server event for a request whose method is not in `HTTP.Method`. The stream stays open so that the owner can answer it.
- `Settings`, what one end announces to its peer. Every field has the default of the protocol, and a connection clamps a value that the protocol does not allow.
- HPACK header compression with the static table, the dynamic table, and Huffman coding. A connection never indexes `authorization`, `cookie`, `proxy-authorization`, and `set-cookie`.
- `HPACK.Encoder`, `HPACK.Decoder`, and `HPACK.Field`, the HPACK codec for a program that reads or writes header blocks with no connection.
- Flow control in both directions. A connection holds the body bytes that the windows of the peer do not cover and sends them as the windows open. It returns credit for the bytes of each `read`.
- `ping`, `reset`, and `shut_down` on both connection types. `shut_down` sends GOAWAY, lets the open streams end, and then reports `Closed(NoError)`.
- `open_streams` on both connection types, the number of streams that are open.
- `Collector`, which builds whole messages from the events of a connection. `start` and `append` fail with `Collector.Error.BodyTooLarge` when a body passes `max_body_bytes`.
- `Collector.Message`, the protocol that a `Collector` needs from its messages. `HTTP.Request` and `HTTP.Response` implement it, and a type of the caller can.
- `Error`, why `request` or `respond` cannot take a message, with a `message` for each case.
- `PREFACE`, the client connection preface, for a server that serves HTTP/1.1 and HTTP/2 on one port.
- A connection closes with `EnhanceYourCalm` when the peer resets too many streams, makes it queue too many replies, or grows a header block past `max_header_list_size`.
