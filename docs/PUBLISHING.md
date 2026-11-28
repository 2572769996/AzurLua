# Publishing independent repositories

Upload each prepared source directory to a separate GitHub repository. The preparation tools never upload or push.

| Repository | Release tag | Contents |
|---|---|---|
| AzurLua | v0.2.18 | Loader, EXE manager, proxy, installer and usage documentation; no mods |
| AzurLua-TrialParty | v0.3.4 | Only trial.party |
| AzurLua-FirstPerson | v0.1.0 | Only camera.firstperson; default F7 |
| AzurLua-NoFade | v0.1.1 | Only camera.nofade |
| AzurLua-Wardrobe | v0.1.2 | Only wardrobe.local |
| AzurLua-UID | v0.2.1 | Only uid.display |
| AzurLua-Vehicles | v0.1.0 | Only vehicle.local; needs manager 0.2.18+ |
| AzurLua-Jenga | v0.1.0 | Only puzzle.jenga; manual mouse placement |

Each repository has its own MIT license with author horizon8964, README, tests and source archive. Each mod repository has its own ZIP and release notes. Upload only the matching files from its release-assets folder to that repository's GitHub Release. Do not attach mods to the AzurLua release.

The loader release description is `docs/RELEASE-NOTES-0.2.18.md`; mod descriptions are their own `RELEASE-NOTES.md`. Link the repositories after their actual URLs are known.

Build AzurLua with `build.ps1` and package with `tools/package-release.ps1`. Its payload explicitly excludes mods. `tools/prepare-github.py --mods-root <directory-containing-module-ID-folders>` prepares separate repositories from a development checkout. A mod repository stores only its own source under `mod/`, tests under `tests/`, and packages with `python tools/package.py --output <new-directory>`.

Before publishing, review the matching TEST-REPORT.json and SHA256SUMS.txt. Test the exact loader installer and independently import each desired mod ZIP. Existing release files are protected from accidental overwrite; use fresh output directories for revised candidates. Personal runtime files are excluded by the preparation whitelist and `.gitignore`.
