# Load the ZMenu 1.04 port as a Reloaded-II native mod — short design

## Intent
Use the private ZMenu 1.04 port with the user's Reloaded-II setup without breaking it. Tests on 2026-11-24 showed that
any Ultimate ASI Loader proxy tried (the ZIP's "1.0.0.0", 9.7.2 and 10.0.5) makes Steam API initialisation fail by
itself, even without ZMenu, and the game then closes. A baseline run with no loader works. ZMenu and the ScriptHook
rebuild are not the cause: they ran 28 s after the failure and placed their hooks correctly.

## Goals, non-goals, anti-goals
- Goal: ZMenu loads through Reloaded-II, so no proxy DLL is in the game folder, and it can be switched on and off
  in the Reloaded-II UI.
- Non-goal: finding out why UAL breaks the Steam API.
- Anti-goal: anything that changes how the other 56 Reloaded-II mods load, or that leaves the game folder in a state
  that the removal steps cannot undo.

## Approaches
1. **Reloaded-II native mod (chosen).** A mod folder whose `ModConfig.json` sets `ModNativeDll64` to the patched
   `ZMenuP5R.asi`. This is the same pattern as the installed P3RFix mod (`ModNativeDll64: P3RFix.asi`). Reloaded-II
   calls `LoadLibraryW` with `SetDllDirectory(<mod folder>)`.
2. Keep debugging UAL and Steam. Rejected: the cause is outside this project and there is no guaranteed outcome.
3. Reloaded-II's "Deploy ASI Loader". Rejected: it deploys UAL 9.7.2, which on its own broke Steam in run 4.

## Design
- **Mod folder:** `Reloaded-II\Mods\zmenu.p5r.port104\` with:
  - `ModConfig.json`: P3RFix's layout, `ModId` `zmenu.p5r.port104`, `SupportedAppId` `["p5r.exe"]`,
    `ModNativeDll64` `ZMenuP5R.asi`, no dependencies, the description marked as a private port;
  - `ZMenuP5R.asi`, the patched build from `dist/ZMenuP5R_1.04/` (SHA-256 `2A18FE04…`);
  - `bass.dll` from the ZIP, found through the mod folder as a DLL directory.
- **Game folder, because Windows looks in the application folder before the mod folder:**
  - `P5ScriptHook.dll` is replaced by the 1.04 rebuild, with the original kept in the port's `test\backup`.
    Otherwise ZMenu's static import would load the old DLL that breaks on 1.04.
  - `ZMenuP5R.ini` and `ZMenuAssets\` go here, because ZMenu opens them by relative path from the game's working
    directory (the same place its `PatternCache_v3` already lives).
  - `zmods_twitch.dll` is left out for now: Twitch is optional, and it is not a static import.
- **Not enabled automatically:** the user enables the mod in Reloaded-II for P5R. Enabling it writes to
  `AppConfig.json`, which is the user's own setting.
- **Install and removal:** extend `test/install-test.ps1` / `restore-test.ps1` with a `-ReloadedMod` mode that records
  every file added or replaced (including the mod folder), so removal is exact and the original DLL's hash is checked.
- **ScriptHook build:** keep the instrumented build (pid and ms log lines) for this test. Its logs are needed to read
  the result.

## Left to the builder
- The test: the user enables the mod, launches, and reports. Success means Steam is OK in the Reloaded log, the
  ScriptHook log shows the three hooks placed, and F7 opens the menu.
- If ZMenu turns out to read the ini or assets relative to its own module (the mod folder), move those files there.
  The first run's log and behaviour will show which.
- Load order: ZMenu loads during Reloaded's mod loading, earlier than UAL loaded it. The ScriptHook already retries
  the WndProc hook until the window exists. If anything else needs a later start, that is a finding to record, not
  something to guess at now.
