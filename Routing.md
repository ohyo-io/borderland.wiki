### Routing

First look at design.

```rust
    let router = Rourer::new()
        .get(RegexMatch{"/article/(\d{4})"}, articlesHandler)
        .post(StrongMatch{"/api/v1"}, apiHandler)
        .get(StrongMatch{"/"}, landingHandler)
```
