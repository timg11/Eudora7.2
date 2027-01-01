# Fork notes

Results of builds and test runs in this fork, newest first. See CLAUDE.md, "Reporting back".

## 2027-01-01: baseline build, unchanged fork

- Source built: `416b0621` (`main`, equal to `origin/main`). The branch
  `check/baseline` adds only this file.
- Command: `tools\bauen.ps1 -Konfiguration Release`, no extra switches
- Toolchain: Visual Studio Community 2022 17.14.47, MSVC 14.44.35207 (`v143`),
  Windows SDK 10.0.26100 (no version pinned in the projects, so the newest
  installed is used), perl from Git for Windows
  (`C:\Program Files\Git\usr\bin\perl.exe`)

### First attempt: failed

Build failed: Windows 10 SDK registered on a drive that no longer exists
(machine problem, not upstream). 9 errors, all C1083 on SDK/CRT headers
(`new.h`, `stdio.h`, `windows.h`), first in `QCUtils`. No artifacts built.
No upstream finding matched (`befund-suchen.pl` on the failing locations).
Tim reinstalled the SDK (10.0.26100) from the Tim account.

### Second attempt: succeeded

- Duration 00:04:07 (bauen.ps1), exit code 0, `ERGEBNIS: ERFOLG`
- The four bauen.ps1 checks:
  - a) MSBuild return value 0
  - b) error log: no unknown errors (0 new, 0 known OT501); no second pass needed
  - c) timestamps: all 9 artifacts `neu` (newer than the pre-build marker)
  - d) version resource: Eudora.exe 7.2.2.139 = Version.h 7.2.2.139
  - also: 34 PE files, all x86; none imports a debug runtime
- Compiler warnings: 6559 (`bauen-Release.log.warnungen`)
- Unit tests: **not run**. bauen.ps1 only runs an existing
  `Eudora71\Tests\Build\Debug\EudoraTests.exe`, and it isn't built. This is
  not a green result.
- `Eudora71\Bin\Release\Eudora.exe`: product version 7.2.2.139, 3,087,872
  bytes, SHA-256
  `74E219DD86A15F4C6C6F096297D2C1CBBC3401086AC758F473316327CAE07871`
- Side effect: the build rewrote 8 tracked MIDL outputs in `Eudora71/Eudora/`
  (`EudoraExe.h/.tlb/_i.c/_p.c`, `GoogleDesktopSearchAPI.h/_i.c/_p.c`,
  `dlldata.c`). The line endings changed from LF to CRLF, and the MIDL timestamp
  line now shows a different time zone. Nothing else changed. This is known
  upstream (E-248, X-6 side finding, not fixed; upstream resets the files by
  hand). Until they are reset, the next bauen.ps1 run refuses to build. They
  are not committed.

- Test bench: not run.
- Admin rights / network: this account used none. Network use was only
  `git fetch`/`push` to GitHub. The SDK fix needed admin rights; Tim did it.
