# Keep the exact text a number was written as

`Integer` and `Float` lose the original spelling. Use `ParseWithMetadata` when you need it, for example to preserve
`1.10` or an integer larger than `int64`.

```fsharp
open Flexi.Json

let parsed = JsonValue.ParseWithMetadata """{"price": 1.10, "big": 12345678901234567890}"""

parsed.NumberText.["/price"]   // "1.10"
parsed.NumberText.["/big"]     // "12345678901234567890"
parsed.Root                    // the same value Parse returns
parsed.Spans                   // the same map ParseWithPositions returns
```

`NumberText` is keyed by JSON Pointer and has entries only for numbers. Use `TryParseWithMetadata` to get a `Result`
instead of an exception.
