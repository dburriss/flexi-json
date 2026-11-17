# Handle parse errors

## Without exceptions

```fsharp
open Flexi.Json

match JsonValue.TryParseResult "{\"a\": }" with
| Error e -> printfn "%s at %d:%d (offset %d)" e.Message e.Pos.Line e.Pos.Column e.Pos.Offset
| Ok value -> printfn "%O" value
// unexpected character '}' at 1:7 (offset 6)
```

Use `TryParse` if you only need an option.

## With exceptions

```fsharp
try JsonValue.Parse "[1,]" |> ignore
with :? JsonParseException as ex -> printfn "%s (line %d, column %d)" ex.Message ex.Line ex.Column
```

`JsonParseException` also has `Offset` and the structured `Error`.

## Accept deeper (or shallower) nesting

Every parse function takes an optional `maxDepth`:

```fsharp
JsonValue.Parse(text, maxDepth = 1000)
```

Input nested deeper than the limit is a normal parse error. The default is `JsonValue.DefaultMaxDepth`.
