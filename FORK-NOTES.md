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

### Test bench (D2)

#### Run 1: aborted during setup, no case ran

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

#### Run 2: 111 cases, 91 passed, 20 failed, 3 skipped

- Base: **`Eudora72-7.2.2.138-release.zip`** (upstream release v7.2.2.138,
  9,182,735 bytes, SHA-256
  `1683b5bca9be836f240dc19deafd359c903ca37afad52293a7037c477616d868`,
  downloaded to `C:\dev\pst-base\`). Our own **7.2.2.139** build was copied
  over it (Eudora shows `7.2.2.139+a247ad3b`, the build above, same SHA-256).
- Pre-checks as in run 1, all passed. Tim disconnected VNC, then a 3-minute
  wait.
- Started 2027-01-01 11:25:41 with
  `tools\pruefstand-starten.ps1 -Wurzel C:\dev\pst -Grundlage C:\dev\pst-base\Eudora72-7.2.2.138-release.zip -Ja`
- Duration: 62 min 37 s (upstream's last full run: 91 min). 67 Eudora
  starts, exit code 20.
- `Ergebnis: 111 Faelle, 91 bestanden, 20 fehlgeschlagen`. Skipped 3
  (E-166a, E-166b, E-222w: need MFC71.DLL/msvcp71.dll, no `-ZusatzDlls`, as
  expected). No crash events (Application log, ID 1000) under `C:\dev\pst`.

Failed cases. The bench keeps only the last lines of each measurement, so
the reasons are what those lines show:

| Case | What the bench saw |
|---|---|
| E-113p | expected log line `Datei=985x378 gemalt=718x276` missing (image not painted at the expected size) |
| E-193p | search measured nothing: `index-falsch=0/0 … mails=` (expected 11 results, 9 mails) |
| E-193w | no `E193 WEICHE` result line |
| E-193fs, E-193f, E-193fd | no result line; Eudora closed after about 12 s of the 1500 s allowed |
| E-169p, E-169b, E-169h | print preview: no result line |
| E-169r, E-169s, E-242r | `E169 ABBRUCH`: the measuring script caught an exception (message not kept) |
| E-242p | no header/footer line during the preview |
| E-97, E-100 | Save As dialog: no result line |
| E-13p | download progress not visible (`sichtbar=0 zwischenstaende=0`); Eudora didn't close and was killed after 30 s |
| E-122p | `nachrichten=0 … lebt=0`: no messages, Eudora not alive when measured |
| E-239p | `E239 URTEIL ungueltig` (invalid verdict); Eudora was killed after 30 s |
| E-216p, E-216l | About dialog laid out as expected, but `lebt=0` at the end |

Classification:

- **Not a known bench issue.** `befund-suchen.pl` on each measuring script
  (`messen-bild`, `-e193`, `-e193f`, `-e169`, `-e97`, `-e13`, `-e122`,
  `-e239-exit-close`, `-about`) finds only the original bug each case guards
  (E-116, E-193, E-169/E-240/E-242, E-97/E-100, E-13/E-243, E-122, E-239,
  E-216). None describes a bench failure like this.
- **All 20 were green upstream.** `Intern/pruefstand-buch.tsv` records them
  on builds 7.2.2.136 and 7.2.2.138 in `C:\Temp`. Upstream has no recorded
  bench run on 7.2.2.139, so a regression in .139 can't be ruled out yet.
- Timing: apart from E-113p (11:30), the failures fell in one block, 11:54
  to 12:10. The failing cases are the visual and dialog ones (search window,
  print preview, Save As dialog, progress display, About dialog).
- *Withdrawn:* an earlier version of this entry suggested a locked or dark
  screen as the cause. That's wrong. Tim saw the screen on and unlocked, with
  Eudora running, at 12:00, in the middle of the failing block. Run 3 below
  also reproduces the failures with the screen on.

After the run:

- No Eudora, perl or test-server process left; ports free.
- **Registry not fully restored.** Before the run `HKCU\Software\Qualcomm`
  didn't exist. Afterwards `CommandLine` is gone, but these remain:
  - a key per work folder under `HKCU\Software\Qualcomm\Eudora\C:\dev\pst\…`
    (with `Mailverzeichnis`);
  - `LaunchManager` with `PathCount`=135, 135 `Path#n` entries (all under
    `C:\dev\pst`) and `DLLPath`=`C:\dev\pst\E118\EuShlExt.dll`.

  These leftovers came from running with `-Wurzel` outside `<drive>:\Temp`.
  Run 3, with the default folder under `C:\Temp`, removed nearly everything
  (see below). In `tools/pruefstand-sperre.ps1`:
  - The per-folder keys: `Reg-Unterschluessel` lists them only under the
    hard-coded `…\Eudora\C:\Temp`, so keys for any other work folder stay.
    This explains that part.
  - `LaunchManager`: `Ist-Pruefstandswert` does **not** check for Temp paths
    in the current code. Since 06.11.2026 it accepts a value if it points
    into a folder carrying the marker `.eudora72-pruefstand` (checking up to
    6 levels up) or into the scratchpad. Before that date it was "any path
    under X:\Temp". The `C:\dev\pst` folders carried the marker, so why these
    values weren't reset in run 2 is not explained by the code as read.
  - Upstream issue, candidate for a PR. The whole key was deleted on Tim's
    instruction before run 3 (all of it was bench leftovers).
- `pruefstand-sperre.ps1` also keeps its lock and saved-state files in
  `C:\Temp` (`Eudora72-Pruefstand.lock`, `.reg.xml`) whatever `-Wurzel` says.
  Both were removed again after the run.
- Working tree: the bench appended 67 rows to the tracked
  `tools/TESTLAEUFE.md`. Saved to `C:\dev\pst\TESTLAEUFE-diff-2027-01-01.txt`,
  then restored with `git restore`. MIDL files untouched. Tree clean.
