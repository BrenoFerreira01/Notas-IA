# ZMenu as a Reloaded-II Native Mod — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

> **STATUS 2026-11-24: ON HOLD, being revised.** After this plan was written, the user asked for ZMenuP5R.ini and ZMenuAssets\ to live in the MOD folder instead of the game folder, and chose option 1: patch ZMenu so it uses its own folder in place of GetCurrentDirectoryA. ZMenu calls GetCurrentDirectoryA(0x104, buf) at normal-ASI VA 0x180030bf4 into a global at about 0x18679FB40, and the ini and asset names are relative strings. A read-only analysis that maps every ZMenu file access was started and then PAUSED by the user; partial output may be in analysis/reports/zmenu-paths.md and analysis/work/group-G/. To resume: re-run that analysis, verify it, update the design doc and this plan, then execute (Native was recommended; the user has not chosen yet).

**Goal:** Load the patched ZMenu 1.04 ASI through Reloaded-II as a native mod, with no ASI-loader proxy in the game folder, and run the in-game check.

**Architecture:** A mod folder template (`ModConfig.json`) is kept in the port. The existing `test/install-test.ps1` / `restore-test.ps1` gain a `-ReloadedMod` mode. It copies the ASI and `bass.dll` into a new Reloaded-II mod folder, puts the ini and assets in the game folder, swaps `P5ScriptHook.dll` for the rebuild, and records everything for an exact restore. The scripts take the game and Reloaded-II folders as parameters, so a test script can run them against temporary folders.

**Tech Stack:** Windows PowerShell 5.1, System.IO.Compression, Reloaded-II native mods (`ModNativeDll64`).

**Spec:** [../specs/2026-11-24-zmenu-reloaded-native-mod-design.md](2026-11-24-zmenu-reloaded-native-mod-design.md)

## Global Constraints

