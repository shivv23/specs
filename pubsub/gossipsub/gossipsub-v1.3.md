# gossipsub v1.3: Partial Messages Extension

| Lifecycle Stage | Maturity      | Status | Latest Revision |
| --------------- | ------------- | ------ | --------------- |
| 1A              | Working Draft | Active | r1, 2026-05-21  |

Authors: [@marcopolo], [@sukunrt], [@jxs], [@cskiraly]

Interest Group: [@jxs], [@dknopik], [@sukunrt], [@raulk]

[@marcopolo]: https://github.com/marcopolo
[@cskiraly]: https://github.com/cskiraly
[@jxs]: https://github.com/jxs
[@raulk]: https://github.com/raulk
[@dknopik]: https://github.com/dknopik
[@sukunrt]: https://github.com/sukunrt

See the [lifecycle document][lifecycle-spec] for context about the maturity level
and spec status.

[lifecycle-spec]: https://github.com/libp2p/specs/blob/master/00-framework-01-spec-lifecycle.md

## Overview

Gossipsub v1.3 introduces the Partial Messages Extension, building on top of
[gossipsub v1.0](gossipsub-v1.0.md), [v1.1](gossipsub-v1.1.md), and
[v1.2](gossipsub-v1.2.md). Partial Messages allow peers to transmit only the
missing parts of a large message rather than the full message, significantly
reducing network bandwidth usage. The extension is specifically designed to
optimize use cases such as Ethereum's Data Availability (DA) protocol, where
peers typically have most but not all parts of a large message.

This specification promotes the [Partial Messages Extension](partial-messages.md)
design document to a formal protocol version.

## Protocol ID

Nodes that support gossipsub v1.3 should additionally advertise the version
number `1.3.0`. Gossipsub nodes can advertise their own protocol-id prefix,
by default this is `meshsub` giving the default protocol id:

- `/meshsub/1.3.0`

## Parameters

