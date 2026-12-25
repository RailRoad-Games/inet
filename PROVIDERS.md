# INET Providers and Registrars

## 1. Concept

INET can support independent providers that offer creator registration and resolver services, similar in business shape to domain registrars. A provider does not have to host the customer's website or application.

## 2. Separate roles

- **Registry operator:** operates the global creator namespace and delegation system.
- **Registrar / provider:** registers creators, manages customer accounts, and may operate resolvers.
- **Resolver operator:** answers resource lookups for creators.
- **Hosting provider:** runs the actual service.

One organization may perform several roles, but the architecture should not require them to be combined.

## 3. Example

A customer registers `@felix` with a provider called DomainHub. The global registry delegates `@felix` to a resolver operated by DomainHub. The customer then configures resources such as `website`, `abookable`, and `api` to point to services hosted elsewhere.

The customer-facing addresses remain stable if the hosting target changes.

## 4. Portability

A creator should be able to move to another registrar or resolver operator without changing the creator identifier. This requires:
- A clear proof-of-control mechanism.
- An authenticated delegation update process.
- A transfer procedure that does not depend on the old provider's cooperation in every circumstance.
- Defined grace periods and recovery paths.
- Protection against unauthorized transfers and resolver takeover.

## 5. Provider competition

Providers may differentiate through price, reliability, resolver performance, privacy, tooling, support, and security. The protocol should avoid making one provider's proprietary resolver format mandatory.

## 6. Open governance questions

- Who operates and governs the global registry?
- How are creator identifiers allocated and disputes handled?
- Can users self-host their own resolver?
- What minimum interoperability and security requirements apply to providers?
- How are transfers, expiration, abuse reports, and account recovery handled?
