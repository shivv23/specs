# gossipsub v1.2: IDONTWANT Control Message

| Lifecycle Stage | Maturity                  | Status | Latest Revision |
|-----------------|---------------------------|--------|-----------------|
| 1A              | Working Draft             | Active | r2, 2026-05-28  |

Authors: [@Nashatyrev], [@Menduist]

Interest Group: [@vyzo], [@Nashatyrev], [@Menduist]

[@vyzo]: https://github.com/vyzo
[@Nashatyrev]: https://github.com/Nashatyrev
[@Menduist]: https://github.com/Menduist

See the [lifecycle document][lifecycle-spec] for context about maturity level and spec status.

[lifecycle-spec]: https://github.com/libp2p/specs/blob/master/00-framework-01-spec-lifecycle.md

# Overview

This document defines a minimal extension to the [gossipsub v1.1](gossipsub-v1.1.md) protocol.

The proposed extensions are backwards-compatible and aim to enhance the
efficiency (minimize amplification/duplicates and decrease message latency) of
the gossip mesh networks for larger messages.

A new control message is introduced: `IDONTWANT`. It is intended to notify mesh
peers that the node already received a message, eliminating the need to send
duplicates.

# Specification

## Protocol Id

Nodes that support this gossipsub extension should additionally advertise the
version number `1.2.0`. Gossipsub nodes can advertise their own protocol-id
prefix; by default this is `meshsub`, giving the default protocol id:
- `/meshsub/1.2.0`

## Parameters

This section lists the configuration parameters that need to be agreed upon
across clients to avoid peer penalization.

| Parameter                | Description                                                      | Reasonable Default |
|--------------------------|------------------------------------------------------------------|--------------------|
| `max_idontwant_messages` | The maximum number of `IDONTWANT` messages to accept per heartbeat per peer | 100              |

## IDONTWANT Message

### Basic Scenario

When a peer receives the first instance of a message it immediately broadcasts
(not queued for later piggybacking) an `IDONTWANT` control message containing
the `messageId` to all its mesh peers. This broadcast SHOULD be performed prior
to message validation to maximize the effectiveness of the optimization.

Upon receiving an `IDONTWANT` from a peer, the recipient adds the `messageId`
to a per-peer `dont_send_message_ids` set. When later relaying the message
identified by `messageId` to the mesh, peers found in `dont_send_message_ids`
MUST be skipped in the fan-out.

Old entries from `dont_send_message_ids` SHOULD be pruned during heartbeat
processing. The pruning strategy is implementation-defined; a time-to-live
equal to the message cache TTL is recommended.

The `IDONTWANT` message is OPTIONAL for both sender and receiver. A sender MAY
choose not to emit `IDONTWANT`. A receiver MAY ignore `IDONTWANT`; sending a
message after receiving a corresponding `IDONTWANT` MUST NOT be penalized.

The `IDONTWANT` mechanism may have a negative effect on small messages, as the
overhead of broadcasting the control message may outweigh the bandwidth saved.
Implementations SHOULD use `IDONTWANT` for messages above a configurable size
threshold or on a per-topic basis.

To prevent denial-of-service, the number of accepted `IDONTWANT` control
messages MUST be capped at `max_idontwant_messages` per heartbeat per peer.

### Cancelling IWANT

If a node has requested a message via `IWANT` and subsequently receives the
same message from another peer, it MAY cancel its pending `IWANT` request by
sending an `IDONTWANT` to the peer from which it requested the message. This
avoids redundant delivery when the requested peer has queued but not yet sent
the message. Implementations that delay or queue `IWANT` processing SHOULD
remove the corresponding `IWANT` entry from the queue upon receiving an
`IDONTWANT` for that message ID.

### IDONTWANT on First Publish

As a further optimization of the basic scenario, when a node publishes a new
message locally, it SHOULD immediately send `IDONTWANT` for that message's ID
to all mesh peers before performing the flood-publish or mesh fan-out. This
prevents mesh peers from forwarding the same message back to the originator,
reducing redundant traffic in the mesh.

This optimization is safe because the publishing node already possesses the
full message and has no need to receive it from peers. The `IDONTWANT` is sent
as part of the same heartbeat or publish cycle.

## Protobuf Extension

The protobuf messages extend those specified in
[gossipsub v1.0](gossipsub-v1.0.md) with the following additions:

```protobuf
message ControlMessage {
    // existing fields from v1.0 and v1.1
    // ...
    repeated ControlIDontWant idontwant = 5;
}

message ControlIDontWant {
    repeated bytes messageIDs = 1;
}
```

For the full set of current protobuf definitions including v1.2 extensions,
see [extensions/extensions.proto](extensions/extensions.proto).
