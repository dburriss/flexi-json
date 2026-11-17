# Edit a value

Open `JsonBuilders`. Every edit returns a new value and leaves the original unchanged.

```fsharp
open Flexi.Json
open Flexi.Json.JsonBuilders

let doc = JsonValue.Parse """{"name":"ann","age":30,"tags":["a","b"]}"""

doc.SetProperty("age", JsonValue.Integer 31L).ToString()
// {"name":"ann","age":31,"tags":["a","b"]}

doc.RemoveProperty("tags").ToString()
// {"name":"ann","age":30}

doc.["tags"].Append(JsonValue.String "c").ToString()
// ["a","b","c"]
```

To change a nested value, edit it and set it back on its parent:

```fsharp
let tags = doc.["tags"].SetItem(0, JsonValue.String "z")
doc.SetProperty("tags", tags).ToString()
// {"name":"ann","age":30,"tags":["z","b"]}
```

Notes:

- `SetProperty` replaces the first property with that name in place, or appends a new one.
- `RemoveProperty` removes every property with that name.
- The edits fail if the value is not a record (property edits) or not an array (item edits), or if an index is out of range.
