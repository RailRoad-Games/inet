# INET Security Considerations

Security is a foundational requirement. Stable identity is only useful if clients can establish that resolution data is authentic and that control of a creator cannot be silently stolen.

## 1. Creator ownership

The system needs a robust way to prove initial control of a creator identifier and authorize later changes. Account passwords alone should not be the only recovery mechanism for high-value identities.

## 2. Resolver authenticity

Clients must be able to verify that a resolver is authorized for the requested creator. The design must specify trust anchors, signatures or equivalent authentication, key rotation, revocation, and compromise recovery.

## 3. Registry compromise

A compromised registry could redirect many creator identities. Mitigations may include strong operational controls, transparency/audit logs, multi-party authorization for sensitive changes, monitoring, and a documented recovery process.

## 4. Provider compromise and transfers

A compromised registrar account or resolver could redirect a creator's services. Provider APIs need strong authentication, authorization boundaries, audit trails, notifications, and safe transfer procedures.

## 5. Client and URI parsing

Implementations must use a single, well-defined parser and reject malformed or ambiguous addresses. They must define normalization, percent-encoding, Unicode handling, and treatment of reserved delimiters consistently to avoid parser differentials.

## 6. Destination validation

A resolver response must not automatically be treated as safe merely because it is authoritative. Clients should define allowed destination schemes and reject malformed destinations. Implementations should consider downgrade attacks, redirects, mixed content, and private-network access implications.

## 7. Web-server adapters

A server adapter such as an Apache module must never derive filesystem paths or document roots directly from untrusted request values. Creator/resource mappings should be explicit administrator configuration. Canonicalize paths, prevent traversal, handle symlinks deliberately, and preserve the web server's normal access controls.

An HTTP header carrying the original INET address is informational context only. It is client-controlled unless protected by a separately specified trusted mechanism and must never be used as proof of identity or authorization.

## 8. Privacy

The registry and resolvers may learn which creators or resources clients look up. The protocol should consider query minimization, caching, logging limits, retention policies, and whether recursive or privacy-preserving resolution is feasible.