- Network: GitHub only (the 7.2.2.138 ZIP download and release lookups).

#### Run 3: only the 10 failing groups, default work folder: 19 of 20 fail again

- Go-ahead from Tim. Tim stayed connected over VNC and didn't touch
  anything; the screen was on. No waiting period.
- Before: `HKCU\Software\Qualcomm` deleted (`reg delete … /f`) and confirmed
  gone. Pre-checks as before, all passed (tree clean, Eudora.exe and base ZIP
  SHA-256 unchanged, ports free, no Eudora or perl running).
- Command, once per group, one after another (`-Nur` takes one prefix;
  `pruefstand-lauf.ps1` uses `StartsWith`):
  `tools\pruefstand-starten.ps1 -Grundlage C:\dev\pst-base\Eudora72-7.2.2.138-release.zip -Nur <group> -Ja`.
  Default work folder `C:\Temp\Eudora72-Pruefstand`, same base (7.2.2.138)
  and own 7.2.2.139 build.
- Each `-Nur` run still sets up all 50 folders, because the starter doesn't
  pass `-Nur` to setup. So each group's folders are replaced by the next run.
- 12:59:29 to 13:13:55, 14 min 26 s in all, including a 35 s pause after
  group 4. My sequencing script wrongly took exit code 2 ("2 cases failed")
  for a setup abort and stopped after E-242; the remaining 6 groups were
  then run the same way.

| Group | Run 3 | Run 2 |
|---|---|---|
| E-113 (3 cases) | E-113p FAIL (same log line missing); E-113b, E-113b2 ok | same |
| E-193 (5) | all 5 FAIL, same as run 2 (E-193p again measured `0/0 … mails=`) | 5 FAIL |
| E-169 (5) | all 5 FAIL (p/b/h no result line; r/s `E169 ABBRUCH`) | 5 FAIL |
| E-242 (2) | both FAIL (p no line; r `E169 ABBRUCH`) | 2 FAIL |
| E-97 (1) | FAIL, no result line | FAIL |
| E-100 (1) | **ok** (`E100 ERGEBNIS dialog=1 lebt=1 ini=ok`) | FAIL |
| E-13 (11) | E-13p FAIL (`sichtbar=0 zwischenstaende=0 vollstaendig=0`); the other 10 ok | E-13p FAIL; the 10 others ok |
| E-122 (1) | FAIL, same values (`nachrichten=0 … lebt=0`) | FAIL |
| E-239 (1) | FAIL, `E239 URTEIL ungueltig` | FAIL |
| E-216 (2) | both FAIL: layout values all as expected, `lebt=0` | 2 FAIL |

The `E-13` prefix also matches E-131a/b/c, E-133p/q/r, E-137a/b/c and
E-139p. All passed in both runs.

What was observed (no cause claimed):

- The failures reproduce with the screen on and unlocked, in the default
  `C:\Temp` folder. So neither the lock screen nor `-Wurzel C:\dev\pst`
  explains them.
- E-100 passed alone but failed in run 2, where it ran in the same folder
  after E-97.
- No Windows crash events (Application log 1000/1001/1002) during run 3.
- For E-216, the last group, the folders were still there to inspect. No
  exception log, and Eudora's own `eudora.log` ends with a normal shutdown
  (`OnClose`, `ExitInstance`, `Logging shutdown`). In `messen-about.ps1`,
  `lebt=0` means that after Close was clicked in the About dialog, Eudora's
  process or main window was gone, or another window was open. Which of
  these wasn't determined.
- Evidence for the other groups is gone, because each `-Nur` run replaces
  the folders. The bench keeps only the last lines of each measurement.
- Machine differences seen, none linked to a failure: this machine runs
  en-US (system locale en-US, ANSI 1252, OEM 437, US keyboard). Upstream's
  green results come from a German setup. No German Windows UI strings were
  found in the failing measuring scripts. A default printer is installed.
- Still open: whether this is a 7.2.2.139 regression, the older .138 base,
  or something else on this machine. A next step would be to run one
  measuring script by hand and keep its full output (for example
  `messen-e193.ps1`, which fails within seconds).

After run 3:

- No Eudora, perl or test-server process left; ports free; the lock and
  saved-state files in `C:\Temp` are gone again.
- `HKCU\Software\Qualcomm` is **not** back to absent. The per-folder keys
  and the `LaunchManager` paths and `DLLPath` were removed. What's left is
  empty keys (`Eudora`, `Eudora\C:`, `Eudora\C:\Temp`) and
  `Eudora\LaunchManager` with only `PathCount`=0. Left in place for Tim.
- Working tree: the bench appended 17 rows to `tools/TESTLAEUFE.md`. Saved
  to `C:\dev\pst\TESTLAEUFE-diff-2027-01-01-run3.txt`, then restored with
  `git restore`. MIDL files untouched. Tree clean.
- The work folder `C:\Temp\Eudora72-Pruefstand` (the bench's own, marked
  folders) is left in place.

#### Run 4: junk dialog from system-wide MFC71/msvcp71

Tim's diagnosis:

- This machine has `MFC71.DLL` and `msvcp71.dll` (7.10.3077, 2003) in
  `C:\Windows\SysWOW64`, so the junk plugins load in every bench folder.
- Upstream's bench assumes these DLLs are absent unless `-ZusatzDlls` is
  given (E-166, S-3c, comment in `tools/pruefstand-einrichten.ps1`).
