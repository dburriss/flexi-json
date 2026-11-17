# Flexi.Json

A light, flexible, untyped JSON library for F#, in the shape of
[`FSharp.Data`'s `JsonValue`](https://fsprojects.github.io/FSharp.Data/library/JsonValue.html)
(`JsonValue.Parse`, pattern matching on the cases, `.ToString()`) without the rest of the FSharp.Data ecosystem.

- Strict RFC 8259 parser with line/column errors and a nesting depth limit
- Source positions: the span of every node, keyed by JSON Pointer
- Compact and pretty printer
- Dependency-free (FSharp.Core only), `netstandard2.0` and `net10.0`
- Native AOT safe: no reflection, no `printf`, no regex
- Fable safe: compiles to JavaScript and Python from the same source (the package ships its F# sources under `fable/`)

## Install

```sh
dotnet add package Flexi.Json --prerelease
```

## Quick start

```fsharp
open Flexi.Json
open Flexi.Json.JsonExtensions

let doc = JsonValue.Parse """{"name":"ann","age":30,"tags":["a","b"]}"""

match doc with
| JsonValue.Record props -> for (key, value) in props do printfn "%s = %O" key value
| _ -> ()

doc.["name"].AsString()   // "ann"
doc.ToString(true)        // pretty printed
```

## Documentation

- **Tutorial:** [Getting started](docs/tutorials/getting-started.md)
- **How-to guides:**
  [read values](docs/how-to/read-values.md),
  [edit values](docs/how-to/edit-values.md),
  [track source positions](docs/how-to/track-source-positions.md),
  [keep original number text](docs/how-to/keep-original-number-text.md),
  [handle parse errors](docs/how-to/handle-parse-errors.md),
  [publish with Native AOT](docs/how-to/aot.md)
- **Reference:** [API](docs/reference/api.md), [Fable differences](docs/reference/fable-differences.md)
- **Explanation:** [Design](docs/explanation/design.md)
- [Changelog](CHANGELOG.md)
- Working on the library itself? See [CONTRIBUTING.md](CONTRIBUTING.md).

## See also

[flexi-yaml](https://github.com/dburriss/flexi-yaml) is the sibling library for YAML, with the same untyped,
pattern-matchable shape.

## License

MIT
