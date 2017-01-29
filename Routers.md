**app** - is an instance of App class, which has a handlers methods, such as: get(), post(), put(), patch(), delete(), all().

This methods builded using lambda expressions, and has some parameters such as:

**path: "/"** - way which handled,

**lambda with 'req', 'res' arguments**: ```(req, res) -> {}```

In body of lambda you may use 'req' and 'res' objects, which contains some methods for requests processing, and similar response methods.

```java
app.get("/", (req, res) -> {
    // GET request
});

app.post("/", (req, res) -> {
    // POST request
});

app.put("/", (req, res) -> {
    // PUT request
});

app.patch("/", (req, res) -> {
    // PATCH request
});

app.delete("/", (req, res) -> {
    // DELETE request
});

app.all("/", (req, res) -> {
    // Handle of the all types of requests
});
```