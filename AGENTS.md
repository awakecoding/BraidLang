# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project overview

Braid is an experimental shell and scripting language by Bruce Payette. It is implemented mostly in C# and hosted from PowerShell. The language is Lisp-like, uses `.tl` source files for Braid code, and integrates closely with PowerShell and .NET.

## Build and run

Use PowerShell 7.4 or newer from the repository root.

```powershell
.\build.ps1
```

The default build path uses:

```powershell
dotnet build .\src\BraidCore.csproj
```

After a successful build, the runtime is staged into `.\stage`. Run a simple smoke test with:

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File .\stage\BraidRepl.ps1 str "Braid runtime OK"
```

To start the interactive REPL:

```powershell
.\Start-Braid.ps1
```

Use `.\build.ps1 -Optimize` for Release builds and `.\build.ps1 -Clean` to clean before building.

## Tests and validation

For code changes, run the most relevant existing validation. At minimum, build and smoke-run Braid:

```powershell
.\build.ps1
pwsh -NoProfile -ExecutionPolicy Bypass -File .\stage\BraidRepl.ps1 str "Braid runtime OK"
```

For language/runtime behavior changes, inspect `Tests\unittests.tl` and prefer running the existing Braid test harness instead of inventing a separate test framework.

The default test runner suite is portable and is expected to pass on Windows, Linux, and macOS:

```powershell
.\Tests\Run-BraidTests.ps1 -Suite portable
```

Use `-Suite windows` for Windows-only integration coverage and `-All` only for exploratory full-suite runs; full-suite failures are not currently a CI baseline. Keep new language/runtime tests in the portable suite unless they require an explicit exclusion for Windows-only APIs, interactive console/completion behavior, or another documented non-portable dependency.

Documentation-only changes do not require a build unless they alter documented commands or generated artifacts.

## Coding conventions

- Keep changes small and focused; this is an experimental language implementation with many tightly coupled runtime behaviors.
- Prefer existing interpreter patterns in `src\braid.cs`, `src\parse.cs`, `src\evaluate.cs`, and `src\builtins.cs`.
- Preserve PowerShell/.NET interop behavior unless the requested change explicitly alters it.
- Use Windows path separators in commands and documentation.
- Use ASCII in source and docs unless the edited file already uses non-ASCII or the change requires it.
- Avoid broad catch blocks or silent fallbacks. Surface build/runtime errors clearly.

## Generated files and cleanup

Do not commit generated build output:

- `stage\`
- `src\bin\`
- `src\obj\`

After local validation, remove generated artifacts unless the user explicitly wants them left in place.

Leave unrelated user files and changes alone, including temporary Office lock files such as `~$*.pptx`.
