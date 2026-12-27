# User Input Specification

Purpose: receive data from a user into a system, independently of the user interface, destination, application domain or implementation language.

This repository contains a draft specification and contracts only. It does not implement a user interface, storage, an agent, a model or a workflow.

- [Normative specification](SPECIFICATION.md)
- [Contracts](contracts/)
- [Capability declaration](spec.json)
- [Conformance cases](conformance/cases.json)

The baseline capability accepts a JSON value without imposing domain fields. Byte, reference and framed-stream interfaces are independently optional; clients explicitly opt into the contracts they need. Any additional representation requires its own published contract, not a change forced on existing clients.
