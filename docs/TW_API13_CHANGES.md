# RotationSolver Taiwan API 13 maintenance

## Lineage

- Upstream: <https://github.com/FFXIV-CombatReborn/RotationSolverReborn> (remote `upstream`, default branch `main`). The fork is remote `origin`.
- Base: `f24bf4bc06d482ced10e9981392fb2d1fc596e85` ("Merge pull request #1098 from FFXIV-CombatReborn/SpeelingFix", tag `7.3.8.29`, committed 2025-12-15). At this commit `RotationSolver/RotationSolver.csproj` uses `Dalamud.NET.Sdk/13.0.0` with `DalamudPackager` 13.1.0, and `manifest.json` sets `DalamudApiLevel` and `TestingDalamudApiLevel` 13.
- Evidence: the next upstream commit moving `DalamudApiLevel` is `d4f2395e80d11059af16f1cf1328b169b8f2d682` ("Full release for FFXIV patch 7.4 and dalamud beta.", 2025-12-19), whose first parent is the base. It moves `DalamudApiLevel` and `TestingDalamudApiLevel` in `manifest.json` from 13 to 14, and the target framework in `Directory.Build.props` from `net9.0-windows` to `net10.0-windows`.
- Other remotes compared: none.
- Local commits on `api13`: this record and `AGENTS.md` only (`00fde51`, `b48a14b`, `56d8426`).

## Changes

None. The branch is the upstream base unchanged.

## Build and package

Build command, run from the repository root:

```bash
dotnet restore RotationSolver/RotationSolver.csproj --locked-mode "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo
dotnet build RotationSolver/RotationSolver.csproj -c Release --no-restore "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo -p:Version=7.3.8.29 -p:AssemblyVersion=7.3.8.29 -p:FileVersion=7.3.8.29
```

Last verified build: 2026-11-29, commit `b48a14b4d`, through `scripts/build_plugins.py` in the home repo:

- `DalamudApiLevel`: 13.
- `AssemblyVersion`: 7.3.8.29 in the DLL, upstream's release tag `7.3.8.29`, which points at the base; upstream's CI passes the tag as `AssemblyVersion`. The published manifest says 7.3.8.2901 (Taiwan patch 1; see the home repo's `AGENTS.md`, Registry).
- Package: `.local/packages/RotationSolverReborn/latest.zip` in the home repo, the build's `RotationSolver/bin/Release/RotationSolver/latest.zip` with that manifest version.
- `latest.zip` SHA-256: `4e5f8b0bb13a9fa0be1ae37ef10e665114c9054ae9c79075f9eae538878ad442`.

Earlier deployed copy (manifest file dated 2026-08-06; not redeployed on 2026-11-27):

- `DalamudApiLevel`: 13.
- `AssemblyVersion`: 1.0.0.0.

## Runtime verification

Confirmed in game: Not recorded.

Pending: plugin load in the Taiwan client.

## Rebase policy

The base is the first parent of the API 14 transition `d4f2395`, so no newer upstream `main` revision stays on API 13. Take a later upstream fix only as an individual cherry-pick that keeps `Dalamud.NET.Sdk/13.0.0`, `DalamudApiLevel` 13 and `net9.0-windows`. Before replacing or rebasing, list local commits with `git log --oneline HEAD --not --remotes`.
