# User Input

Identifier: harmod.user-input
Version: 0.2.0 (draft)
Normative terms follow BCP 14 and the Harmod Specification Standard.

## Responsibility

USER-IN-001: User Input MUST define only the acceptance of opaque data from a user-facing boundary. It MUST NOT depend on a particular data type, format, encoding, transport, UI, programming language, application domain, processing stage or destination.

USER-IN-002: The base receive operation accepts an opaque value and returns it unchanged according to the applicable core envelope's value semantics. It does not identify, normalize, interpret or route content and does not claim persistence or processing. It MUST NOT assume fields in the data or impose an application-specific context envelope. In the current JSON-based candidate protocol, the value may be any JSON value; the module's semantic responsibility is unchanged by a future protocol representation.

USER-IN-003: The base specification MUST NOT enumerate supported data types or declare mandatory type-specific dependencies. A new data representation, validation policy or stream behavior is specified and supplied by an independent module or adapter. The composition explicitly chooses any applicable contracts, bindings and extensions. Installing a type module alone MUST NOT change the baseline behavior. The base contract and implementation must remain unchanged when a compatible type capability is added or removed.

USER-IN-004: If a selected extension validates or changes an accepted value within the existing contract, it uses the core's generic extension mechanism and explicit activation. If a specific interface or format is required, an independent adapter publishes that interface and declares its dependencies; incompatible input is rejected rather than guessed. No type module can impose its own format on unrelated modules.

USER-IN-005: Acceptance MUST preserve the value, respect the applicable access and resource limits, and report failure explicitly. It MUST NOT infer authority from user-provided data. Subsequent routing, storage, transformation, and streaming are distinct capabilities, not part of user-input by default.

## Acceptance

The independent baseline cases must be satisfied before claiming conformance. A second integration test must demonstrate installation, explicit activation, optional removal and addition of an independently specified type capability without altering this module, its manifest, or its contract. No implementation is certified by publication of this document.

## Evolution

The previous 0.1.0 experimental specification bundled several data-specific contracts. This draft replaces that composition with independent capabilities. Previous commits and versions remain traceable; no old implementation is automatically compatible with the new draft.
