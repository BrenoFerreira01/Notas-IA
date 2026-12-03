# ZMenu P5R 1.04 private port — design

## Intent
Port the supplied ZMenu P5R v24.01.03.2 to the user's installed Steam build of Persona 5 Royal 1.04, keeping the original behavior and feature set as the target. The output is a private local build in a separate folder for review and manual installation.

## What exists
- The supplied ZIP is `ZMenuP5R_v24.01.03.2.zip`, SHA-256 `4CE15B7D5CC99369FA8A38BE4F2C724A9323857543F94879D84F2124D81A2492`.
- The ZIP's `ZMenuP5R.asi` has SHA-256 `85BFB94FD262F8616F1492B8A09E1F52D2680002653B62531C2C5E6E105EFB9F`; the installed `ZMenuP5R.asi` has the same hash.
- The game folder contains `P5R (1.03).exe` (file version 1.0.3.0, SHA-256 `A2BBE694284AA68A9900886965FA13B88F48FD4CE5950B37E1C0A68F967AFF6C`) and `P5R.exe` (file version 1.0.4.0, SHA-256 `5D9E18C383700302D029C947DDF8C811BA6AFA47E60EC1AFA0554D452BDC0CBF`).
- The ZIP contains no mod source or license. Its README requires P5ScriptHook. The ASI imports P5ScriptHook APIs, Direct3D 11, and Windows APIs; it also includes configuration, sound assets, a Twitch companion DLL, and an optional VR build.
- The P5ScriptHook public README says it supports the initial Steam release. The ZMenu author page lists broad trainer, randomizer, script, camera, Twitch, and VR features and claims Steam support. These statements need binary-level confirmation for 1.04.

## Approaches considered
1. **Private faithful port (selected):** use the supplied ASI and 1.03 game image as the behavior reference, compare 1.03 with 1.04, then build a separate 1.04-compatible plugin package. Keep the output private because no redistribution license was found.
2. **New smaller menu:** implement a subset for 1.04. This would not preserve the requested mod and is out of scope.

## Goals
- Identify how the original plugin initializes, draws its menu, reads configuration, invokes ScriptHook, and reaches game state.
- Map every documented/configured subsystem to the original code and the 1.04 target, including optional Twitch and VR components where the supplied package includes them.
- Make target-version handling explicit and fail safely if the executable is not a verified 1.04 build.
- Produce the port in `D:\BRENO\Downloads\mods pra jogos\P5R\ZMenuP5R-1.04-port`, with a short install/removal note and a compatibility report.
- Keep the original ZIP, both game executables, and the current game installation unchanged.

## Non-goals
- Do not replace, patch, or redistribute `P5R.exe` or other game files.
- Do not publish the port or redistribute the original author's binaries/assets.
- Do not silently remove features or change game behavior. Any feature that cannot be reconstructed must be called out explicitly rather than claimed complete.

## Technical direction
- Use the provided 1.03 executable as the old-build reference and the local 1.04 executable as the target; preserve their exact hashes in the work log.
- Use the existing local Ghidra 12.1.4 installation for static native analysis. The REA MCP process does not currently see `GHIDRA_INSTALL_DIR`, so use its headless entry point unless the REA provider can be enabled without changing user-wide app configuration.
- Treat the ZIP's files as the sole ZMenu source of truth. Use the original binary, config, public feature list, and the included header/library to recover observable behavior; do not use a later rewrite as the specification.
- Investigate P5ScriptHook compatibility as part of the port. Keep the current dependency API if it works on 1.04; otherwise document and implement only the compatibility change required by ZMenu.
- Prefer build-time patterns/version checks over unchecked 1.03 absolute addresses. Any address or signature must be tied to concrete 1.03/1.04 evidence.
- Keep the final build in the separate port folder. For the user-approved runtime check only, temporarily stage it under the ASI filename the loader expects, preserve the current file, and restore it after the launch.

## Completion evidence
- A build artifact is produced separately from the active installation.
- Static analysis records the original entry points, feature groups, game references, and 1.03-to-1.04 mappings, with unresolved items listed.
- Inspect the new artifact's PE architecture, imports, and target-version guard. Run the user-approved temporary 1.04 launch check, observe menu loading and navigation, restore the original ASI, and verify its hash.
- The user's original ZIP and installed ASI hashes remain unchanged.
- Keep the in-game check to menu initialization and reversible in-memory behavior. Do not change saves or persistent game settings; if a feature check would write progress, defer it and record the limitation.

## Known risks and open facts
- There is no source tree or license in the supplied ZIP; the private-only constraint remains until the rights holder grants broader permission.
- The installed P5ScriptHook has no file version resource. Its exact source/release correspondence is not yet established.
- The current REA session cannot run deep native analysis because its provider sees no `GHIDRA_INSTALL_DIR`, although Ghidra is installed locally. Headless analysis is the fallback.
- Full feature parity is not established until every feature group is traced. The large binary may contain code paths that cannot be safely reconstructed from static evidence alone.




