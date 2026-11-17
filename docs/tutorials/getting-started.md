# Getting started

In this tutorial you will parse a JSON document, read values from it, change it and print it back. It takes about five
minutes and assumes you can run an F# script or console app.

## 1. Create a project and install the package

```sh
dotnet new console -lang F# -o flexi-demo
cd flexi-demo
dotnet add package Flexi.Json --prerelease
```

## 2. Parse a document

Replace the contents of `Program.fs` with:

```fsharp
open Flexi.Json

let doc = JsonValue.Parse """{"name":"ann","age":30,"tags":["a","b"]}"""

printfn "%O" doc
```

Run it with `dotnet run`. You should see the document printed back:

```
{"name":"ann","age":30,"tags":["a","b"]}
```

## 3. Read values

Add this after the `printfn`:

```fsharp
open Flexi.Json.JsonExtensions

printfn "%s is %d" (doc.["name"].AsString()) (doc?age.AsInteger())
```

(Move the `open` line to the top of the file.) Run again. You should see:

```
ann is 30
```

## 4. Pattern match

Add:

```fsharp
match doc with
| JsonValue.Record props -> for (key, value) in props do printfn "%s = %O" key value
| _ -> ()
```

You should see one line per property:

```
name = "ann"
age = 30
tags = ["a","b"]
```

## 5. Change it and print it

Add:

```fsharp
open Flexi.Json.JsonBuilders

let older = doc.SetProperty("age", JsonValue.Integer 31L).RemoveProperty("tags")
printfn "%s" (older.ToString(true))
```

(Again, put the `open` at the top.) You should see a pretty printed document with the new age and no tags:

```
{
  "name": "ann",
  "age": 31
}
```

`doc` itself did not change: every edit returns a new value.

## Where next

- Do a specific task: see the [how-to guides](../how-to/).
- Look something up: [API reference](../reference/api.md).
- Understand the choices behind the API: [Design](../explanation/design.md).
