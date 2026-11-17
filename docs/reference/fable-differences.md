# Fable differences from .NET

Reference for how `Flexi.Json` behaves under [Fable](https://fable.io) 5.21.0 (JavaScript and Python) compared with .NET.

The library compiles to JavaScript and Python from the same source. The package ships its F# sources and project
file under `fable/`, so a plain `PackageReference` works from a Fable project.

## Numbers

| Topic | Behaviour |
|---|---|
| `Integer of int64` | Exact on all three targets, including `Int64.MaxValue`/`MinValue` and `9007199254740993`. |
| Integers outside `int64` | Become `Float`. |
| `-0` | `Integer 0`. |
| `-0.0` | `Float -0.0` (sign kept). |
| `int64` in JS | Consumers see `Long` objects, not numbers. |
| Float text | .NET prints `1E+21`, `5E-324`; JS and Python print `1e+21`, `5e-324`. Same value, different spelling. |
| NaN, infinities | Print as `null`. |

The output is valid JSON and round-trips on every target. Do not compare float text across targets.

## Python

| Topic | Behaviour |
|---|---|
| Default `maxDepth` | `JsonValue.DefaultMaxDepth` is 200 (512 elsewhere). CPython allows about 1000 frames and the parser uses about 2 per level. |
| Input deeper than `maxDepth` | A normal `JsonParseError`, not a `RecursionError`. Pass `maxDepth` to change the limit. |
| Strings | Code points, not UTF-16 units. An astral character has `Length` 1, so `Pos.Column` / `Offset` count it as one unit (JS and .NET count two). |
| Lone surrogates | Cannot be represented. |
