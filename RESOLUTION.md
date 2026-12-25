# INET Resolution and Delegation

## 1. Goal

Resolution converts a stable INET creator/resource address into a network destination without embedding that destination in the public address.

## 2. Delegated lookup

The proposed lookup chain has two INET stages:

1. **Global registry:** `creator -> authoritative resolver`
2. **Creator resolver:** `resource -> destination`

If the destination contains a hostname, ordinary DNS performs hostname-to-address resolution. The client then uses a standard transport such as HTTP/2 or HTTP/3.

## 3. Registry responsibilities

The global registry should store the minimum information required to identify the authoritative resolver for a creator. It should not become a central database of all creator resources, paths, or hosting IP addresses.

The registry must define:
- Creator registration and uniqueness.
- Resolver delegation records.
- Authentication and authorization for delegation changes.
- Resolver discovery and endpoint format.
- Caching and expiry behavior.
- Transfer and recovery procedures.

## 4. Creator resolver responsibilities

A creator resolver is authoritative for that creator's resource namespace. It must support lookup of a named resource and the creator's default resource when the URI omits `:resource`.

A response format and protocol still need to be specified. Responses should be authenticated or integrity-protected, unambiguous, cacheable under explicit rules, and capable of expressing errors.

## 5. Caching

Caching is important for performance and resilience, but stale delegation can redirect clients after a resolver change. The protocol must define TTLs, negative caching, cache invalidation expectations, and behavior during resolver outages.

## 6. Failure cases

At minimum, implementations need distinguishable outcomes for:
- Invalid URI.
- Unknown creator.
- Creator exists but has no valid resolver delegation.
- Resolver unavailable or unauthenticated.
- Unknown resource.
- No default resource configured.
- Invalid or unsupported destination.
- Destination unavailable.

## 7. Unresolved protocol choices

- Registry transport and data model.
- Resolver discovery record format.
- Resolver response schema.
- Authentication/signature model and key rotation.
- TTL and cache policy.
- Resolver failover and redundancy.
- Whether a destination is a hostname, origin URL, or richer endpoint object.
- Redirect and canonical-origin policy.