- During run 3 Tim saw the dialog IDD_USE_JUNK_MAILBOX ("Automatically put
  junk mail in the Junk mailbox?") on screen, and a "tasks running, quit
  anyway?" dialog (IDS_TASK_WARN_CLOSE).

What I confirmed:

- Both DLLs present: `C:\Windows\SysWOW64\MFC71.DLL` and `msvcp71.dll`, file
  version 7.10.3077.0.
- Every bench folder carries `SpamWatch.dll`, `SpamHeaders.dll`,
  `SMIME.dll` and `EudoraUnicodeFix.dll` in its plugin folder.
- The junk plugins load: `EABOUT\Mailverzeichnis\eudora.log` from run 3,
  line 52: `Dialog: "At least one junk mail identification tool is
  installed, and ready to filter junk."`, then line 54:
  `Dialog: "Dismissed with 2"`. `EABOUT-lang-log` shows the same. The E193
  folder of run 3 had already been replaced by later setups, so it had no
  log.

Test, changing one thing only:

1. Set up all folders as usual: `tools\pruefstand-einrichten.ps1 -Wurzel
   C:\Temp\Eudora72-Pruefstand -Erneuern -Grundlage
   C:\dev\pst-base\Eudora72-7.2.2.138-release.zip`, own build, exit code 0.
2. In `E193` and `E193f` only, in `Mailverzeichnis\Eudora.ini`, `[Settings]`:
   `AskedAboutJunk=4` became `AskedAboutJunk=6`, and `UseJunkMailbox=0` was
   added on the next line. The key was already present with value 4, not
   absent.
   - Byte-safe: CP1252, CRLF throughout (348 then 349 CRLF, 0 LF-only), the
     one byte >127 unchanged, +18 bytes.
   - The measuring scripts' prepare step rewrites only its own keys, so the
     edit survived. Checked after the run.
3. Ran the cases without setup: `tools\pruefstand-lauf.ps1 -Nur E-193
   -Wurzel C:\Temp\Eudora72-Pruefstand -OhneBuch`, with a go-ahead sentence
   naming today's date. The runner doesn't rebuild folders; it only deletes
   each `eudora.log` first.

Result:

- E-193: 5 cases, **0 passed, 5 failed**. Same as runs 2 and 3, with the
  same values (E-193p `index-falsch=0/0 … mails=`). 27 s, 2 Eudora starts.
- The junk dialog no longer appears. Neither `eudora.log` (E193, E193f)
  contains a `Dialog:` line.
- No mail was fetched. `In.mbx` stayed at 0 bytes, and the log has no POP
  connection. So E-193 fails before its search: the mail check either never
  started or never reached the POP test server on 11110. Not determined.
- Dialogs on screen: according to Eudora's logs, none was shown during this
  run. I couldn't see the screen myself.
- As agreed, I stopped after E-193; the other 9 groups were not run.
- The E193 and E193f folders still have the edited INI.

After run 4:

- No Eudora, perl or test-server process left. Ports free. The lock and
  saved-state files in `C:\Temp` are absent.
- The empty leftover keys under `HKCU\Software\Qualcomm` (no value except
  `LaunchManager\PathCount`=0) were deleted. The key is absent again.
- The bench added 2 rows to `tools/TESTLAEUFE.md`. Saved to
  `C:\dev\pst\TESTLAEUFE-diff-2027-01-01-run4.txt`, then restored with
  `git restore`. MIDL files untouched. Tree clean.

#### Run 5: E-193 with the edited INI, screen observed: 5 of 5 passed

- Go-ahead from Tim for one short E-193 run with the edited INI only. Tim
  stayed connected and didn't touch anything.
- The folders were **not** set up again: the setup from run 4 was reused, and
  E193 and E193f still had run 4's INI edit (`AskedAboutJunk=6`,
  `UseJunkMailbox=0`).
- Pre-checks passed: tree clean, Eudora.exe SHA-256 unchanged, ports free, no
  Eudora or perl running, `HKCU\Software\Qualcomm` absent.
- Account in `E193` and `E193f` `Eudora.ini`: `PopServer=127.0.0.1`,
  `POPPort=11110`, `SSLReceiveUse=0`, `LoginName=e125`,
  `SMTPServer=127.0.0.1` (no SMTP port set; E-193 doesn't send). This
  matches the POP test server that `messen-e193.ps1` / `messen-e193f.ps1`
  start on 127.0.0.1:11110.
- POP test server output: not kept.
  - The scripts start `perl tools\anhang-pruefdaten.pl --pop --nur-eml --eml …`
    with `Start-Process -WindowStyle Hidden` and no redirection, so its
    console output is lost.
  - The server has a `--protokoll <file>` option that logs each connection
    and command, but the E-193 scripts don't pass it. Adding it would have
    meant editing a tracked file, so instead port 11110 was watched from
    outside every 250 ms.
- Observers, both outside the repo in `C:\dev\pst`:
  - `schau.ps1` every 2 s: full-screen PNG plus a listing of the visible
    top-level windows of Eudora processes under `C:\dev` or
    `C:\Temp\Eudora72-Pruefstand`, with dialog control texts. Read-only: no
    clicks, keys or close messages.
  - the port watcher;
  - timestamps on the runner's output.
  - Wrapper: `C:\dev\pst\lauf5.ps1`. Results in `C:\dev\pst\lauf5\`.
    626 shots (115 MB) in `C:\dev\pst\shots\`, not committed.
- Command: `tools\pruefstand-lauf.ps1 -Nur E-193 -Wurzel
  C:\Temp\Eudora72-Pruefstand -OhneBuch`, no setup.

Result:

- `Ergebnis: 5 Faelle, 5 bestanden, 0 fehlgeschlagen`, 21 min 54 s (13:49:24
  to 14:11:18), 2 Eudora starts. The first pass of E-193 on this machine.
  - E193 (E-193p, E-193w): Eudora started 13:49:29; both ok at 13:53:46,
    with `index-falsch=0/11 … mails=9 lebt=1` as expected.
  - E193f (E-193fs, E-193f, E-193fd): started 13:53:50, all three ok at
    14:11:18. The bench allows 1500 s here.
- The run took about 22 minutes, not the approved 1 minute. In runs 2–4
  these cases failed within seconds. When I noticed the overrun I asked Tim
  whether to stop; the run finished before he answered.
- POP server connections: one per folder. The watcher saw
  `127.0.0.1:11110 Listen` from 13:49:27 (pid 615984) and a closed
  connection (`TimeWait`, client port 35146) at 13:49:33. For E193f: Listen
  from 13:53:49 (pid 177588), closed connection (client port 35245) at
  13:53:55. The screenshot at 13:50:01 shows the 9 test mails in the In
  mailbox (`9/3K/0K`).
- Windows and dialogs seen (Eudora processes only):

| Time | Case(s) running | Window | Text / buttons |
|---|---|---|---|
| 13:49:32–13:53:43 | E-193p, E-193w | main window `Eudora [Eudora 7.2.2.139+a247ad3b 2027-01-01 09:20 - E193]` | no dialog |
| 13:53:53–14:11:12 | E-193fs, E-193f, E-193fd | main window `… - E193f]` | |
| 13:54:08–14:11:12 | same | `#32770` `Find` (Edit → Find) | `Fi&nd what:` with `führung`, then `Kolibri`, then `Zebrafink`; `Match &whole word only`, `Match &case`, `&Find Next`, `Cancel` |
| 14:01:53–14:10:49 | same | `#32770` `Eudora` message box, 412×242 | `"Zebrafink" not found.` (18 shots), `"führung" not found.` (2 shots); `&OK`. Closed by the bench |

  Also present throughout: hidden helper windows (`Internet Explorer_Hidden`,
  tooltips). **No junk dialog and no "tasks running" dialog appeared.** The
  three E-193f cases run in one Eudora session, so shots can't be matched to
  a single one of them.