- Mod folder: `Reloaded-II\Mods\zmenu.p5r.port104\`; `ModId` `zmenu.p5r.port104`; `SupportedAppId` `["p5r.exe"]`; `ModNativeDll64` `ZMenuP5R.asi`; no dependencies; follow the layout of P3RFix's `ModConfig.json`.
- Mod folder contents: `ModConfig.json`, the patched `ZMenuP5R.asi` (SHA-256 `2A18FE04EEDD05D2B58AF45EA762B532E3B4F4F45BB57EABE15B72FFE3CBCA59`), and `bass.dll` from the ZIP.
- Game folder: `P5ScriptHook.dll` is replaced by the rebuild, with the original (SHA-256 `0A470F19BC02A2990C46EBF4C495C543A8D61749190D86A54089D87DAA325B72`) backed up first. `ZMenuP5R.ini` and `ZMenuAssets\` come from the ZIP. No proxy DLL and no `zmods_twitch.dll`.
- The scripts never edit Reloaded-II's `AppConfig.json`; the user enables the mod.
- Nothing here is published; the ZIP and the game executables are only read.
- No git repository: the "commit" steps are replaced by recording the result in the progress log of `docs/superpowers/plans/2026-11-18-zmenu-p5r-104.md`.

## Review Focus

- **A test install already recorded:** `-ReloadedMod` must abort without changing anything, as the other modes do. Test: run install twice; the second run aborts and the folders are unchanged.
- **Mod folder already exists** (for example, left over from a manual try): abort, do not overwrite. Test: create the folder first; install aborts.
- **A proxy DLL left in the game folder** (`xinput1_4.dll`, `dinput8.dll`, `winmm.dll`, `version.dll`, `dsound.dll`): abort, because it would bring the Steam failure back. Test: put a dummy `xinput1_4.dll` there; install aborts.
- **Restore when the user changed `ZMenuP5R.ini`** (ZMenu or the user may rewrite it): leave it in place and report it, while still removing everything else and restoring the DLL. Test: change the ini after install; restore keeps it and prints it.
- **Restore removes the mod folder entirely**, including files ZMenu may write there at runtime, so the user does not see a broken mod in Reloaded-II. Test: add an extra file to the mod folder after install; restore removes the folder.

---

### Task 1: Native-mod install and restore, tested against temporary folders

**Files:**
- Create: `test/zmenu-mod/ModConfig.json`
- Modify: `test/install-test.ps1` (add `-GameDir`, `-ReloadedDir` and `-ReloadedMod`)
- Modify: `test/restore-test.ps1` (add `-GameDir` and `-ReloadedDir`; handle `mod_dir` in the record)
- Test: `test/test-native-mod-scripts.ps1`

**Interfaces:**
- Produces:
  - `install-test.ps1 -ReloadedMod [-GameDir <path>] [-ReloadedDir <path>]`. The defaults are the real game and Reloaded-II folders. It writes `test/installed.json` with `added`, `replaced`, `created_dirs`, and a new `mod_dir` (an absolute path).
  - `restore-test.ps1 [-GameDir <path>] [-ReloadedDir <path>]`. It removes `mod_dir` recursively and otherwise behaves as before.
  - Both also accept `-Record <path>`, defaulting to `test/installed.json`, so the test can use its own record and never touch the real one.
- Consumes: the existing ZIP, `dist/ZMenuP5R_1.04/ZMenuP5R.asi`, `scripthook104/build/P5ScriptHook.dll` and `test/backup/`. Under `-Record`, the backup goes next to the record.

- [ ] **Step 1: Write the failing test `test/test-native-mod-scripts.ps1`.** It creates a temporary game folder under `test\tmp\` (on D:, the same volume as the game) containing a hard link to the real `P5R.exe` (`New-Item -ItemType HardLink`, never a write to the original), a copy of `P5ScriptHook.dll`, and a temporary `Reloaded-II\Mods`. It deletes `test\tmp\` at the end. It then runs the install with `-ReloadedMod -GameDir $tmpGame -ReloadedDir $tmpRel -Record $tmpRecord` and asserts:
  - `Mods\zmenu.p5r.port104\ModConfig.json` parses, with `ModId == "zmenu.p5r.port104"`, `ModNativeDll64 == "ZMenuP5R.asi"` and `SupportedAppId == @("p5r.exe")`;
  - the mod folder's `ZMenuP5R.asi` SHA-256 is `2A18FE04…CA59`, and `bass.dll` is present in the mod folder;
  - the game folder has `ZMenuP5R.ini` and `ZMenuAssets\` (3 files), and its `P5ScriptHook.dll` hash equals the rebuild's;
  - the game folder has no `ZMenuP5R.asi`, no `bass.dll`, no `zmods_twitch.dll` and none of the 5 proxy DLL names.

  Then the Review Focus cases, each in a fresh temporary pair:
  - a second install aborts with nothing changed;
  - an existing mod folder makes the install abort;
  - a dummy `xinput1_4.dll` makes the install abort;
  - after install, an edited ini and an extra file in the mod folder: the restore removes the mod folder, keeps and reports the ini, and restores `P5ScriptHook.dll` to `0A470F19…5B72`.

  The script exits 1 and prints `FAIL <what>` for each failed check, otherwise prints `all tests passed`.
- [ ] **Step 2: Run** `powershell -ExecutionPolicy Bypass -File test\test-native-mod-scripts.ps1`. Expected: FAIL, because the scripts do not know `-ReloadedMod`, `-GameDir`, `-ReloadedDir` or `-Record`.
- [ ] **Step 3: Implement.**
  - `test/zmenu-mod/ModConfig.json` copies P3RFix's field set, with the values from Global Constraints. `ModName` is "ZMenu P5R (1.04 private port)"; `ModAuthor` is "ZMenu author; 1.04 port private"; `ModVersion` is "24.01.03.2-port104"; the description says it is private and not for redistribution.
  - In `install-test.ps1`, add the parameters. The `-ReloadedMod` branch runs the same preconditions as today and adds: the mod folder must not exist, and none of the proxy DLLs may be present. It then copies `ModConfig.json` and the ASI, extracts `bass.dll` into the mod folder and the ini and assets into the game folder, backs up and swaps `P5ScriptHook.dll`, and writes the record with `mod_dir`.
  - In `restore-test.ps1`, add the parameters and `Remove-Item -Recurse` of `mod_dir` when it is present in the record.
- [ ] **Step 4: Run** the test again. Expected: `all tests passed`. Also re-run the existing `-LoaderOnly` and default modes against temporary folders, to confirm they are unchanged (the test covers one default-mode install and restore).
- [ ] **Step 5: Record** in the progress log: the test result and the files changed.

### Task 2: Real install and the in-game check (needs the user)

**Files:**
- Modify: `docs/superpowers/plans/2026-11-18-zmenu-p5r-104.md` (progress log)

- [ ] **Step 1:** Confirm that the game folder is clean: no `test/installed.json`, no proxy DLLs, and `P5ScriptHook.dll` is `0A470F19…`. Move any old `P5ScriptHook.log` to `test/P5ScriptHook.<run>.log`.
- [ ] **Step 2:** Run `test\install-test.ps1 -ReloadedMod` with the real folders. Expected: it lists the mod folder, `ZMenuP5R.ini`, the 3 assets and the replaced `P5ScriptHook.dll`.
- [ ] **Step 3:** The user enables "ZMenu P5R (1.04 private port)" for P5R in Reloaded-II, launches through the Reloaded-II shortcut, loads a save without saving, presses F7, then closes the game.
- [ ] **Step 4: Verify.**
  - The newest Reloaded log shows `Steam game language is` (Steam OK), `Total Loader Initialization Time`, and no `Failed to initialise steam api`.
  - `P5ScriptHook.log` shows `DllMain attach end` and the three `hook placed` lines.
  - The user reports whether the menu opened. If not, debug through superpowers:systematic-debugging; do not guess.
- [ ] **Step 5:** Record the result in the progress log. The user then chooses whether to keep the mod installed or run `restore-test.ps1`.
