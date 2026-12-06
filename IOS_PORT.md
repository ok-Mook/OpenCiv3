# iPadOS proof of concept

Baseline: upstream Development at `cfc85d79fadca884b1ca1deeb6497e9966e08e40`. Target: physical ARM64 iPad, landscape, standalone mode, Godot 4.4.1 .NET and .NET 8. No proprietary Civ III assets are to be committed. Keep desktop behavior unchanged.

## Validation gates

- [x] Fork and isolate development branch.
- [x] Verify Mac prerequisites (Xcode, Godot .NET, matching export templates, .NET 8 SDK, Git LFS).
- [x] Clone with recursive submodules and LFS; establish desktop build and standalone startup baseline.
- [x] Run existing engine tests and record failures before port changes.
- [ ] Create a minimal Godot C# iOS export and run on a physical device, using matching toolchain.
- [ ] Validate MoonSharp Lua execution, C# userdata, enum registration, and ruleset decoding under device AOT.
- [ ] Add an iOS export preset and resource staging, preserving real filesystem access for Lua/Text/Assets.
- [ ] Select standalone mode on first iOS launch; route settings, logs and saves to writable sandbox storage.
- [ ] Launch main menu, generate a map, advance one turn, save and reload, relaunch.
- [ ] Check desktop regressions. Touch UI and original asset import are later milestones.

## Mac baseline (when available)

```sh
dotnet --list-sdks
xcodebuild -version
xcode-select -p
git lfs version
git clone --branch ios/proof-of-concept --recurse-submodules https://github.com/ok-Mook/OpenCiv3.git
cd OpenCiv3
git lfs pull
git submodule status --recursive
dotnet build C7/C7.sln
dotnet test C7/C7.sln --no-build
```

The Assets submodule uses an SSH URL; if checkout fails due to SSH authentication, configure a local HTTPS URL for that submodule rather than changing upstream metadata. Open `C7/project.godot` in Godot 4.4.1 .NET and verify standalone mode. See the device probe checkpoint below for reported progress.

## Risk register

| Risk | Source | Mitigation / test |
|---|---|---|
| AOT and trimming | C7Engine/Lua/GameMode.cs; C7/GlobalSingleton.cs | Probe dynamic type/enum registration and userdata calls; consider MoonSharp hardwiring or preserving metadata only if needed. |
| Resource location | C7/GamePaths.cs; C7Engine/Lua/GameMode.cs | Stage physical Lua, Text and Assets directories within app bundle or extract from resource pack; keep writable files separate. |
| First launch | C7Engine/C7Settings.cs; C7/GlobalSingleton.cs | Standalone defaults false upstream; choose standalone on iOS without changing desktop default. |
| Serialization | C7Engine/C7GameData/Save; System.Text.Json dependency | Inspect actual serialization paths and exercise ruleset load, save and reload before selecting fixes. |
| Signing/export | C7/export_presets.cfg | Generate preset using matching editor; keep personal signing settings out of git; verify SideStore IPA compatibility. |
| Asset licensing | C7/Assets submodule | Retain upstream notices and inspect per-asset licenses before distribution. |

## Scope and evidence

This document tracks the initial static audit, desktop validation and subsequent port checkpoints. Godot iOS C# export is experimental; exact runtime/AOT settings and required Xcode version must be verified. No gameplay, engine version or desktop configuration changes are included in this commit.

## Desktop baseline — 2026-12-05

User-verified macOS 26.5.2 ARM64, Xcode 26.6, iOS SDK 26.5, Godot 4.4.1.stable.mono, SDKs 8.0.428 and 10.0.201. Build using SDK 10.0.201 targeting net8.0: 7 projects, 117 warnings, 0 errors. Tests: 392 total, 375 passed, 17 skipped (reasons unverified), 0 failed, 21.3 s. Standalone gameplay smoke test: 11/11 passed, including world generation, rendering, unit movement, city founding, turn progression, save/load and exit. Original Civ III assets not needed. Asset SSH resolved with local HTTPS override; font import repaired; direct game launch succeeded. No game source changes.

Open risks: six ImageSharp advisories in EngineTests; .NET 8 workload verification warning; neither SDK lists installed workloads. Matching iOS template present (ios.zip, 172 MB). At this desktop checkpoint, device compilation was unverified; see the subsequent checkpoint below.

## iOSProbe checkpoint — 2026-12-05 (reported, evidence pending)

The project conversation reports a successful isolated iOSProbe: .NET 8 NativeAOT ARM64 compilation, Xcode build, IPA packaging, SideStore installation and execution on a physical iPad, with 8/8 probe tests passing. The probe source, raw test output and exact build configuration have not been located in this branch or independently verified. Do not treat this as evidence of a successful Godot C# export or full OpenCiv3 build, or assume MoonSharp-specific gates passed without the test breakdown.

## Current next steps

- [ ] Recover and commit the probe source, reproducible build instructions and device test breakdown; reconcile the validation gates above against that evidence.
- [ ] Audit full OpenCiv3 NativeAOT/trimming compatibility, particularly MoonSharp registration and serialization.
- [ ] Configure a minimal/full Godot C# iOS export as appropriate to the verified probe coverage.
- [ ] Attempt full game compilation and resolve platform-specific failures.
- [ ] Package and install the full game on iPad; validate launch, standalone map generation, turn progression and save/load.
- [ ] Re-run desktop regression tests after code changes.

The verified desktop baseline does not need to be repeated before beginning port work. Keep the upstream/default branch unchanged and do not commit proprietary assets or signing credentials.
