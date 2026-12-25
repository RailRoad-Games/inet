# INET System Architecture

## 1. Overview

INET separates stable identity from service location. A client starts with a creator identity and resolves it through delegated authorities until it has a network destination.

## 2. Components

### INET client

Parses the INET URI, determines the creator and optional resource, performs resolution, and issues the resulting network request. It handles the fragment locally.

### Global INET registry

Maintains the global creator namespace and the delegation record that identifies the authoritative resolver for each creator. It should not need to store every resource or hosting address.

### Creator resolver

Authoritative for a creator's resource namespace. It maps a resource name (or the default resource) to a destination such as a hostname, URL origin, or other explicitly defined endpoint representation.

### Provider / registrar

Offers creator registration, account management, and potentially resolver hosting. A provider may operate a resolver without hosting the customer's application.

### Hosting provider

Operates the actual website, API, or application. Hosting can be independent of the registrar and resolver provider.

### DNS and transport

If a resolver returns a hostname, normal DNS can resolve it. The client then communicates using established transports, initially HTTP/2 or HTTP/3.

## 3. Resolution flow

1. User enters or follows an INET URI.
2. Client parses creator, resource, path, query, and fragment.
3. Client queries the global registry for the creator's authoritative resolver.
4. Client queries that resolver for the selected resource or default resource.
5. Resolver returns a destination and applicable metadata.
6. Client resolves a hostname through DNS if necessary.
7. Client sends the HTTP request with path and query preserved.
8. Client applies the fragment locally.

## 4. Separation of concerns

| Concern | Responsible component |
| --- | --- |
| Global creator uniqueness | INET registry |
| Creator-to-resolver delegation | INET registry |
| Resource-to-destination mapping | Creator resolver |
| Creator account and registration | Provider / registrar |
| Website or API execution | Hosting provider |
| Hostname-to-IP lookup | DNS |
| Application request handling | Destination service |

## 5. Browser and server integration

Browser integration is a client implementation, not the definition of INET. A browser extension that accepts an address in a popup and redirects to HTTP(S) is only a usability workaround; it does not provide native handling of arbitrary `inet://` links. WebExtensions generally cannot claim arbitrary URI schemes as a full native protocol handler. A production browser implementation may require browser-level support or an operating-system protocol handler with a well-defined handoff.

An Apache module is likewise an implementation adapter. It may map configured local creator/resource pairs to explicitly configured document roots or proxy targets. It must not trust request headers or user-controlled path fragments to select filesystem roots.

## 6. Prototype boundary

A meaningful first prototype should demonstrate:

- Correct parsing and validation of the URI.
- A defined registry lookup interface (even if initially backed by a test registry).
- A creator resolver interface.
- Resource selection and default-resource behavior.
- Preservation of path and query, and client-side fragment handling.
- Clear errors and security boundaries.

A static JSON file can be a fixture for local testing, but reading JSON is not itself an INET implementation.
