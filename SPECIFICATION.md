# User Input

ID: harmod.user-input
Specification version: 0.1.0
Status: draft candidate, not a certified implementation
Core reference: https://github.com/carono-harmod/core-spec
Normative terms follow BCP 14 and the Harmod Specification Standard.

## Purpose and boundary

USER-IN-001: User Input MUST represent acceptance of data from a user-facing boundary into the system. It MUST NOT assume an application domain, data interpretation, physical device, UI framework, communication channel, programming language or destination. A web form, console, file picker, device or other adapter may invoke the same published capability if it explicitly adopts that contract.

USER-IN-002: User Input MUST NOT decide where accepted data is delivered, transform it into a prompt, invoke a model, infer intent, process the content, persist it, or declare dependencies on downstream modules. A composition or independently declared consumer is responsible for subsequent behavior. Successful acceptance is not proof of delivery, storage or processing.

## Capabilities

USER-IN-003: The baseline harmod.user-input.data@0.1.0 receive operation accepts any JSON value, including strings, numbers, booleans, null, arrays and arbitrary objects. It MUST return the accepted value with identical JSON semantics, preserving string content and array order. It MUST NOT require fields such as prompt, attachments, user ID or media type. JSON object member order and source serialization whitespace are not meaningful.

USER-IN-004: The optional harmod.user-input.bytes@0.1.0 receive operation accepts canonical Base64 as a transport representation of arbitrary bytes, including empty data. An implementation MUST reject invalid encodings, preserve decoded bytes exactly, and preserve optional opaque metadata. It MUST NOT interpret the file, guess MIME type, execute bytes, write them to storage, or require a filename. This interface is optional; other byte transports can publish independent contracts.

USER-IN-005: The optional harmod.user-input.reference@0.1.0 receive operation accepts an opaque, nonempty resource reference and optional metadata. It MUST return them unchanged. It MUST NOT dereference, open, download, validate an external resource's existence or grant access to it. Reference meaning and access belong to an explicitly adopted resource contract.

USER-IN-006: The optional harmod.user-input.stream@0.1.0 interface accepts individually acknowledged JSON frames. Open creates an isolated stream with a unique opaque identifier and next expected sequence zero. Append MUST accept only the next sequence, return the frame unchanged and increment the accepted count exactly once. A duplicate, out-of-order, unknown or terminal stream frame MUST fail explicitly without advancing state. Close terminates an open stream and returns its count. Cancel terminates an open stream without rolling back accepted frames. Each stream MUST be isolated; opening, accepting, closing or cancelling one MUST NOT mutate another. Concurrent append operations on one stream MUST have an atomic order. No requirement to buffer all frames, assemble a file, or support a particular real-time transport. A separate transport specification is required for native streaming or push subscriptions.

USER-IN-007: All optional capabilities are independent declarations; a baseline implementation need not provide them. A provider that advertises a capability MUST implement all its operations. Publication of a new capability does not require other modules to adopt it. No silent fallback, guessing, hidden domain context or conversion across contracts. A new incompatible representation requires an explicit versioned interface and voluntary adapter.

## Errors, limits and permissions

USER-IN-008: Invalid input is rejected with INVALID_INPUT; noncanonical or malformed byte encoding with INVALID_ENCODING (or INVALID_INPUT if rejected by the schema before execution); unknown stream with UNKNOWN_STREAM; a terminal stream with STREAM_CLOSED; incorrect sequence with INVALID_SEQUENCE. Resource limits or denied access MUST return explicit RESOURCE_LIMIT or ACCESS_DENIED according to the applicable core boundary. Errors MUST NOT mutate the accepted data or stream state. Optional metadata is opaque data, not authority.

USER-IN-009: Transport, size limits, backpressure, authentication, permission checks and lifecycle of external resources are not defined by a user interface or a data type. An implementation MUST declare its supported capabilities and operational limits before acceptance, enforce permissions at the boundary, and refuse requests exceeding those limits. It MUST NOT claim storage, reliable delivery or cancellation of external work. Explicit limits must not change the interpretation of accepted content.

## Conformance

Conformance is measured against portable cases, not a specific implementation. The cases under conformance/ are initial specifications, not evidence of completed tests. Implementations MUST pin the chosen specification and contract versions, demonstrate every required behavior for the capabilities they advertise, and report unsupported optional capabilities separately. No executable code belongs in this specification repository.
