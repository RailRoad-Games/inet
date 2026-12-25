# INET

**Address the creator, not the server.**

INET is a proposed identity-based addressing and resolution system for reaching services through stable creator identities rather than directly exposing hostnames or server locations.

An INET address identifies a creator (a person, project, company, or organization), optionally selects one of that creator's resources, and may then address a path handled by the selected service.

> INET is currently a design proposal, not an established Internet standard. The documents in this repository describe the current concept and identify unresolved design questions.

## Address format

```
inet://@creator[:resource][/path][?query][#fragment]
```

Example:

```
inet://@rrgames:abookable/?view=book&id=123
inet://@rrgames:content/rspm.zip
inet://@google/search?q=weather
inet://@anthropic:claude/newchat
inet://@github/fegmbh-rrg/abookable
```

The components have deliberately narrow meanings:

- **Scheme** (`inet://`): identifies the INET addressing scheme.
- **Creator** (`@creator`): identifies the owner or publisher of the address namespace.
- **Resource** (`:resource`): optionally selects a service managed by that creator. If omitted, the creator's default resource is used.
- **Path** (`/path`): belongs to the selected service. INET does not interpret path segments as resources.
- **Query** (`?...`): application data passed to the service.
- **Fragment** (`#...`): client-side fragment, not part of the HTTP request.

The first slash after the creator/resource authority starts the service path. The colon is the only marker for a resource.

## Resolution model

The intended resolution flow is delegated:

1. A global INET registry finds the resolver responsible for the requested creator.
2. That creator resolver maps the optional resource (or default resource) to a destination.
3. If the destination is a hostname, ordinary DNS resolves it to network addresses.
4. The client connects using established transport protocols such as HTTP/2 or HTTP/3.

The global registry therefore needs to know who is authoritative for a creator, not every resource or server operated by that creator.

## Provider model

Independent providers or registrars may offer creator registration, customer management, and resolver operation. They do not have to host the customer's services.

Registration, resolution, and hosting are separate roles. A creator should be able to change provider, resolver, or hosting infrastructure without changing its public INET identity.

## Design principles

- Stable creator identities, independent of server location.
- Delegated resolution rather than a single central directory of all services.
- Resource selection is explicit; paths remain service-owned.
- Query parameters remain application data.
- Reuse existing Internet transport and DNS where appropriate.
- Portability, verifiable ownership, and secure delegation are core requirements.

## Documentation

- [URI specification](SPECIFICATION.md)
- [System architecture](ARCHITECTURE.md)
- [Resolution and delegation](RESOLUTION.md)
- [Providers and registrars](PROVIDERS.md)
- [Security considerations](SECURITY.md)
- [Roadmap and open questions](ROADMAP.md)
- [Examples](docs/examples.md)

## Prototype status

The earlier browser/server proof of concept was not a complete implementation of this architecture. A local JSON mapping alone is not INET resolution, and a browser popup is not native support for the `inet://` scheme. The next prototype should validate the URI semantics and resolution protocol independently before attempting deep browser or web-server integration.
