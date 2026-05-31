# BraidLang

Braid is an experimental shell and scripting language by Bruce Payette. It is implemented in C#, hosted from PowerShell, and uses Lisp-like `.tl` source files for the language prelude, libraries, tests, and examples.

## Build and run

Use PowerShell 7.4 or newer from the repository root:

```powershell
.\build.ps1
```

The default build path uses:

```powershell
dotnet build .\src\BraidCore.csproj
```

Run a non-interactive smoke test:

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File .\stage\BraidRepl.ps1 str "Braid runtime OK"
```

Start the interactive REPL:

```powershell
.\Start-Braid.ps1
```

Run a single Braid command:

```powershell
.\Start-Braid.ps1 str "hello from Braid"
```

Useful build switches:

```powershell
.\build.ps1 -Clean
.\build.ps1 -Optimize
.\build.ps1 -NonCore
```

`-NonCore` uses the legacy .NET Framework project and requires MSBuild. Normal development should use the default .NET 8 path.

## Continuous integration

The GitHub Actions workflow builds, smoke-tests, and runs the portable Braid `.tl` test suite on:

- Windows
- Linux
- macOS

Each workflow run uploads the staged runtime and Braid test logs as artifacts named for the platform.

The portable test suite is exclusion-based: new tests are expected to be portable unless they are explicitly excluded for a documented reason, such as Windows-only APIs, interactive console/completion behavior, or a known headless/full-suite gap. Windows CI also runs an additional Windows-only suite for PowerShell/file-system integration coverage.

## Tests and validation

For code changes, at minimum run:

```powershell
.\build.ps1
pwsh -NoProfile -ExecutionPolicy Bypass -File .\stage\BraidRepl.ps1 str "Braid runtime OK"
```

Run the CI-safe portable Braid test suite:

```powershell
.\Tests\Run-BraidTests.ps1
```

The runner defaults to `-Suite portable`, which is the same named suite used on Windows, Linux, and macOS CI. It verifies that tests actually ran, enforces a minimum test count, captures optional logs with `-LogPath`, and fails the PowerShell process if the harness reports failures or autoload errors.

Useful suites:

```powershell
.\Tests\Run-BraidTests.ps1 -Suite portable
.\Tests\Run-BraidTests.ps1 -Suite windows
.\Tests\Run-BraidTests.ps1 -Suite interactive
```

To try the full harness locally:

```powershell
.\Tests\Run-BraidTests.ps1 -All
```

Some full-suite tests currently depend on interactive console/completion behavior or known failing behavior and are not suitable for required headless CI. For language/runtime behavior changes, keep tests in the portable suite unless they need an explicit exclusion.
