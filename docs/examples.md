# INET Examples

These examples illustrate the current proposed URI semantics. They are conceptual and do not imply that the named services currently support INET.

## RailRoad Games

```
inet://@rrgames:abookable/?view=book&id=123
inet://@rrgames:content/rspm.zip
```

The first address selects the `abookable` resource and passes the query to that service. The second selects the `content` resource and requests the path `/rspm.zip`.

## Default resource

```
inet://@google/search?q=weather
```

No resource is specified, so the creator's default resource is selected. The service receives `/search?q=weather`.

## Named resource

```
inet://@anthropic:claude/newchat
```

The `claude` resource is selected and receives the path `/newchat`.

## Path with multiple segments

```
inet://@github/fegmbh-rrg/abookable
```

The creator is `github`; the resource is omitted; the default resource is selected. The full path is `/fegmbh-rrg/abookable`. The path segments do not select INET resources.

## Fragment

```
inet://@rrgames:abookable/book/123#reviews
```

The fragment `reviews` is handled client-side and is not included in the HTTP request.
