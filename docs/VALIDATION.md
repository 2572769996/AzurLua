# Validation and limits

Version 0.2.13 · horizon8964 · 2026-11-27

The Windows x64 native runtime has loaded through the XInput bootstrap and executed isolated Lua modules on the Unity main thread. Module dependency order, failure isolation, start/stop/reload receipts and shared status-file replacement have regression coverage.

The native readiness gate checks world, player unit, player data and controlled entity before accessing game Lua. This corrected a startup failure with enabled mods; the user confirmed cold entry into the open world with the four pre-existing optional mods enabled. The new first-person module follows the same readiness contract and has separate cold-start regression coverage.

The first-person camera was tested interactively. Initial neck offset, movement follow and hollow-body view defects were corrected with head/neck anchoring, horizontal-only forward offset and render-stage position correction. Separate head/hair renderers and head-weighted attachments in mixed clothing use reversible render changes. The original skeleton and collision are preserved. The user confirmed the revised result. Other characters and unusual animation/cinematic paths remain to be tested individually.

Three-slot local replacement, switching, skills, damage, hotkey restoration, continued control after enemy defeat, the two documented outfits, close-angle visibility, and UID/name photo-display changes have received user testing in prior sessions. Automated tests cover ownership restoration, external writers, missing party slots, loadouts, configurable keys, render callbacks and UI configuration.

This release changes installation to a loader-only payload. Fresh installation must produce an empty mod directory, no module defaults and an empty enabled map. Upgrade tests preserve existing modules and preferences. Release validation includes exact installer payload hashes, standalone EXE extraction, Windows PowerShell 5.1 installation, rollback, hash-checked uninstall and independent mod import in the disabled state. The accompanying TEST-REPORT.json records final artifact checks.

Only the Chinese game client has been verified. Selecting an international EXE successfully does not establish runtime/API compatibility. Local character levels and equipment do not establish which values the server uses for final damage calculation. No game resources or personal runtime logs/configuration are included in the release or public source archive.
