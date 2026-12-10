## Overview
This package defines a number of APIs for interacting with services in the Sui
ecosystem. Some of the below API semantics and guidelines are inspired by
[Google's AIPs](https://google.aip.dev/) and apply to all services in this
package. For information on the individual services themselves, see their
definitions:

- [`LedgerService`](./ledger_service.proto)
- [`StateService`](./state_service.proto)
- [`MovePackageService`](./move_package_service.proto.proto)
- [`SignatureVerificationService`](./signature_verification_service.proto)
- [`SubscriptionService`](./subscription_service.proto.proto)
- [`TransactionExecutionService`](./transaction_execution_service.proto.proto)
- [`NameService`](./name_service.proto.proto)

## Encoding
In order to improve usability of these APIs a number of identifiers are
encoding in messages in this package using their human-readable string
representations instead of a more compact bytes representation.

- `Address` and `ObjectId`: Represented as 64 hexadecimal characters with a
  leading `0x`.
- `Digest`s: Represented as
  [Base58](https://learnmeabitcoin.com/technical/keys/base58/).
- `TypeTag` and `StructTag`: Represented in their canonical string format (for
  example,
  `0x0000000000000000000000000000000000000000000000000000000000000002::coin::Coin<0x0000000000000000000000000000000000000000000000000000000000000002::sui::SUI>`)

## Field Masks and Partial Responses
Some APIs may return resources that are either larger or expensive to compute
and the API may want to give the user control over which fields it returns.

In such circumstances Field Masks
[(google.protobuf.FieldMask)](../../../google/protobuf/field_mask.proto) can be
used for granting the user fine-grained control over what fields are returned.

For APIs where Field Masks are supported:

- The field masks must be a google.protobuf.FieldMask and should be named
  `read_mask`.
- The field mask parameter must be optional:
    - An explicit value of `"*"` should be supported, and must return all
      fields.
    - If the field mask parameter is omitted, it must default to `"*"`, unless
      otherwise documented.
- An API may allow read masks with non-terminal repeated fields (counter to the
  documentation on Field Masks).

## Pagination
Some APIs often need to provide collections of data. However, collections can
often be arbitrarily sized, and also often grow over time, increasing lookup
time as well as the size of the responses being sent over the wire. Therefore,
it is important that such APIs listing over a collection be paginated.

APIs returning collections of data must provide pagination at the outset, as it
is a backwards-incompatible change to add pagination to an existing method.

- Request messages for collections should define an `uint32 page_size` field,
  allowing users to specify the maximum number of results to return.
    - The `page_size` field must not be required.
    - If the user does not specify `page_size` (or specifies `0`), the API
      chooses an appropriate default, which the API should document. The API
      must not return an error.
    - If the user specifies `page_size` greater than the maximum permitted by
      the API, the API should coerce down to the maximum permitted page size.
    - The API may return fewer results than the number requested (including
      zero results), even if not at the end of the collection.
- Request messages for collections should define a `bytes page_token` field,
  allowing users to advance to the next page in the collection.
    - The `page_token` field must not be required.
    - If the user changes the `page_size` in a request for subsequent pages,
      the service must honor the new page size.
    - The user is expected to keep all other arguments to the RPC the same; if
      any arguments are different, the API should send an `INVALID_ARGUMENT`
      error.
- Response messages for collections should define a `bytes next_page_token`
  field, providing the user with a page token that may be used to retrieve the
  next page.
    - The field containing pagination results should be the first field in the
      message and have a field number of `1`. It should be a repeated field
      containing a list of resources constituting a single page of results.
    - If the end of the collection has been reached, the `next_page_token`
      field must be empty. This is the only way to communicate
      "end-of-collection" to users.
    - If the end of the collection has not been reached (or if the API can not
      determine in time), the API must provide a `next_page_token`.

## Field Presence
The proto files used in this package for message and service definitions are
all defined using protobuf version 3 (`proto3`). In `proto3`, fields that are
primitives (that is, they are not a `message`) and are not present on the wire
are zero-initialized. To gain the ability to detect [field
presence](https://github.com/protocolbuffers/protobuf/blob/main/docs/field_presence.md),
these definitions follow the convention of having all fields marked `optional`,
and wrapping `repeated` fields in a message as needed.

## Errors
The services defined in this package support the [richer error
model](https://grpc.io/docs/guides/error/#richer-error-model) following [AIP
193](https://google.aip.dev/193). In particular, when an RPC returns a response
with a non-OK status code, richer error information can generally be found by
looking at the `grpc-status-details-bin` header which contains a
[google.rpc.Status](https://github.com/googleapis/googleapis/blob/master/google/rpc/status.proto)
message encoded in Base64.

## HTTP Headers
Implementations of the services defined in this package should set the
following HTTP headers in responses where possible:

- `x-sui-chain-id`: Chain Id of the current chain
- `x-sui-chain`: Human-readable name of the current chain
- `x-sui-checkpoint-height`: A checkpoint height. On an answer to a request
  that carries `x-sui-min-checkpoint`, from a server that stamps answers, it is
  the checkpoint the answer is bounded by (see
  [Monotonic reads](#monotonic-reads)). What other responses carry depends on
  the server. A fullnode sends none of `x-sui-checkpoint-height`, `x-sui-epoch`
  and the timestamps on a response to such a request, for a method that honors
  the floor, that is not an answer (a refusal or a subscription) or that it
  cannot bound; on every other response, including every `ExecuteTransaction`
  response and methods outside the RPC services, the height is informational:
  the server's current checkpoint height. `ExecuteTransaction` responses are
  never answers. kv-rpc sends the height it served the request at on every
  response its handlers return, errors included. Raise the floor only from
  answers, whatever headers other responses carry.
- `x-sui-lowest-available-checkpoint`: Lowest available checkpoint for which
  transaction and checkpoint data can be requested. Specifically this is the
  lowest checkpoint for which the following data can be requested: checkpoints,
  transactions, effects and events.
- `x-sui-lowest-available-checkpoint-objects`: Lowest available checkpoint for
  which object data can be requested. Specifically this is the lowest
  checkpoint for which input/output object data will be available.
- `x-sui-epoch`: The epoch of the checkpoint in `x-sui-checkpoint-height`.
- `x-sui-timestamp-ms`: The timestamp of the checkpoint in
  `x-sui-checkpoint-height`, represented as number of milliseconds from the
  Unix epoch, except on an answer that read live state at an epoch's last
  checkpoint (see [Monotonic reads](#monotonic-reads)).
- `x-sui-timestamp`: The same timestamp, encoded in the
  [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt) format.

## Monotonic reads
A client behind a load balancer reaches several replicas, which can be at
different checkpoints. Two headers keep its reads from going backwards: a read
never returns data older than data the client had already seen when it sent
the read. Reads in flight at the same time carry the same floor, so their
answers can arrive in either order. A stamp is an upper bound, so a higher
stamp does not mean newer data: to tell which answer is newer, compare the
data's own position, such as an object's `version` or a checkpoint's sequence
number.

- `x-sui-min-checkpoint` (request): the highest checkpoint the client has seen,
  its floor, as a decimal number. The server answers only once it can serve the
  method at that checkpoint or above, and otherwise refuses the request.
  `ExecuteTransaction` ignores the floor: it never waits or refuses for it.
- `x-sui-checkpoint-height` (response): on an answer to a request that carries
  `x-sui-min-checkpoint`, the checkpoint H the answer is bounded by. The answer
  reflects every checkpoint up to the floor and contains nothing newer than H,
  except that a request that names a checkpoint (`at_checkpoint`, or a
  `StateService` page token or cursor pinned to a checkpoint) is answered as of
  that checkpoint, even one below the floor. `OK` and `NOT_FOUND` are answers,
  and so is `RESOURCE_EXHAUSTED` from `NameService` (an expired name).
  `x-sui-epoch` is the epoch of checkpoint H, and the timestamps are those of
  checkpoint H, except on an answer that read live state at the end of an
  epoch (see "What each server stamps"). Other responses are not answers: don't
  raise the floor from them. A listing stream carries its stamp in its response
  headers, before its first item, and the stamp bounds every item the stream
  delivers, except Display content on a fullnode that no longer holds an
  object's history at the stamp (see "What each server stamps"): raise the
  floor from those headers whatever status the stream ends with.

### Using the headers
- Send `x-sui-min-checkpoint` on every request, including the first (a floor of
  `0` counts). A client gets the guarantee only if every request carries the
  header: a response to a request without it can hold data above its
  `x-sui-checkpoint-height`, so a floor raised from that height can read older
  data later.
- Every server behind the endpoint must honor the floor and stamp its answers.
  Fullnode releases that honor the floor but predate `x-sui-checkpoint-height`
  stamps send that header as information only, with the same name, so nothing
  in the response tells it apart from a stamp; kv-rpc releases that predate
  stamps send no `x-sui-checkpoint-height`.
  Validators (`enable-validator-rpc`), sui-fork and Simulacrum ignore
  `x-sui-min-checkpoint`, and their `x-sui-checkpoint-height` is always
  informational. An endpoint that routes any request to an older release, to
  one of these servers, to a kv-rpc fleet with `enable-objects-v2` off, or to a
  fullnode that runs as a consensus observer gives no monotonic-read guarantee.
- After every answer, raise the floor to the maximum of the floor and
  `x-sui-checkpoint-height`, including on `NOT_FOUND`. An answer without the
  header leaves the floor as it is. This works as generic middleware.
- A floor belongs to one endpoint, backed by one fleet with one retention
  policy. Reset it when the endpoint or the fleet changes, for example on
  failover. A reset gives up the guarantee across the change: the new fleet
  can answer with data older than what you have seen.
- Subscriptions (`SubscriptionService`) carry no stamp: a header cannot bound
  an open-ended stream. A subscription opened without `x-sui-min-checkpoint`
  carries the informational `x-sui-checkpoint-height`. Raise the floor from
  each frame instead: `SubscribeCheckpointsResponse.cursor` on checkpoint
  streams; `Watermark.cursor_position.checkpoint` on transaction and event
  frames that carry an item, and `Watermark.checkpoint` on progress-only
  frames. A frame's checkpoint bounds its transactions and events but not the
  Display content rendered on its objects, which is rendered at the newest
  versions.
- Execution carries no read-your-writes promise. An `ExecuteTransaction`
  response can come before the transaction is in any checkpoint, so its
  `x-sui-checkpoint-height` is informational even on a request that carries
  `x-sui-min-checkpoint`, and a read sent right after it may not see the
  transaction's effects. To read your own writes, wait until the transaction
  is in a checkpoint (for example with the Rust SDK's
  `execute_transaction_and_wait_for_checkpoint`, whose response carries the
  checkpoint), then raise the floor to that checkpoint.

### Refusals
- `UNAVAILABLE` with a `sui.io` `ErrorInfo`: this replica cannot answer at your
  floor yet. Don't lower or drop the floor to get an answer sooner: that answer
  could be older than what you have seen.
  - With `ABOVE_LATEST_AVAILABLE` and `bound` "min_checkpoint", the server has
    not caught up with data you have already seen. Retry the same request with
    backoff until your deadline. Any replica will do.
  - With `NOT_READY`, the replica cannot serve the read now but will. Retry with
    backoff, preferably on another replica: some causes, such as a restore
    that is still backfilling, last a long time on one replica.
- Give each attempt a deadline longer than the server's wait (up to
  `monotonic-read-wait-timeout-ms`, 500 ms by default, on a fullnode). The
  fullnode does not shorten its wait to fit the deadline, so an attempt whose
  deadline ends during the wait gets `DEADLINE_EXCEEDED` rather than the
  refusal. `DEADLINE_EXCEEDED` on a request that carries the floor is safe to
  retry with the same floor.
- A request can be refused at a floor for a while by another method than the
  one the floor came from, and on a fullnode by the same method. Each server
  answers each method at the height of the data that method reads: on a
  fullnode, point reads of checkpoints, transactions and objects run ahead of
  the history indexes that listings read, and answers stamped from live state
  run ahead of both, while `GetEpoch` and `GetPackage` wait for the history
  indexes; on kv-rpc, each method waits for the pipelines it reads,
  which can trail each other by several checkpoints. For example, a floor of 25
  from `GetObject` followed by `ListEvents` while the events are indexed only
  to 20 gets `UNAVAILABLE` / `ABOVE_LATEST_AVAILABLE`: kv-rpc waits first, and
  a fullnode refuses at once when the gap is above its
  `monotonic-read-max-lag-checkpoints` (3 by default) and otherwise waits up
  to `monotonic-read-wait-timeout-ms` (500 by default) before it refuses.
  Retrying the same request is the fix. On kv-rpc every replica reads the same
  watermarks, so it is the wait that helps, not another replica.
- `OUT_OF_RANGE`: read the `ErrorReason`. `BELOW_EARLIEST_AVAILABLE` means this
  fleet does not retain the data. `VERSION_NOT_RETAINED` means this node keeps
  only each object's latest version, so ask a server with full object history.
  `ABOVE_LATEST_AVAILABLE` with `bound` "cursor" can be resent after a delay;
  with any other `bound` the request named a checkpoint above anything this
  server can serve, and the application decides whether to wait.
- `UNIMPLEMENTED` with `NOT_SERVED_HERE`: this node is not set up for the
  request. Don't retry it against the same node.
- `INVALID_ARGUMENT`, on a method that honors the floor:
  `x-sui-min-checkpoint` is not a decimal number, or the request carries it
  more than once. The error carries no `ErrorInfo`; its message starts with
  `x-sui-min-checkpoint:`. Set the header on a retry; don't append a second
  one.

### What each server stamps
- Fullnode:
  - Point reads of checkpoints and transactions, and exact-version object
    reads, are stamped with the height the request was admitted at: a
    checkpoint or transaction above it is `NOT_FOUND`, and so is an object
    version written above it.
  - Listing streams (`ListCheckpoints`, `ListTransactions`, `ListEvents`,
    `ListObjectVersions`) fix their height when the stream opens and end
    there. `ListPackageVersions` pages are each admitted on their own and hold
    nothing above their stamp. A request that sets `package_id` and none of
    `options`, `start_version`, `end_version`, `start_checkpoint` and
    `end_checkpoint` pages by page token, as on servers that predate cursor
    paging, and reads live state.
  - `StateService` listings and balances are stamped with the later of the
    admitted height and the checkpoint of the index snapshot they read, or, on
    a node that keeps no snapshots, like reads of live state.
  - Reads of live state are stamped with the highest checkpoint whose
    transactions may have started executing on the node, read after the data.
    They are latest object reads and `max_version` object reads without
    `at_checkpoint` (a `BatchGetObjects` request with any such item),
    `NameService`, `GetCoinInfo`, the current epoch and protocol config, a
    protocol config by version when the node cannot tell the version in force
    at the height the request was admitted at, `GetPackage` without
    `at_checkpoint`, `GetDatatype`, `GetFunction`, `SimulateTransaction`, and
    `VerifySignature` when it checks address aliases or a signature that can
    contain zkLogin. A plain signature check reads no state and is stamped with
    the height its request was admitted at.
  - When that checkpoint is the last of epoch E, live state can already be in
    epoch E + 1, so the answer is stamped with the next checkpoint, the first
    of epoch E + 1, with `x-sui-epoch` E + 1 and the timestamps of the last
    checkpoint of E. A client that raises its floor to that stamp has every
    request held or refused, like any floor a node has not reached, until a
    node has executed that checkpoint, which during the epoch change no
    replica may have done yet.
  - An answer that does not read live state is stamped with the checkpoint it
    reads, also when that is the last checkpoint X of epoch E, with
    `x-sui-epoch` E. Data at X can already describe epoch E + 1: the
    change-epoch transaction in X moves the system state to E + 1, and X's
    summary names the next committee and protocol version. That protocol
    version is in force from checkpoint X + 1 on, so a request for it by
    version needs a floor of X + 1.
  - A fullnode that runs as a consensus observer executes transactions before
    any checkpoint certifies them, so no checkpoint bounds its live state: it
    refuses reads of live state with `UNIMPLEMENTED` / `NOT_SERVED_HERE`
    (`uncertified_live_state`), and answers them without
    `x-sui-checkpoint-height` to a request that sends
    `x-sui-finality-level: executed`. Those answers are not monotonic: a later
    read on another replica can return older data. On such a node,
    `SimulateTransaction` is answered without a stamp. Keep consensus
    observers out of a pool that serves requests carrying
    `x-sui-min-checkpoint`.
  - Display reads each object as of one checkpoint between the floor and the
    stamp, or its newest version when the answer reads live state. An answer
    stamped as of a checkpoint reads each object once, up to 16 MiB of
    objects, and renders it at that version throughout; an answer that reads
    live state reads objects again for each render. When an object cannot be
    read for another reason, its Display carries `errors`, and the request
    still succeeds.
  - A fullnode that can no longer read an object as of the stamp, because
    pruning has passed the stamp, because it keeps only each object's newest
    version, or because it runs without rpc indexes, renders Display at the
    object's newest version instead when the object was edited after the
    stamp. A unary or batch answer that does so is stamped like a read of live
    state. A listing stream has already sent its stamp, so it can render a
    Display edited after the stream's stamp, and a later read elsewhere may
    show the older template.
  - Every other answer is stamped with the height its request was admitted
    at, or the checkpoint it read if that is higher.
- kv-rpc stamps the height it served each request at. With `enable-objects-v2`
  on, every read of a request that sends `x-sui-min-checkpoint` is bounded by
  it. With it off, latest and
  exact-version object reads are not bounded by the stamp, so object reads on
  that fleet are not monotonic.
