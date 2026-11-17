# Read values from a document

Open the extensions, then use the accessor you need. They raise if the value is not the expected shape, so use the
`Try*` forms when the shape is not guaranteed.

```fsharp
open Flexi.Json
open Flexi.Json.JsonExtensions

let doc = JsonValue.Parse """{"name":"ann","age":30,"tags":["a","b"]}"""

doc.["name"].AsString()          // "ann"
doc?age.AsInteger()              // 30
doc.["tags"].[1].AsString()      // "b"
```

## When a property or item may be missing

```fsharp
doc.TryGetProperty "nope"        // None
doc.["tags"].TryGetItem 5        // None
```

## Reach into a nested value with a JSON Pointer

```fsharp
doc.TryGetPointer "/tags/1"      // Some (String "b")
```

Pointers follow RFC 6901: `""` is the value itself, and `~0` / `~1` escape `~` and `/`.

## Read all properties or items

```fsharp
doc.Properties()                 // (string * JsonValue)[] in source order, duplicates kept
doc.["tags"].AsArray()           // JsonValue[]
```

Both return an empty array if the value is not a record or array.
