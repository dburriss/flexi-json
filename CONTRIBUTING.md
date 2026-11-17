# Contributing

## Build and test

```sh
dotnet build -c Release          # expect 0 warnings
dotnet test -c Release
scripts/fable-test.sh            # Fable JS and Python
```

The shared test sources must pass on .NET, Fable JS and Fable Python.

## Run the tests under Fable

```sh
scripts/fable-test.sh            # JS and Python
scripts/fable-test.sh js
scripts/fable-test.sh python
```

The script exits non-zero when any test fails or the run crashes.

Prerequisites:

- .NET SDK 8+ (Fable is pinned to 5.21.0 in `.config/dotnet-tools.json`; the script runs `dotnet tool restore`)
- JS: `bun` or `node` (anything that runs ES modules)
- Python: 3.12+ (3.13 tested). The script creates `tests/Flexi.Json.Fable/.venv` and installs `fable-library==5.21.0`
- Network the first time

When you add a test file to `tests/Flexi.Json.Tests`, add the same `<Compile Include=...>` line to
`tests/Flexi.Json.Fable/Flexi.Json.Fable.fsproj`.

### How the Fable run works

xUnit and FsCheck cannot run under Fable, so `tests/Flexi.Json.Fable` compiles the **same test files** as
`tests/Flexi.Json.Tests` instead of keeping a copy that could drift.

- **Shims:** `XunitShim.fs` and `FsCheckShim.fs` provide just enough of the xUnit and FsCheck surface for the shared
  sources to compile. FsCheck is replaced by a seeded generator (same sequence on every target and run, no shrinking),
  so the .NET and Fable runs explore different cases.
- **Generated files** (git-ignored): Fable has no reflection and no file system access, so
  `scripts/fable-gen-runner.fsx` generates `Runner.generated.fs` (one entry per `[<Fact>]`, `[<Theory>]` data set or
  `[<Property>]`) and `JsonTestSuite.generated.fs` (the vendored JSON Test Suite embedded as strings).
- **JSON Test Suite:** `JsonTestSuiteTests.fs` reads files from disk, so `JsonTestSuiteFable.fs` runs the same
  y_/n_/i_ checks against the embedded corpus. Files that are not valid UTF-8 are stored as "no text" and count as
  rejected, as in the .NET test.
- `tests/Flexi.Json.Fable` is not in `Flexi.Json.slnx`, so `dotnet build` and `dotnet test` never compile it.

### Where Fable behaviour differs in the source

The differences are `#if FABLE_COMPILER` / `#if FABLE_COMPILER_PYTHON` branches in `src/Flexi.Json/JsonValue.fs`; on
.NET every branch is the BCL call the code always made. User-facing behaviour is documented in
[Fable differences](docs/reference/fable-differences.md).

## Native AOT check

```sh
dotnet publish tests/Flexi.Json.AotCheck -c Release -r <rid>
```

## Release

```sh
./publish.sh --dry-run           # see CHANGELOG.md; tags trigger the publish workflows
```
