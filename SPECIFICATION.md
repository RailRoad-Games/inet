# INET URI Specification (Draft)

**Status:** Concept draft. This document records the current proposed syntax and semantics; it is not a finalized RFC or registered standard.

## 1. URI shape

```
inet://@creator[:resource][/path][?query][#fragment]
```

The authority begins with `@` and contains a creator identifier. An optional resource selector follows the creator, introduced by a colon.

## 2. Components

### 2.1 Scheme

The literal scheme is `inet`. The URI scheme is intended to identify an INET address, not to imply a new transport protocol.

### 2.2 Creator

`creator` is the stable identifier of the namespace owner: for example, a person, organization, company, or project.

The creator identifier must be globally unambiguous within the INET system. The exact character repertoire, normalization, case sensitivity, reservation policy, and internationalization rules remain to be specified.

### 2.3 Resource

`:resource` selects a service/resource published by the creator.

- The colon is the resource delimiter.
- The resource is optional.
- If omitted, the creator's configured default resource is selected.
- Resource names are interpreted by the creator's authoritative resolver.
- Resource names are not path segments.

Examples:

- `inet://@rrgames:abookable/` selects the `abookable` resource.
- `inet://@rrgames/` selects the creator's default resource.

### 2.4 Path

The first slash after the creator/resource authority begins the path. The path is passed to the selected service and is not interpreted by INET.

For example, in `inet://@github/fegmbh-rrg/abookable`, the creator is `github`; the path is `/fegmbh-rrg/abookable`.

### 2.5 Query

The query component is application data. INET does not reserve query keys for transport modes, resolution behavior, or protocol negotiation.

Example: `?view=book&id=123` is passed to the destination service as query data.

### 2.6 Fragment

The fragment is client-side state. It is not sent as part of the HTTP request, following normal URI fragment semantics.

## 3. Parsing examples

| Address | Creator | Resource | Path | Query |
| --- | --- | --- | --- | --- |
| `inet://@rrgames:abookable/?view=book&id=123` | rrgames | abookable | / | view=book&id=123 |
| `inet://@rrgames:content/rspm.zip` | rrgames | content | /rspm.zip | — |
| `inet://@google/search?q=weather` | google | default | /search | q=weather |
| `inet://@anthropic:claude/newchat` | anthropic | claude | /newchat | — |
| `inet://@github/fegmbh-rrg/abookable` | github | default | /fegmbh-rrg/abookable | — |

## 4. Request mapping

A client resolves the creator and resource, obtains a destination, and makes a request to that destination. The path and query are preserved according to the selected service's mapping rules. The fragment remains client-side.

INET does not currently define a replacement for HTTP. HTTP/2 and HTTP/3 are intended transports.

## 5. Questions still open

- Formal grammar and percent-encoding rules.
- Creator identifier syntax, case folding, and Unicode handling.
- Resource identifier syntax and reserved names.
- Whether an omitted path is normalized to `/`.
- Redirect behavior and canonicalization.
- Error representation for unknown creators/resources and unavailable resolvers.
- Whether and how the original INET URI is exposed to the destination application.
