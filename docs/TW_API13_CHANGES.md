# RotationSolver Taiwan API 13 maintenance

## Lineage

- Upstream: <https://github.com/FFXIV-CombatReborn/RotationSolverReborn> (remote `upstream`, default branch `main`). The fork is remote `origin`.
- Base: `f24bf4bc06d482ced10e9981392fb2d1fc596e85` ("Merge pull request #1098 from FFXIV-CombatReborn/SpeelingFix", tag `7.3.8.29`, committed 2025-12-15). At this commit `RotationSolver/RotationSolver.csproj` uses `Dalamud.NET.Sdk/13.0.0` with `DalamudPackager` 13.1.0, and `manifest.json` sets `DalamudApiLevel` and `TestingDalamudApiLevel` 13.
- Evidence: the next upstream commit moving `DalamudApiLevel` is `d4f2395e80d11059af16f1cf1328b169b8f2d682` ("Full release for FFXIV patch 7.4 and dalamud beta.", 2025-12-19), whose first parent is the base. It moves `DalamudApiLevel` and `TestingDalamudApiLevel` in `manifest.json` from 13 to 14, and the target framework in `Directory.Build.props` from `net9.0-windows` to `net10.0-windows`.
- Other remotes compared: none.
- Local commits on `api13`: this record and `AGENTS.md` (`00fde51`, `b48a14b`, `56d8426`), and the Traditional Chinese localization in `## Changes`.

## Changes

- Localize the configuration sidebar labels and their help references in `RotationSolver/UI/RotationConfigWindow.cs`, the contributor count in `WelcomeWindow.cs` and the experimental setting tooltip through `Searchable.Description` and the existing `tw` catalog. The sidebar uses the tab enum for its ImGui IDs and still shows the current job abbreviation, AutoDuty and Debug.
- Traditional Chinese kept-English decisions (2026-12-01): replaced kept English mode names `Auto` (`自動`), `Manual` (`手動`), `Off` (`關閉`), `Target-Only` (`僅選取目標`) in non-command prose (`CycleType.cs`, `DTRType.cs`, `RSCommandType.cs`, `RSCommands_StateSpecialCommand.cs`) and `Arkveld MegaPotion` (`回復藥G`, `MonsterHunterDefault.cs`) in `RotationSolver/Localization/zh-TW.json`.

