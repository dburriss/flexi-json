# Find where a node came from in the source

Use `ParseWithPositions` to get the span of every node, keyed by JSON Pointer.

```fsharp
open Flexi.Json

let value, spans = JsonValue.ParseWithPositions "{\n  \"a\": [1, 2]\n}"

spans.["/a/1"]
// { Start = { Line = 2; Column = 12; Offset = 13 }; End = { Line = 2; Column = 13; Offset = 14 } }
```

Use `""` for the root. Use `TryParseWithPositions` to get a `Result` instead of an exception.

To slice the original text for a node, use its offsets:

```fsharp
let source = "{\n  \"a\": [1, 2]\n}"
let span = spans.["/a/1"]
source.Substring(span.Start.Offset, span.End.Offset - span.Start.Offset)   // "2"
```

If the same key appears twice in an object, the first one owns the pointer.
