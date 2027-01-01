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

### Test bench (D2): aborted during setup, no case ran

- Go-ahead from Tim for one run. Checked first: `Eudora71\Bin\Release\Eudora.exe`
  is the build above (same SHA-256). The 5 ports were free, no Eudora was
  running and `HKCU\Software\Qualcomm` didn't exist.
- Started 2027-01-01 10:25:40 with
  `powershell -NoProfile -ExecutionPolicy Bypass -File tools\pruefstand-starten.ps1 -Wurzel C:\dev\pst -Ja`
  (own build is the default, no `-ZusatzDlls`)
- Result: exit code 2 after 2 s, in setup:
  `ABBRUCH: im Release v7.2.2.139 liegt kein Eudora72-*-release.zip`.
  No Eudora was started. 0 cases ran, so there are no pass, fail or skip
  counts.
- Cause: `tools/pruefstand-einrichten.ps1` needs a base package. With no
  `Releases\Eudora72-7.2.*-release.zip` in the clone, it downloads the latest
  upstream release and takes only an asset named `Eudora72-*-release.zip`.
  The latest release, v7.2.2.139 (2026-12-29), has only
  `Eudora72-7.2.2.139_20261229c.zip`. v7.2.2.138, .136 and .133 still have a
  `-release.zip`. This is an upstream problem, not this machine: since
  v7.2.2.139 the bench doesn't start from a fresh clone or fork without
  `-Grundlage`. No upstream finding covers it (`befund-suchen.pl` on
  `pruefstand-einrichten.ps1`, `pruefstand-starten.ps1`: only E-151 and
  E-244, both unrelated). Candidate for an upstream issue or PR.
- Afterwards: no Eudora or test-server process left, ports free,
  `HKCU\Software\Qualcomm` still absent, working tree clean.
  `C:\dev\pst` was created and is empty.
- Network: GitHub API only (release lookup by the bench, and by me to list
  the release assets).
- Admin rights / network (whole entry): this account used none. Network use was only
  `git fetch`/`push` to GitHub. The SDK fix needed admin rights; Tim did it.