Observed, not explained:

- Run 4 and run 5 used the same folders, the same INI edit and the same
  runner command. Run 4 failed in 27 s with no POP connection and
  `In.mbx` 0 bytes. Run 5 fetched the mail and passed.
- Differences between the two runs:
  - run 5 reused run 4's folders instead of a fresh setup; the measuring
    scripts' prepare step clears the mailboxes, spool and `Filters.pce`
    either way;
  - in run 5 the observers were running.
- Which of these (if any) matters isn't determined. So run 5 doesn't
  confirm that the junk dialog caused the earlier failures.

After run 5:

- No Eudora, perl or runner process left; ports free; the lock and
  saved-state files in `C:\Temp` absent.
- Registry not fully restored again. `LaunchManager` still had
  `PathCount`=3, `DLLPath`=`C:\Temp\Eudora72-Pruefstand\E193f\EuShlExt.dll`
  and `Path#1`–`#3` (all into `E193f\Mailverzeichnis`), plus the empty keys
  `Eudora\C:\Temp`. All path values pointed into the bench folder. Saved to
  `C:\dev\pst\lauf5\qualcomm-nach-lauf5.txt`, then the whole
  `HKCU\Software\Qualcomm` key was deleted. Absent again.
- The bench added 2 rows to `tools/TESTLAEUFE.md`. Saved to
  `C:\dev\pst\TESTLAEUFE-diff-2027-01-01-run5.txt`, then restored. MIDL files
  untouched. Tree clean.
- Nothing was fixed.

#### The update nag: likely difference between run 4 and run 5, and traffic beyond GitHub

Found by comparing E193/E193f `Eudora.ini` as set up before run 4 with
the files after run 5 (all sections). Apart from my junk edit and
housekeeping keys, the difference is the update nag:

- `NGLast2` (`IDS_INI_NAG_LAST_2`, update nag, `CNagManager.cpp:63/65`)
  comes from the bench template: 30.10.2026 in E193/E193f, between
  12.10. and 05.11.2026 across all folders. Every fresh setup copies it, so the
  nag is overdue (7-day schedule) on the first Eudora start in every fresh
  folder.
- When due and `Offline` is not set, `CUpdateNagTask::ShouldNag` starts a
  background thread that sends a plain-HTTP GET to `IDS_EUDORA_JUMP_URL`
  = `http://jump.eudora.com/jump.cgi` (`CUpdateNagTask.cpp:495–520`,
  `:85–107`) and saves the answer as `updateurl.htm` in the mail folder.
  A non-empty file makes `CreateNagWindow` open an "Update Eudora" window
  inside Eudora's main window. The page served today is titled "The
  Eudora™ Email Client Source Code - CHM". Upstream knows the window:
  **E-236** (open, proposal: switch the nag off or point it at the GitHub
  releases page). Upstream doesn't note that the template date makes it
  fire on every fresh setup.
- Run 4: `updateurl.htm` (117,716 bytes) written in E193 at 13:42:23 and
  in E193f at 13:42:35, `NGLast2` set to those times, new `NGUpdateCS`.
  Run 5 started with `NGLast2` from run 4, so no download, no window, and
  5 of 5 passed.
- Not proven: that this window is what broke E-193 in runs 2–4 (no
  screenshot exists from run 4), or that it caused the "tasks running"
  dialog. In run 2 it also appeared in many folders whose cases passed, so
  it doesn't break every case. Run 4's `eudora.log` is gone (run 5's
  runner deletes it before starting).
- Switch: `DontShowUpdates=1` (`IDS_INI_NO_UPDATE_NAG`) is the first check
  in `ShouldNag`; it stops both the download and the window.

**Network traffic beyond GitHub.** Eudora, started by the bench, contacted
`jump.eudora.com` over plain HTTP from this machine:

- Run 2 (folders under `C:\dev\pst`, still there): `updateurl.htm` in 44
  of 50 folders, 11:26–12:27; 42 of about 117 KB, 2 empty (EABOUT,
  EABOUT-lang-log).
