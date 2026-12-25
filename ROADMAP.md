# INET Roadmap

This roadmap is a proposed sequence, not a commitment to dates.

## Phase 1 — Define the address model

- [x] Establish creator/resource/path/query/fragment semantics.
- [x] Establish the delegated registry-to-resolver concept.
- [x] Establish the independent provider/registrar model.
- [ ] Finalize URI grammar, normalization, and identifier rules.
- [ ] Specify canonical examples and error cases.

## Phase 2 — Specify resolution

- [ ] Define registry lookup protocol and delegation records.
- [ ] Define creator resolver request/response format.
- [ ] Define authentication, signatures, key rotation, and revocation.
- [ ] Define TTL, caching, negative caching, and failover.
- [ ] Define destination representation and redirect behavior.

## Phase 3 — Build a protocol-level prototype

- [ ] Implement a strict URI parser with tests.
- [ ] Implement a test registry and creator resolver.
- [ ] Resolve creator default resources and named resources.
- [ ] Map to a destination while preserving path and query.
- [ ] Handle fragments client-side.
- [ ] Test malformed input, unknown names, outages, and malicious responses.

## Phase 4 — Integration adapters

- [ ] Evaluate native browser integration and operating-system protocol handling.
- [ ] Build a browser client against the specified resolution protocol.
- [ ] Evaluate Apache integration for explicitly configured local mappings.
- [ ] Document limitations and threat model for every adapter.

## Phase 5 — Interoperability and governance

- [ ] Define provider interoperability requirements.
- [ ] Define creator transfer and recovery.
- [ ] Define registry governance and dispute handling.
- [ ] Publish a conformance test suite.
- [ ] Seek external technical review before any standardization effort.

## Guiding rule

Do not mistake a demo that parses a configuration file or redirects to a URL for a working INET network. The protocol, trust model, and resolution behavior must be defined and tested first.
