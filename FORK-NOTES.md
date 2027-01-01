# Fork notes

Results of builds and test runs in this fork, newest first. See CLAUDE.md, "Reporting back".

## 2027-01-01: baseline build, unchanged fork

- Commit: `416b0621` (`main`, equal to `origin/main`), built on branch `check/baseline`
- Command: `tools\bauen.ps1 -Konfiguration Release`, no extra switches
- Toolchain: Visual Studio Community 2022 17.14.47, MSVC 14.44.35207 (`v143`),
  Windows SDK 10.0 (no version pinned in the projects), perl from Git for Windows
- Result: **build failed**: Windows 10 SDK registered on a drive that no longer
  exists (machine problem, not upstream). 9 errors, all C1083 on SDK/CRT headers
  (`new.h`, `stdio.h`, `windows.h`), first in `QCUtils`. No artifacts built.
- Upstream findings: none matched (`befund-suchen.pl` on the failing locations).
- Test bench: not run.
- Admin rights / network: none used; network only `git fetch`/`push` to GitHub.
  Fixing the SDK needs admin rights; Tim will do it from the Tim account.
