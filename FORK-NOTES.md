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
- Unit tests: not run by bauen.ps1. It only runs an existing
  `Eudora71\Tests\Build\Debug\EudoraTests.exe`, and the Release build doesn't
  build it. Run separately, see "Unit tests" below.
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

### Unit tests (EudoraTests.exe)

- Built the way `Eudora71\Tests\RunTests.cmd` does it, but with the Community
  MSBuild path, from PowerShell:
  `MSBuild.exe Eudora71\Tests\Tests.vcxproj /p:Configuration=Debug /p:Platform=Win32 /v:minimal /nologo`,
  then ran `Eudora71\Tests\Build\Debug\EudoraTests.exe`. No files changed.
- Build: exit code 0, 26.2 s, 0 errors, 6 warning lines (for example D9035,
  `Zc:forScope-` deprecated)
- Run: exit code 0, 2.9 s. `Ergebnis: 429 Tests, 429 bestanden, 0 fehlgeschlagen`.
  No failing tests.
- Total 29.1 s. Working tree still clean afterwards: the outputs in
  `Eudora71/Tests/Build/` and `generated/` are git-ignored.

### Finding for a later upstream PR: RunTests.cmd hard-codes VS Professional

`Eudora71/Tests/RunTests.cmd` sets
`MSBUILD=C:\Program Files\Microsoft Visual Studio\2022\Professional\MSBuild\Current\Bin\MSBuild.exe`.
`tools/pruefe-testbau.pl` reads its MSBuild path from that same line. With
any other edition (here: Community):

- `RunTests.cmd` fails.
- `pruefe-testbau.pl` skips with "MSBuild nicht gefunden" and exits 0.
- `pruefe-tests-gruen.pl` then reports EudoraTests.exe missing, and says
  MSBuild is probably not installed. That message is wrong here.

The unit tests are silently not run. `tools/bauen.ps1` finds MSBuild through
vswhere; the test scripts should do the same. No upstream finding covers this
(`befund-suchen.pl` on `RunTests.cmd`, `Tests.vcxproj`, `pruefe-testbau.pl`).
Not fixed yet.

- Test bench: not run.
- Admin rights / network: this account used none. Network use was only
  `git fetch`/`push` to GitHub. The SDK fix needed admin rights; Tim did it.
