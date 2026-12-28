---
release type: minor
---

An object type can now get fields, interfaces and directives from
`@strawberry.type(name="...", extend=True)` classes passed to `Schema(types=[...])`:

```python
@strawberry.type
class Book:
    title: str


@strawberry.type(name="Book", extend=True)
class BookReviews:
    @strawberry.field
    def rating(self) -> int:
        return 5


schema = strawberry.Schema(query=Query, types=[BookReviews])
```