- Keep the English sidebar IDs exactly as upstream: in English the sidebar `Selectable` and the collapsed icon button use the displayed name again (the player's job, `Duty - Variant`, ...); only with Dalamud language `tw` do they use `translation###Tab` and the tab name, so IDs stay stable while translated. `Loc.IsTraditionalChinese` exposes the language check. The welcome tips now quote tab names (「技能」分頁) instead of separating them with spaces.
- Translation breakage fixes (2026-12-01, items 3 and 17): `RotationSolver/UI/RotationConfigWindow_Config.cs` gates `TargetingType.GetDescription()` on `Loc.IsTraditionalChinese` so non-`tw` languages show the upstream `Enum.GetNames<TargetingType>()` values (`HighHPPercent`, etc.) and identical ImGui IDs; `RotationSolver/UI/ControlWindow.cs` shows `autoMode.GetDescription()` under `tw` and `autoMode.ToString()` otherwise.

- Traditional Chinese (Taiwan) interface localization, first pass (P0 and the main settings): added `RotationSolver.Basic/Loc.cs` (namespace `RotationSolver.Basic`, so both assemblies reach it through the existing `InternalsVisibleTo`), and `RotationSolver/Localization/zh-TW.json` (772 entries), which `RotationSolver.Basic.csproj` embeds as `RotationSolver.Basic.Localization.zh-TW.json`. `RotationSolverPlugin` calls `Loc.Init` after `ECommonsMain.Init` and `Loc.Dispose` after `ECommonsMain.Dispose`; Chinese shows only while Dalamud's language is `tw`. Attribute text stays English in source and is translated where it is read: `EnumExtensions.GetDescription` (`UiString`, command help, `RotationConfigWindowTab`, the `Data` and condition enums, unit descriptions) and `Searchable.Name`/`Description` (the `[UI]` settings in `Configs.cs`). Literals are wrapped with `Loc.T`/`Loc.F` in the commands, the config, control, welcome, easter-egg and timeline windows, `ImGuiHelper`, `ActionContextMenu`, system warnings and toasts. Hardcoded: the manifest description and punchline in `RotationSolver/RotationSolver.yaml`. Not translated in this pass: rotation config names and option descriptions in `RebornRotations/` and `ExtraRotations/` (read through `RotationConfigCombo`), condition-editor property descriptions in `CustomRotation_OtherInfo.cs`, `CustomRotation_BasicInfo.cs` and `DutyRotation.cs`, the `StateCommandType.Auto` help (its description is a concatenated constant), the welcome window's contributor count, and the Debug tab. The inventory `docs/zh-TW-inventory.tsv` omits the source generator's `RotationSolver.SourceGenerators/Properties/Resources.resx`, which is not interface text and holds a 1.8 MB value the home repo's `inventory.py` and `lint.py` cannot read.
- Traditional Chinese localization, second pass (rotation configs): the rotation config names and option values in `RebornRotations/` and `ExtraRotations/` (1074 catalog entries in all) are translated where they are drawn: `RotationConfigWindow` passes `IRotationConfig.DisplayName` through `Loc.T` for the label and the text-field hint, and shows `Loc.T` of each `RotationConfigCombo.DisplayValues` entry in the combo while storing the English value as before, in both the Rotation and Duty Rotation tabs; the `/rotation Settings` chat confirmation translates the config name the same way. The `StateCommandType.Auto` help is now one literal instead of a concatenated constant, so its catalog key matches. The `TargetingType` combo in Target > Configuration now lists each value's `[Description]` through `GetDescription` instead of the enum name (English shows "High HP%" where it showed "HighHPPercent"). Every attribute text read at runtime is marked `wrapped at use` with its accessor in the inventory. Left as `preserve` because no code reads them at this base: the condition classes and condition-type enums in `Configuration/Conditions/`, `CanUseOption`, and the property descriptions in `CustomRotation_OtherInfo.cs`, `CustomRotation_BasicInfo.cs` and `DutyRotation.cs` (the condition editor is gone). `highlight` follows the shared glossary (標示) in the manifest description and the settings. Still English: the welcome window's contributor count and the Debug tab.
- `RotationSolver/Commands/RSCommands_BasicInfo.cs`: `RSCommands.Disable` removes the four command handlers only after `Enable` has registered them. `ChangeUITranslation` runs `Disable` then `Enable` to refresh the help text, and its first call at startup came before any registration, so Dalamud logged `Command "/rotation" not found` (and the same for `/rsr`, `/rotation Auto`, `/rotation Off`) on every load. Upstream main still does this; reported upstream.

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

Pending (sidebar): open `/rotation` with Dalamud set to `tw` and check Main, Job (when logged out), Duty (when available), Actions, List, Basic, UI, Auto, Target and Extra. Check the current job abbreviation, AutoDuty, the Debug tab, the collapsed sidebar and experimental setting tooltips, and the welcome window contributor count. Switch Dalamud to English and check the same labels and messages.

Pending (kept-English decisions): with Dalamud set to `tw`, check the Cycle Type / DTR Type dropdowns, command help descriptions, `/rotation` state chat messages (`目標選取：關閉` / `手動`), and Monster Hunter duty rotation config (`回復藥G`); switch to English and verify the original English returns.

Pending (breakage fixes): with Dalamud set to `tw`, check Target > Configuration targeting options and the Control Window targeting line show the translated descriptions (e.g. `HP% 高`); switch to English and verify both show the upstream enum names (e.g. `HighHPPercent`).

Confirmed in game: Not recorded.

Pending: plugin load in the Taiwan client.

Pending (localization): with Dalamud language `tw`, open `/rotation` settings and check the sidebar tab tooltips, the Basic, UI, Auto, Target, List, Extra and AutoDuty settings, the About tab, the control and next-action windows, the welcome window, the Rotation and Duty Rotation tabs' config labels, hints and combo values for the current job, the Target > Configuration targeting-type combo, the rotation description table, `/rotation` command help in `/xlhelp`, and the chat output of `/rotation Settings` and `/rotation Auto|Manual|Off` (with "Show toggled setting and new value in chat" on) in Traditional Chinese; then switch Dalamud to English and check the same screens show English.

## Rebase policy

The base is the first parent of the API 14 transition `d4f2395`, so no newer upstream `main` revision stays on API 13. Take a later upstream fix only as an individual cherry-pick that keeps `Dalamud.NET.Sdk/13.0.0`, `DalamudApiLevel` 13 and `net9.0-windows`. Before replacing or rebasing, list local commits with `git log --oneline HEAD --not --remotes`.
