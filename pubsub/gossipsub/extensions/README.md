# Gossipsub Extensions Architecture

| Lifecycle Stage | Maturity      | Status | Latest Revision |
| --------------- | ------------- | ------ | --------------- |
| 1A              | Working Draft | Active | r0, 2026-05-28  |

Authors: [@vyzo]

See the [lifecycle document][lifecycle-spec] for context about the maturity level
and spec status.

[lifecycle-spec]: https://github.com/libp2p/specs/blob/master/00-framework-01-spec-lifecycle.md

## Overview

Gossipsub is designed as an extensible protocol. Extensions allow the addition
of new features -- such as new control messages, modifications to the gossip
flow, or changes to subscription semantics -- without breaking compatibility
with nodes that do not support them.

This document describes the architecture of the gossipsub extensions mechanism
as used by protocol versions v1.2, v1.3, v1.4, and beyond.

## How Extensions Relate to Protocol Versions

Each gossipsub protocol version (e.g., `/meshsub/1.2.0`, `/meshsub/1.3.0`) is
a concrete set of extensions bundled together. A protocol version may include:

- New control message types (e.g., `IDONTWANT` in v1.2).
- New fields on existing RPC or control messages (e.g., `requestsPartial` in v1.3).
- New top-level RPC fields (e.g., `partial` in v1.3).
- Changes to router behaviour (e.g., scoring in v1.1, IDONTWANT broadcast in v1.2).

The version number signals to peers which extensions the node supports.
When two peers connect, they negotiate the highest mutually supported protocol
version; the behaviour for that version is then used for the duration of the
connection.

## Extension Points

Gossipsub defines the following extension points:

### 1. SubOpts Negotiation

The `SubOpts` message in the RPC allows peers to signal capabilities during
subscription. Each new version may add optional boolean fields to SubOpts:

| Field | Since | Description |
|-------|-------|-------------|
| `subscribe` | v1.0 | Whether the peer subscribes to the topic. |
| `topicid` | v1.0 | The topic name. |
| `requestsPartial` | v1.3 | Peer requests partial messages for large payloads. |
| `supportsSendingPartial` | v1.3 | Peer can split and send partial messages. |

New SubOpts fields MUST use proto2 `optional` semantics and SHOULD be boolean
flags. Unknown fields are silently ignored by older peers.

### 2. ControlMessage Extensions

The `ControlMessage` message carries a field `extensions` (field number 6) of
type `ControlExtensions`. This message is defined in
[extensions.proto](extensions.proto) and uses the protobuf extensions mechanism
(fields 100-200) to allow future additions:

```protobuf
message ControlExtensions {
  extensions 100 to 200;
}
```

Each extension that needs to add a control-plane flag or payload defines a
field within this range. For example, v1.3 defines:

```protobuf
extend ControlExtensions {
  optional bool partialMessages = 100;
}
```

New extensions MUST be allocated field numbers in the range 100-199 for
stable extensions and 200+ for experimental extensions.

### 3. RPC-Level Extensions

The top-level `RPC` message reserves field number 10 for a
`PartialMessagesExtension` payload and field number 6492434 for the
experimental `TestExtension`. Future extensions may define additional
top-level RPC fields; field numbers SHOULD be allocated through the libp2p
specs process.

### 4. Behavioural Extensions

Not all extensions require wire-format changes. Some extensions modify router
behaviour only, such as:

- **Peer Scoring (v1.1)**: Adds score-based peer selection without new messages.
- **Adaptive Gossip (v1.1)**: Adjusts gossip fan-out based on score thresholds.
- **IDONTWANT on First Publish (v1.2)**: Optimizes the timing of IDONTWANT
  broadcast without new wire formats.

These extensions are signalled by the protocol version alone.

## Defining a New Extension

To add a new extension:

1. **Assign a field number**: For ControlExtensions, use the next available
   number in the 100-199 range (stable) or 200+ (experimental). For RPC-level
   fields, open a PR to allocate a field number.

2. **Define the protobuf**: Add the message or field to
   [extensions.proto](extensions.proto) using `extend` syntax for
   ControlExtensions or direct fields for RPC-level additions.

3. **Write the spec**: Create a new specification document (e.g.,
   `extensions/my-extension.md`) describing the extension's motivation,
   wire format, and expected behaviour. Follow the spec lifecycle framework
   in `/00-framework-01-spec-lifecycle.md`.

4. **Create a test extension**: If the extension is experimental, create a
   minimal test extension in `extensions/experimental/` to enable interop
   testing. See [test-extension.md](experimental/test-extension.md) for an
   example.

5. **Update the version**: If the extension is substantial enough to warrant a
   new protocol version, update the corresponding spec (e.g.,
   `gossipsub-v1.4.md`) and add a constant in the protocol negotiation logic.

## Extension Lifecycle

Extensions follow the same maturity model as specs:

- **Experimental (1A)**: Defined in `extensions/experimental/`. May change
  without notice. Uses field numbers in the 200+ range.
- **Working Draft (1A)**: Defined as part of a spec or in `extensions/`. At
  least one implementation exists.
- **Candidate Recommendation (2A)**: Technically complete with at least one
  production implementation.
- **Recommendation (3A)**: At least two interoperable implementations exist.

When an extension graduates from experimental to stable, its field number
SHOULD be moved from the experimental range (200+) to the stable range
(100-199). The old field number SHOULD be reserved to prevent reuse.

## References

- [extensions.proto](extensions.proto): Protobuf definitions for extension
  points.
- [experimental/test-extension.md](experimental/test-extension.md): Example
  minimal extension for interop testing.
- [gossipsub-v1.3.md](../gossipsub-v1.3.md): Specification that uses the
  extensions mechanism for partial messages.
- [00-framework-01-spec-lifecycle.md](../../../00-framework-01-spec-lifecycle.md):
  Spec lifecycle and maturity model.