- Run 3: each group started from a fresh setup, so the same is expected;
  the folders were replaced by run 4's setup, so this is inferred, not seen.
- Run 4: E193 and E193f, as above.
- Run 5: none.
- The request's query (`ACTION_UPDATE`, `guiutils.h:258`) carries
  platform, product, version, distributorID, mode, reg level and language,
  not the return address. Here that is bench test data only.
- I didn't foresee this; it was not my own network use, but it is outside
  the "GitHub and documentation" rule.

#### Run 6: fresh setup with junk and update-nag INI lines: 31 of 32 passed

Go-ahead from Tim: fresh setup, then three INI lines in the folders, then the
failing groups; up to 30 min for E-193 and 60 min for the rest. Tim stayed
connected and didn't touch anything.

Setup, both parts:

- `tools\pruefstand-einrichten.ps1 -Erneuern -Grundlage
  C:\dev\pst-base\Eudora72-7.2.2.138-release.zip`. 50 folders created; the
  same 3 cases as before not set up (E-166a/b, E-222w). Setup doesn't start
  Eudora.
- Then, before any Eudora start, in `[Settings]` of `Mailverzeichnis\Eudora.ini`:
  `AskedAboutJunk=6`, `UseJunkMailbox=0`, `DontShowUpdates=1`. Same method as
  the measuring scripts (replace the key, or insert it after `[Settings]`;
  CP1252, CRLF). Script `C:\dev\pst\ini-drei.ps1`, outside the repo;
  backups in `C:\dev\pst\lauf6\ini-backup-*`.
  - Part a: E193 and E193f only. Part b: a second fresh setup, then all 50
    folders.
  - Checked byte for byte against the backups: only these keys changed
    (+37 bytes, 2 CRLF lines). E166 and E222 already had `AskedAboutJunk=6`
    and `UseJunkMailbox=0` in the template, so they only got `DontShowUpdates=1`.