The v1.3 extension is negotiated through the `SubOpts` fields added to the RPC
message. No additional numerical parameters are introduced. See [Protocol Messages](#protocol-messages)
for the `requestsPartial` and `supportsSendingPartial` fields.

## Terms and Definitions

**Full Message**: A Gossipsub Message.

**Message Part**: The smallest verifiable part of a message.

**Partial Message**: A group of one or more message parts.

**Group ID**: An identifier to some Full Message. This must not depend on
knowing the full message, so it cannot simply be a hash of the full message.

**Parts Metadata**: Metadata used to communicate a node's state about its
available message parts.

**Eager Data**: Data pushed to a peer before receiving their `PartsMetadata`.

## Motivation

The primary motivation for v1.3 is optimizing network resource usage in
scenarios where nodes already possess most parts of a large message. In
Ethereum's Data Availability protocol, columns of blob data are propagated
via Gossipsub. Nodes typically have all but one or two blobs from their
mempool. v1.3 allows requesting only the missing cell (~2KiB) instead of the
full column (~64KiB), yielding approximately 500KiB savings per slot when
custodying 8 columns.

## Protocol Messages

The following section specifies the semantics of each field introduced in v1.3.

### `partialMessage`

The `partialMessage` field encodes one or more parts of the full message. The
encoding is application defined.

### `partsMetadata`

The `partsMetadata` field encodes the parts a peer has and wants. The encoding
is application defined. An unset value carries no information besides the peer
did not send a value.

Upon receiving a `partsMetadata` a node SHOULD respond with only the parts the
peer does not have.

A later `partsMetadata` replaces a prior one.

During heartbeat gossip, `partsMetadata` can be used to inform a random subset
of non-mesh topic peers about the parts held by this node, similar to full
message IHAVE gossip.

Implementations are free to select when to send an update to their peers based
on signaling bandwidth tradeoff considerations.

### Changes to `SubOpts`

The `SubOpts` message is how a peer subscribes to a topic. v1.3 adds two new
fields:

- `requestsPartial` (field 3): if set to true by the subscribing peer, signals
  that the sender prefers receiving partial messages for this topic.
- `supportsSendingPartial` (field 4): if set to true by the subscribing peer,
  signals that the sender is capable of sending partial messages for this topic.

Partial Messages use the same mesh as normal Gossipsub messages. A node
requests partial messages by setting `requestsPartial` to true. A node signals
support for sending partial messages by setting `supportsSendingPartial` to
true. A node can support sending partial messages without wanting to receive
them.

If a node requests partial messages, it MUST support sending partial messages.

A node uses a peer's `supportsSendingPartial` setting to know if it can send
`partsMetadata` to a peer. It uses its `requestsPartial` setting to know
whether to send the peer a full or partial message.

If a peer supports partial messages on a topic but did not request them, a node
MUST omit the `partialMessage` field of the `PartialMessagesExtension` message
when sending a message to this peer. It MUST NOT send encoded partialMessage
data since the peer did not request it.

If a node does not support the v1.3 extension, it MUST ignore the
`requestPartial` and `supportsSendingPartial` fields. This is the default
behavior of protobuf parsers.

The `requestPartial` and `supportsSendingPartial` field values MUST be ignored
when a peer sends an unsubscribe message (`SubOpts.subscribe = false`).

### Behavior Tables

The following tables describe the expected behavior of a receiver upon
receiving a `SubOpts` message for a given topic.

| SubOpts.requestsPartial | Receiver supports partial messages? | Behavior                                                             |
| ----------------------- | ----------------------------------- | -------------------------------------------------------------------- |
| true                    | Yes                                 | Send partial messages (data and metadata) to this peer               |
| false                   | Yes                                 | MUST NOT send partial message data; SHOULD send full messages        |
| *                       | No                                  | Send full messages                                                   |

| SubOpts.supportsSendingPartial | Receiver requested partial messages? | Behavior                                                      |
| ------------------------------ | ------------------------------------ | ------------------------------------------------------------- |
| true                           | Yes                                  | Receiver can respond to partial message requests             |
| false                          | Yes                                  | Receiver expects full messages only                           |
| *                              | No                                   | Receiver expects full messages only                           |

## Partial Message Gossip

When gossiping, a node that supports v1.3 SHOULD NOT send an `IHAVE` to a peer
that requested partial messages. Instead, the node SHOULD send partial message
gossip with the Group ID, allowing the peer to respond with precisel the parts
it needs.

Partial Messages SHOULD replace Gossipsub's IHAVE/IWANT exchange with a
message that provides more context (via the Group ID) and allows for partial
responses.

## Application-Library Interface

Both `partsMetadata` and `partialMessage` in the Partial Message RPC are
application defined. Gossipsub implementations MUST forward these messages to
the application for it to act on them, regardless of whether the sender is in
the local mesh.

At a high level, libraries need to provide:

1. A way for the application to receive incoming partial messages.
2. A way for the application to send partial messages to mesh peers and to
   non-mesh peers (as is the case when responding to gossip or fanout).

An implementation MAY choose to provide more, but SHOULD NOT provide less.

Implementations are encouraged to reference `go-libp2p-pubsub` and
`rust-libp2p` for two different design approaches.

## Fanout and Gossip Messages

Fanout and gossip messages by definition come from non-mesh peers. Partial
messages without eager data require an exchange of metadata before parts are
transferred. In order for fanout and gossip messages to be useful, the
application MUST be able to send partial messages to these peers.

## Implementation Recommendations

The following section is non-normative, providing rough guidance to
implementations.

### Reacting to IHAVE

If a node is reconstructing a full message with the v1.3 extension, it MAY
prefer to delay reacting to a peer's IHAVE message in order to give the
opportunity for a partial message request to finish and obtain the message more
efficiently.

### DoS Resiliency

It is important to limit the amount of peer-initiated state the implementation
tracks. If possible, defer the decision of whether to persist state to the
application, as it can perform application-specific validation of the message.

### Eager Data Push

An application MAY choose to send data eagerly to a peer before receiving its
`partsMetadata`. Implementations SHOULD support this.

### Minimizing Unnecessary Messages

Some applications may be able to infer updates to `partsMetadata` from sent and
received messages. Applications SHOULD leverage this to reduce the number of
messages sent to a peer.

## Upgrading a Topic to Use Partial Messages

Rolling out partial messages on an existing topic allows for incremental
migration with backwards compatibility:

1. **Seed support**: Deploy nodes that support partial messages but do not
   request them. This populates the network with nodes that set
   `supportsSendingPartial = true`.
2. **Enable requesting**: Gradually deploy nodes that request (and implicitly
   support) partial messages by setting `requestPartial = true`. These nodes
   discover peers from the first group that can serve them partial messages.

### Supporting Both Full and Partial Messages

If a peer subscribes to a topic with `requestPartial = true`, the node SHOULD
send partial messages. Otherwise, send full messages.

On the receiving side, if the node is in a mixed network and requests partial
messages, it MUST support receiving full messages.

## Creating a Topic for Partial Messages Only

There is currently no mechanism to require a topic to use partial messages
exclusively. A future extension may define this. With v1.3, nodes can choose to
only graft peers that support partial messages and prune those that do not.

## Protobuf

Refer to the protobuf registry at `./extensions/extensions.proto`.

The key protobuf additions for v1.3 are:

### `RPC` Message Extensions

```protobuf
message RPC {
  message SubOpts {
    optional bool subscribe = 1;
    optional string topicid = 2;
    optional bool requestsPartial = 3;
    optional bool supportsSendingPartial = 4;
  }
  repeated SubOpts subscriptions = 1;
  repeated Message publish = 2;
  optional ControlMessage control = 3;
  optional PartialMessagesExtension partial = 10;
}
```

### `ControlMessage` Extension

```protobuf
message ControlExtensions {
  optional bool partialMessages = 10;
}

message ControlMessage {
  repeated ControlIHave ihave = 1;
  repeated ControlIWant iwant = 2;
  repeated ControlGraft graft = 3;
  repeated ControlPrune prune = 4;
  repeated ControlIDontWant idontwant = 5;
  optional ControlExtensions extensions = 6;
}
```

### `PartialMessagesExtension` Message

```protobuf
message PartialMessagesExtension {
  optional bytes topicID = 1;
  optional bytes groupID = 2;
  optional bytes partialMessage = 3;
  optional bytes partsMetadata = 4;
}
```

## Backwards Compatibility

v1.3 is fully backwards compatible with v1.0, v1.1, and v1.2:

- Nodes that do not support v1.3 will ignore the new `SubOpts` fields and
  `PartialMessagesExtension` message per standard protobuf unknown field
  handling.
- Nodes that support v1.3 fall back to full message transmission when
  communicating with peers that do not advertise v1.3 support.
- The mesh structure and control message flow remain unchanged; only the
  message content delivery mechanism is optimized.
