# API reference

Namespace `Flexi.Json`. Task-oriented examples are in the [how-to guides](../how-to/).

## `JsonValue`

```fsharp
Null | Boolean of bool | Integer of int64 | Float of float | String of string
| Array of JsonValue[] | Record of (string * JsonValue)[]
```

- Cases must be qualified: `JsonValue.Null`.
- Integers that fit in `int64` are `Integer`; anything with a fraction or exponent, or beyond `int64`, is `Float`.
- Records keep property order and duplicate keys.

## Parsing

| Raises | Returns `Result` | Returns option | Also returns |
|---|---|---|---|
| `Parse` | `TryParseResult` | `TryParse` | |
| | `TryParseWithPositions` | | `ParseWithPositions`: `JsonValue * Map<string, Span>` |
| | `TryParseWithMetadata` | | `ParseWithMetadata`: `JsonParsed` |

All take an optional `maxDepth`. `JsonValue.DefaultMaxDepth` is 512, or 200 under Fable Python.

Parsing is strict RFC 8259.

## Printing

| Call | Result |
|---|---|
| `ToString()` | Compact JSON. |
| `ToString(true)` | 2-space pretty printed. |

## Types

| Type | Shape |
|---|---|
| `Span` | `{ Start: Pos; End: Pos }`. `End` is exclusive. |
| `Pos` | `{ Line; Column; Offset }`. `Line` and `Column` are 1-based; `Offset` is a 0-based index into the source string. |
| `JsonParsed` | `{ Root: JsonValue; Spans: Map<string, Span>; NumberText: Map<string, string> }` |
| `JsonParseError` | Structured error with `Message` and `Pos`. |
| `JsonParseException` | Raised by `Parse`. Has `Line`, `Column`, `Offset` and the structured `Error`. |

`Spans` and `NumberText` are keyed by JSON Pointer (`""` is the root). `NumberText` has an entry only for numbers. For
duplicate keys the first one owns the pointer.

`Integer` and `Float` lose how a number was written (`1.10` becomes `1.1`, `1E+2` becomes `100`, an integer beyond
`int64` becomes a lossy `Float`); `NumberText` holds the exact source text.

## `Flexi.Json.JsonExtensions`

Accessors that raise if the value is not of the expected shape.

| Member | Notes |
|---|---|
| `.["key"]`, `?key` | Property by name. |
| `AsString`, `AsBoolean` | Fail for any other case. |
| `AsInteger`, `AsInteger64` | `Integer`, or a `Float` that is a whole number in range. `AsInteger` fails if it does not fit an `int`. |
| `AsFloat`, `AsDecimal` | `Float` or `Integer` (widened). |
| `AsArray`, `Properties()` | Empty if the value is not an array / record. `Properties()` keeps order and duplicates. |
| `InnerText()` | Concatenated text of all scalars. |
| `GetProperty`, `TryGetProperty` | First property with that name; `GetProperty` fails if absent. |
| `TryGetItem index` | |
| `TryGetPointer pointer` | RFC 6901. |

## `Flexi.Json.JsonBuilders`

Immutable edits; each returns a new value.

| Member | Behaviour |
|---|---|
| `SetProperty(key, v)` | Replaces the first property with that name in place, or appends. Fails if not a record. |
| `RemoveProperty(key)` | Removes every property with that name. Fails if not a record. |
| `SetItem(index, v)`, `RemoveItem(index)` | Fail if not an array or out of range. |
| `Append(v)` | Fails if not an array. |

## Targets

`netstandard2.0` and `net10.0`; Fable JavaScript and Python (see [Fable differences](fable-differences.md)).