- Runner, once per group: `tools\pruefstand-lauf.ps1 -Nur <group> -Wurzel
  C:\Temp\Eudora72-Pruefstand -OhneBuch`, through the wrapper
  `C:\dev\pst\lauf6.ps1`. The wrapper also ran `schau.ps1` every 2 s, a
  watcher on the 5 bench ports every 250 ms, and a hard deadline. It copied
  each folder's `eudora.log` after each group. Output in `C:\dev\pst\lauf6\`;
  540 screenshots in `C:\dev\pst\shots\`, not committed.

Results:

| Group | Run 6 | Run 3 |
|---|---|---|
| E-193 (5) | **all 5 ok**, 21 min 57 s (16:14–16:36) | 5 FAIL |
| E-113 (3) | E-113p FAIL; E-113b, E-113b2 ok | same |
| E-169 (5) | **all 5 ok** | 5 FAIL |
| E-242 (2) | **both ok** | 2 FAIL |
| E-97 (1) | **ok** | FAIL |
| E-100 (1) | ok | ok |
| E-13 (11) | **all 11 ok**, including E-13p | E-13p FAIL |
| E-122 (1) | **ok** | FAIL |
| E-239 (1) | **ok** (`E239 URTEIL gruen`) | FAIL |
| E-216 (2) | **both ok** | 2 FAIL |

- In all: 32 cases, 31 passed, 1 failed (E-113p). Part b took 14 min 31 s
  (16:38:49–16:53:20); neither deadline was reached.
- E-113p: the case expects the log line `Datei=985x378 gemalt=718x276`. The
  log has `E-113 Deckel: seite=768 vorher=985x378 nachher=768x295` and
  `E-112 Metadatei: angegeben=0x0 Datei=985x378 gemalt=768x295`. So the
  banner was capped (the uncapped `gemalt=985x378` the case rejects didn't
  occur), but to a text width of 768 instead of 718. Eudora's main window
  was 1548x1018 on a 1920x1080 screen; the template was made on a
  2054x1273 screen. Observed, not explained; nothing fixed.
- No `updateurl.htm` in any folder after the run, and `NGLast2` unchanged
  everywhere (template values): the update nag didn't run, so **no request
  to `jump.eudora.com`** in run 6.
- POP server (E-193): one connection at 16:14:31 (client port 41439). The
  screenshot at 16:15:00 shows the 9 test mails in In (`9/3K/0K`).

Windows and dialogs seen (Eudora processes only):

- Part a, E193 (16:14–16:18): only the main window, no dialog. **The
  screenshots stop at 16:18:44, so E193f (16:18–16:36) was not observed.**
  My wrapper died when its write to its own log file clashed with my read
  of that file; its observers died with it. The runner is a separate
  process and finished normally. Fixed in the wrapper before part b, and in
  part b I didn't read files while they were being written.
- Part b: each dialog belongs to its case, and the bench answered each:
  - E-113 (EBILD): "Note", spell check not available (SSCE missing), with
    OK/Cancel/"Don't show this again". It appears again later in E-97 and
    E-139.
  - E-169/E-242: mail windows and three `Print Preview` windows.
  - E-97: "Save changes to No Recipient, No Subject?" (Yes/No/Cancel).
  - E-133: "Eudora 7.2" missing-folder question
    (`…\E133-gibt-es-nicht`), the About box, then the New Account Wizard
    (the folder has no account).
  - E-239: "Enter Password" (user `e239`, server 127.0.0.1), then "No New
    Mail".
  - E-216: the About boxes for EABOUT and EABOUT-lang-log.
- **No junk dialog, no "tasks running" dialog and no "Update Eudora" window
  anywhere.**

What this shows: with the update nag blocked (`DontShowUpdates=1`) and the
junk intro answered (`AskedAboutJunk=6`), every case that failed in runs 2–4
passes, except E-113p. Which of the two lines matters for which case was not
separated: both were set together, as agreed.

After run 6:

- No Eudora, perl or runner process left; bench ports free; lock and
  saved-state files in `C:\Temp` absent.
- Registry: after part a, the same `LaunchManager` leftovers as after run 5
  (`DLLPath` and `Path#1–3` into `E193f`). This time the runner said why:
  `Registry: FREMD, nicht angefasst: HKCU:\Software\Qualcomm\Eudora\LaunchManager
  (neu, mit fremden Werten)` ("foreign, not touched": the key is new and
  holds values it didn't write). After part b: `LaunchManager` with only
  `PathCount`=0, plus the empty keys `Eudora\C:\Temp`. Both times exported to
  `C:\dev\pst\lauf6\qualcomm-nach-lauf6a.reg` / `-6b.reg`, then
  `HKCU\Software\Qualcomm` deleted; absent again.
- `tools/TESTLAEUFE.md`: 2 rows (a) and 15 rows (b) added by the bench,
  saved to `C:\dev\pst\TESTLAEUFE-diff-2027-01-01-run6a.txt` / `-run6b.txt`,
  then restored. Tree clean.
- The bench folders still carry the three INI lines.
- Nothing in the repo was changed except this file.

#### Run 7: full bench, all fixes: 114 cases, 113 passed, 1 failed (E-113p)

Go-ahead from Tim for one full run of about 70 minutes. After my "ready,
disconnect now" message I waited 3 minutes; Tim could disconnect VNC.

Before the run:

- Pre-checks passed:
  - tree clean;
  - `Eudora.exe` SHA-256 `74E219DD…7871` and base ZIP `1683B5BC…616D868`
    unchanged;
  - ports free, no Eudora or perl running;
  - lock files absent, `HKCU\Software\Qualcomm` absent.
- Setup: `tools\pruefstand-einrichten.ps1 -Erneuern -Grundlage
  C:\dev\pst-base\Eudora72-7.2.2.138-release.zip -Bau
  C:\dev\Eudora7.2\Eudora71\Bin\Release -ZusatzDlls C:\Windows\SysWOW64`.
  - 50 folders created, **0 cases left unset** (runs 2–6: E-166a/b and
    E-222w unset).
  - `-ZusatzDlls` copies only `MFC71.DLL` and `msvcp71.dll` (7.10.3077.0),
    and only into `E166` and `E222` (`pruefstand-einrichten.ps1:128–131,
    184`).
- INI lines, before any Eudora start, same method as run 6 (script
  `C:\dev\pst\ini-drei.ps1`, backups in `C:\dev\pst\lauf7\ini-backup`):
  - 48 folders: `AskedAboutJunk=6`, `UseJunkMailbox=0`,
    `DontShowUpdates=1`.
  - `E166` and `E222`: only `DontShowUpdates=1`; their junk keys were left
    to the cases.
    - E-166a/b (`messen-e166-konto.ps1`): `-Vorbereiten` removes
      `AskedAboutJunk`/`UseJunkMailbox` so that the junk question comes.
      E-166a expects `reihenfolge=junk-no,konto-ok`; E-166b expects
      `AskedAboutJunk=6` afterwards.
    - E-222p/w (`messen-e222.ps1`, S/MIME) doesn't touch the junk keys. The
      template already has `AskedAboutJunk=6`, `UseJunkMailbox=0` there.
  - My script first wrote two wrong lines (`D=o`, `1=`) into E166 and E222:
    PowerShell unrolled the one-key list. I saw it in the script's own
    output, restored both files from the backup taken just before
    (hashes equal), fixed the script and redid the two folders.
  - Then all 50 INIs were checked byte for byte against the fresh-setup
    backups: only the intended lines changed, and no `D=`/`1=` line is left.
- Runner: `tools\pruefstand-lauf.ps1 -Wurzel C:\Temp\Eudora72-Pruefstand
  -OhneBuch`, no `-Nur`, no setup. Wrapper `C:\dev\pst\lauf7.ps1`:
  - `schau.ps1` every 5 s, and the port watcher on the 5 bench ports every
    250 ms;
  - each observer catches and logs its own errors and writes a heartbeat;
  - the main loop checks both observers every 10 s and logs and restarts a
    dead or silent one;
  - hard deadline 120 min.
  - Result: **0 observer errors, no restarts**. 1001 screenshots in
    `C:\dev\pst\shots\`, not committed. Output in `C:\dev\pst\lauf7\`.

Result:

- `Ergebnis: 114 Faelle, 113 bestanden, 1 fehlgeschlagen`, `Dauer: 85 min
  07 s fuer 114 Faelle, 68 Eudora-Starts` (17:12:58–18:38:15). The deadline
  wasn't reached.
- The only failure is **E-113p**, for the same reason as in run 6: the log
  has `gemalt=768x295` (banner capped to a text width of 768), and the case
  expects `gemalt=718x276`.

Compared with run 2:

| | Run 2 | Run 7 |
|---|---|---|
| Cases | 111 (3 not set up: E-166a/b, E-222w) | 114 |
| Passed | 91 | 113 |
| Failed | 20 | 1 (E-113p) |
| Duration | 62 min 37 s | 85 min 07 s (E-193f now measures for ~18 min instead of failing after 12 s) |

- All 19 other failures of run 2 pass: E-193 ×5, E-169 ×5, E-242 ×2, E-97,
  E-100, E-13p, E-122p, E-239p, E-216p/l.
- The 3 cases that were never set up before pass too: E-166a, E-166b,
  E-222w. E-222p also passed.

Dialogs seen (from the window listings; all belong to cases, and the bench
answered each):

- **Junk question** ("Automatically put junk mail in the Junk mailbox?")
  only once, 18:09:05–18:09:30, from `E166\Eudora.exe` during E-166a, which
  answers "No" as intended.
- Others:
  - "Warning!": empty Trash (E119K), trash unread messages (E188);
  - "New Mail!", "No New Mail", "Transfer to Out mailbox", "Send Queued
    Messages", "Save As";
  - "Find" and the "… not found." boxes (E-193f), "Print Preview"
    (E-169/E-242);
  - "New Account Wizard" and the missing-folder question "Eudora 7.2"
    (E-133);
  - the About boxes, and the spell-check "Note".
- No "Update Eudora" window and no "tasks running" dialog. No
  `updateurl.htm` in any folder and no `NGLast2` from today, so **no
  request to `jump.eudora.com`** in run 7.

After run 7:

- No Eudora, perl or runner process left; bench ports free; lock and
  saved-state files absent.
- Registry: the runner again reported `LaunchManager` as "FREMD, nicht
  angefasst". This time it held `PathCount`=147 (0x93), `DLLPath` into
  `E118` and 148 path values, all inside `C:\Temp\Eudora72-Pruefstand\`,
  plus the empty `Eudora\C:\Temp` keys. Exported to
  `C:\dev\pst\lauf7\qualcomm-nach-lauf7.reg`, then `HKCU\Software\Qualcomm`
  deleted; absent again.
- `tools/TESTLAEUFE.md`: 68 rows added by the bench, saved to
  `C:\dev\pst\TESTLAEUFE-diff-2027-01-01-run7.txt`, then restored. Tree
  clean.
- Nothing in the repo was changed except this file. The bench folders still
  carry the INI lines and the two DLLs in E166/E222.

- Admin rights / network (whole entry): this account used no admin rights.
  My own network use was GitHub only: `git fetch`/`push`, the release
  lookups and the 7.2.2.138 ZIP download. Eudora itself, started by the
  bench in runs 2–4, contacted `jump.eudora.com` (see the update nag
  above). The SDK fix needed admin rights; Tim did it.

#### Run 8: English UI check (2027-01-02): 5 of 5 pass

Build `fix/english-ui` `154294e7`: the E1 Release build from that branch,
`Eudora.exe` 7.2.2.139, SHA-256 `5B751293…D332`. Cases E-216p/l and
E-133p/q/r only. Go-ahead from Tim for about 5 minutes of screen time.

- Pre-checks passed: tree clean, base ZIP hash unchanged, ports free, no
  Eudora or perl running, `HKCU\Software\Qualcomm` absent.
- Setup was the same as run 7, but only for the three folders these cases
  use (`EABOUT`, `EABOUT-lang-log`, `E133`), one `-Nur` call each:
  `pruefstand-einrichten.ps1 -Erneuern -Grundlage …7.2.2.138-release.zip
  -Bau Eudora71\Bin\Release -ZusatzDlls C:\Windows\SysWOW64`. All three
  folders were created and hold the new `Eudora.exe`.
- INI: `AskedAboutJunk=6`, `UseJunkMailbox=0`, `DontShowUpdates=1` in all
  three folders, as in run 7 (`ini-drei.ps1`, backups in
  `C:\dev\pst\lauf8\ini-backup`). In each file only those lines changed:
  +2 lines, CRLF kept.
- Runner: `pruefstand-lauf.ps1 -OhneBuch -Nur E-216`, then `-Nur E-133`.
  Wrapper `C:\dev\pst\lauf8.ps1` is run 7's wrapper with a group loop and a
  15-minute deadline. It reported 0 observer errors and no restarts, and
  took 22 screenshots (not committed).

Result (10:42:14–10:44:04):

| Case | Result | Bench line |
|---|---|---|
| E-216p | ok | `ABOUT ERGEBNIS knoepfe=5 ueberlappt=0 github=1 herkunft-zeilen=2 log-zeilen=2 passt=1 rand=0 lebt=1` |
| E-216l | ok | `ABOUT ERGEBNIS knoepfe=5 ueberlappt=0 github=1 herkunft-zeilen=2 log-zeilen=2 passt=1 rand=0 lebt=1` |
| E-133p | ok | `E133 ERGEBNIS meldung=rueckfrage gestartet=1 registry-danach=` |
| E-133r | ok | `E133 REGISTRY zeigt-hierher=1` |
| E-133q | ok | `E-133 Registry berichtigt: Mailverzeichnis="C:\Temp\Eudora72-Pruefstand\E133\Mailverzeichnis\"` |

- The E-216l "Log:" line still wraps to 2 lines (`log-zeilen=2`), although
  the E1 change made it 2 characters shorter.
- The window listing of E-216l's About box shows the new English text live:
  - `Log: …\eudora.log  (LogLevel=25759, no E-nn markers)`;
  - `Mail folder from: command line`.
- The title bar read `Eudora 7.2.2.139+154294e7`.
- Dialogs seen: the About boxes, the E-133 missing-folder question
  "Eudora 7.2" (already English) and the "New Account Wizard". No junk
  question, no "Update Eudora".

After run 8:

- No Eudora, perl or runner process left; bench ports free; no lock files.
- Registry: the runner again reported `LaunchManager` as "FREMD, nicht
  angefasst". It held `PathCount`=3, with `DLLPath` and all paths inside
  `C:\Temp\Eudora72-Pruefstand\EABOUT-lang-log`. I exported it to
  `C:\dev\pst\lauf8\qualcomm-nach-lauf8.reg`, then deleted
  `HKCU\Software\Qualcomm`; it is absent again.
- `tools/TESTLAEUFE.md`: the bench added 3 rows. I saved them to
  `C:\dev\pst\TESTLAEUFE-diff-2027-01-02-run8.txt`, then restored the file.
  The tree is clean.
- No admin rights. Network: GitHub only (`git push`).

### Own test 0a: Gmail TLS/AUTH probe (2027-01-02): PASS on 587 and 465

Build `main` `154294e7` (7.2.2.139), the same binaries as run 8. The goal
was to see whether 7.2 gets through the TLS handshake with
`smtp.gmail.com` and reaches the login step. Under 7.1 sending stalls at
that point.

Setup:

- A new mail folder `t0a`, made from the bench template `EABOUT` with the
  .138 ZIP and this build. No bench folder and no real mail folder was used.
- The three INI lines as on the bench. `LogLevel=58623` (0xE4FF): the
  default 0xE49F plus 0x20 and 0x40, so the log holds every byte sent and
  received (`debug.h`).
- One personality (Dominant): made-up address `tls-probe-0a@gmail.com`,
  SMTP server `smtp.gmail.com`, no mail checking, `SmtpAuthAllowed=1`,
  `SmtpAuthRequired=1`, `SavePassword=0`, `ImmediateSend=0`.
  - Pass A: `SSLSendUse=3` (Required, STARTTLS) with `UseSubmissionPort=1`
    (587).
  - Pass B: `SSLSendUse=2` (Required, Alternate Port),
    `SSLSMTPAlternatePort=465`.
  - Values from `SSLSettings.h:30` (0 Never, 1 If available, 2 Alternate
    port, 3 Required STARTTLS) and `SMTPSession.cpp:699–711`.
- For a POP personality, the SMTP AUTH user name is `POPAccount` up to its
  last `@` (`SMTPSession.cpp:1430`). So `POPAccount` was set to
  `tls-probe-0a@gmail.com@pop.gmail.com`. Good to know for a real Gmail
  setup.
- The wrong password was entered in Eudora's "Enter Password" dialog, with
  "Remember password" unchecked. Afterwards the INI still had
  `SavePassword=0` and an empty `SavePasswordText`.
- There was one login attempt per port.
- Network: `smtp.gmail.com` on 587 and 465 only. The port watcher saw no
  other connection from this Eudora.

Results:

| | Pass A: 587 STARTTLS | Pass B: 465 implicit TLS |
|---|---|---|
| Dialogue | 220 banner, EHLO (offers STARTTLS, no AUTH), `STARTTLS`, `220 2.0.0 Ready to start TLS`, handshake, EHLO again (now `AUTH LOGIN PLAIN XOAUTH2 …`), `AUTH LOGIN`, 334/334, `535-5.7.8 Username and Password not accepted`, QUIT | handshake first, then the 220 banner, EHLO (`AUTH LOGIN PLAIN XOAUTH2 …`), `AUTH LOGIN`, 334/334, `535-5.7.8 Username and Password not accepted`, QUIT |
| TLS | TLSv1.3, TLS_AES_256_GCM_SHA384 (256 bits), "Succeeded" | TLSv1.3, TLS_AES_256_GCM_SHA384 (256 bits), "Succeeded" |
| Certificate chain | GTS Root R1 → WR2 → smtp.gmail.com, all three "trusted, not expired" | the same |
| Timing | password OK 12:45:46.8; connect, TLS, AUTH and 535 all at 12:45:46–47 (the log counts whole seconds) | password OK 12:51:32.4; TCP up 12:51:32.9, closed by 12:51:33.7 |
| Result | **PASS** (535 after TLS) | **PASS** (535 after TLS) |

- Eudora used `AUTH LOGIN`; Gmail also offers PLAIN and the OAuth methods.
- Certificate check: the Certificate Information Manager shows the
  server chain with icon 2 ("trusted, not expired"; `CertManagerDlg.h:28`,
  `res/icons/certbits.bmp`). The root was trusted from the bundled
  `rootcerts.p7b`: the log says it was loaded from the program folder.
  There was no certificate warning.
- "Last SSL Info" leaves "Key Exchange Algorithm", "Integrity Check
  Algorithm" and "Notes" empty with OpenSSL 3.5 and TLS 1.3. Cosmetic.
- The error is not a modal dialog. It goes to the **Task Errors** pane:
  `<Dominant>, Connecting to the Mail Server..., AUTH LOGIN [12:45:47 PM]
  There has been an error transferring your mail.  I said:  and then the
  SMTP server (smtp.gmail.com) said:  535 5.7.8
  https://support.google.com/mail/?p=BadCredentials …`. The "I said:" part
  is empty. Pass B showed the same text at 12:51:32.
- Nothing was sent: both messages stayed in Out with status Q. Eudora was
  closed with "Just quit".
- Pass B carried both messages (A was still queued). There was still only
  one AUTH attempt.
- The message body is empty: my input method (WM_CHAR) does not reach
  Eudora's body editor. To, From and Subject were set.

Side finding (not part of the test): **Eudora crashed twice when my script
queued a message.**

- Both times there was an access violation in `mfc140.dll` at the same
  address, right after `WM_COMMAND 32802` (ID_MESSAGE_SENDIMMEDIATELY,
  "Queue", since `ImmediateSend=0`). My script had posted it straight to
  the compose window's MDI frame. The message was written to Out first,
  but without the "queued" status.
- The first time, the command was delivered inside the message loop of the
  "Spell checking is not available" note (`CHeaderField::OnTimer` →
  `CSpell::Check` → `NoteDialog`). The second time the note had already
  been dismissed, so the note is not the cause.
- I haven't checked whether a real mouse click on "Queue" crashes too. That
  needs a screen run with real input. `befund-suchen` finds no upstream
  finding for this.
- Workaround used: set the status to Queued in the Out mailbox
  (`ID_MESSAGE_STATUS_QUEUED`), then "Send Queued Messages".
- Crash logs and dumps are kept in the test folder.

Cleanup:

- No Eudora or perl process is left.
- `HKCU\Software\Qualcomm` (CommandLine\Current, LaunchManager): every
  path was inside the test folder. I exported it, then deleted it.
- The test folder, logs and screenshots are kept locally, not committed.
- The repo tree is clean.
- No admin rights. Network: GitHub, and `smtp.gmail.com` on 587 and 465
  (two connections, one login attempt each).
