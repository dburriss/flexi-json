# Design

Why `Flexi.Json` looks the way it does.

## Untyped, in the shape of FSharp.Data's `JsonValue`

Most code that reads JSON either maps it onto a record type or pokes at it dynamically. This library is for the second
case: you have a document, you do not want a type provider or a serializer, and you want to pattern match on it. The
`JsonValue` cases and the `Parse` / `ToString` members follow `FSharp.Data`'s `JsonValue`, so code written against that
type moves over with few changes, without the rest of the FSharp.Data dependency.

The accessors (`AsString`, `?name`, ...) are in opt-in modules (`JsonExtensions`, `JsonBuilders`) so the core type
stays small and you only see the members you asked for.

## Integers and floats are separate cases

JSON has one number type; the library has two. A number that fits in `int64` and has no fraction or exponent is
`Integer`, so large ids round-trip exactly. Everything else is `Float`, including integers beyond `int64`. That choice
is lossy by design: `1.10` becomes `1.1` and `1E+2` becomes `100`. When the spelling matters, `ParseWithMetadata`
returns the original text of each number alongside the value rather than carrying it in every `JsonValue`.

## Records keep order and duplicate keys

A `Record` is an array of key and value pairs, not a map. That keeps property order, keeps duplicate keys (which
RFC 8259 permits but discourages) and makes printing predictable. The cost is that lookup is linear and returns the
first match; `TryGetProperty` and the position maps all agree that the first duplicate wins.

## Positions live beside the value, not in it

A parsed `JsonValue` carries no source information, so values you build or edit are the same type as values you parse.
Positions and number text come back as separate maps keyed by JSON Pointer. You pay for them only when you call
`ParseWithPositions` or `ParseWithMetadata`, and a pointer is a stable way to ask "where did this node come from"
even after you have walked through the tree.

## Strict parser, with a depth limit

The parser accepts RFC 8259 JSON and nothing more (no comments, no trailing commas), and reports line and column for
every error. A nesting depth limit turns hostile input such as `[[[[...` into an ordinary parse error instead of a
stack overflow. Under Fable Python the default limit is lower, because CPython's frame limit is lower; see
[Fable differences](../reference/fable-differences.md).

## Immutable edits

`JsonBuilders` never mutates: each call returns a new value. That makes it safe to keep the original document, for
example to compare before and after, at the cost of rebuilding the path from the root when you edit something nested.

## No reflection, no printf, no regex

The library depends only on FSharp.Core and avoids reflection, `printf` and regular expressions. That is what makes it
Native AOT safe and lets the same source compile with Fable to JavaScript and Python.
