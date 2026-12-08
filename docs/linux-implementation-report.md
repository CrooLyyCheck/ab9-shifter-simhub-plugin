# Linux output implementation and verification

Source baseline: `Gugic/ab9-shifter-simhub-plugin`, upstream `main` at
`22b3214be775ef29ec67b4924f76d934d1500667` (2026-11-03).
This is also the exact source commit tagged **v0.21.0**. The initial local install's
`0.16.0-linuxudp` label was an incorrect explicit build parameter, not an older code base.
Project version metadata now defaults to 0.21.0; see the [version-label correction](linux-local-installation.md#version-label-correction).
Working branch: `codex/linux-virtual-controller`. No new commits or pushes were made.
The initially empty workspace was populated from this upstream revision; the Git baseline is
the existing upstream commit, so the implementation is reviewable with `git diff`.

## Result

The existing H-pattern, sequential, PRND and handbrake decisions can now go to a native Linux
HID joystick through a third backend, **Linux Virtual Controller (UDP)**. The sender is part of
`AB9ActiveShifter.dll`; `linux-bridge/ab9_bridge.py` is an independent Python 3.9+ Linux program
using only standard-library modules and `/dev/uhid`. There is no Windows vJoy driver, Control
Mapper role mapping, Arduino or game-prefix dependency in this output path.

The wire protocol is a 32-byte versioned full-state snapshot, random session and ordered
sequence, with ACKs, a 20 ms heartbeat and a 500 ms receiver lease. Startup/recovery is neutral;
the existing connection manager restores a usable current gear after handshake. Loss, disable
and shutdown clear state. Duplicate/out-of-order packets cannot renew the lease or create new
presses. Handbrake uses the existing logical scale and re-arm policy, converted to HID Z.
See [the full protocol and setup guide](linux-virtual-controller.md).

## Changed files

| Area | Files and purpose |
| --- | --- |
| Production protocol/sender, new | `Core/LinuxUdpProtocol.cs`: explicit little-endian codec; `Output/LinuxUdpGearOutput.cs`: fakeable nonblocking socket transport, full snapshots, bounded receives, ACK health, heartbeat and cleanup |
| Runtime integration | `AB9ShifterPlugin.cs`: third factory branch; `Core/GearOutputConfig.cs`: appended enum value, endpoint-aware change detection and names; `Core/GearOutputConnection.cs`: optional service/async-handshake completion; `Core/EngineConfig.cs`: endpoint fields; `Core/ShifterEngine.cs`: output/handbrake status text only; `Output/IGearOutput.cs`: logical handbrake range documentation |
| Saved rig configuration | `ShifterSettings.cs`: mode validation, localhost/port fields and engine mapping/reset; `ProfileTransfer.cs`: endpoint belongs to machine facts, never shared profile tuning |
| User interface | `UI/SettingsControl.xaml`: selector and endpoint panel; `SettingsControl.Outputs.cs`: panel routing/readiness/binding guidance; `SettingsControl.Workspace.cs`: setup status; `SettingsControl.xaml.cs`: settings refresh and selected-output status, no vJoy probe for Linux output |
| Native Linux, new | `linux-bridge/ab9_bridge.py`: strict receiver policy, UHID device/control-report handling, dry-run and demo; `70-ab9-virtual-shifter.rules.example`: optional manual permissions; `tests/test_bridge.py`: pure, mocked-UHID and real-process tests |
| Wine AB9 discovery | `Core/Ab9PortDiscovery.cs`: pure exact CDC identity and COM policy; `Device/WineAb9PortDiscovery.cs`: sysfs and zero-access alias metadata; `Device/Ab9NativeDevice.cs`: select Wine discovery while retaining Windows registry discovery; `tests/AB9ActiveShifter.Tests/Ab9PortDiscoveryTests.cs`: 31 identity/mapping cases |
| Wine FFB acquisition follow-up | `Device/FfbDevice.cs`: skip matching non-FFB interfaces before acquisition; `UI/SettingsControl.xaml.cs`: include the engine's detailed open failure in the calibration dialog; local WineBus settings select evdev for the physical AB9 |
| Wine FFB axis transport | `Core/ForceAxisLayout.cs`: pure explicit X/Y vector/condition-slot policy; `Device/EffectSet.cs`: paired Wine effects with passive slots zero; `tests/AB9ActiveShifter.Tests/ForceAxisLayoutTests.cs`: 20 routing regressions including all four calibration probes |
| C# verification, new | `tests/AB9ActiveShifter.Tests/LinuxUdpOutputTests.cs`: fake-clock/transport tests; `tests/AB9ActiveShifter.Portable.Tests/AB9ActiveShifter.Portable.Tests.csproj`: actual pure production sources and all original test files on .NET 8; `tools/LinuxUdpSmoke/{LinuxUdpSmoke.csproj,Program.cs}`: production sender for cross-language process tests |
| Existing test portability | `tests/AB9ActiveShifter.Tests/DefaultProfilesTests.cs`: distinct pinned JSON serialization hash for .NET 8's round-trip double formatter; the original net48 expectation and captured preset data are preserved |
| CI/hygiene | `.github/workflows/ci.yml`: native Linux/portable regression job alongside the existing Windows job; `.gitignore`: Python caches |
| Documentation | `README.md`, `AGENTS.md`, `DEVELOPMENT.md`, `docs/{README,architecture,hardware,native-ab9,setup,troubleshooting,tuning,usage}.md`, plus the new Linux guide, local installation record and this report |

Production filenames in the table are relative to `src/AB9ActiveShifter/` unless given a full
repository-relative path. New source files are untracked working-tree additions until the user
chooses to stage them; the delivery archive includes them.

## Verification results

Initial automated verification environment: native Linux, .NET SDK **8.0.427**, Python 3;
SimHub reference stubs, before the subsequently authorized live installation. The SDK was used from a temporary directory rather than installed system-wide.

| Check | Result |
| --- | --- |
| Complete `AB9ActiveShifter.sln` Release build, including WPF and net48 tests | Passed, **0 warnings, 0 errors**; `UseSimHubStubs=true`, `EnableWindowsTargeting=true` |
| Portable C# regression suite | **914 passed, 0 failed, 0 skipped**: 833 upstream cases, 26 UDP, 35 discovery and 20 force-axis routing cases |
| Native bridge suite with `AB9_DOTNET` and built smoke sender | **28 passed, 0 failed, 0 skipped** |
| Production C# → real UDP → Python receiver | Passed for H gears/neutral/reverse, sequential up/down, PRND, handbrake and orderly release |
| Actual native receiver process restart during production sender operation | Passed: disconnect detected, neutral handshake repeated, held gear restored and then released |
| Native process timeout/demo/SIGTERM | Passed using `--dry-run`; full release observed in receiver logs |
| Linux UHID UAPI ABI | Passed against the installed `<linux/uhid.h>` using a tiny C compile: event 4380 bytes on x86-64, CREATE2 payload 4372 bytes, union offset 4, expected event IDs; native union alignment is accounted for |
| UHID report/control behavior | Passed with mocked descriptors: identical held reports have no inserted release/press edges, input GET_REPORT returns state, unsupported requests get errors, cleanup releases/destroys/closes |
| Whitespace formatting | Passed for solution, portable test project and smoke project; Linux solution loading prints a workspace warning, but no whitespace errors remain |
| `git diff --check` | Passed |
| Example udev rules | Syntax verification passed with `udevadm verify --resolve-names=never`; no group or rule was installed |
| Existing force/calibration/state-machine and old output implementations | Follow-ups change discovery, FFB interface selection, Wine effect-axis encoding and failure text. Eleven protected force/calibration/geometry/state sources are byte-identical to upstream; old outputs are unchanged. `EffectSet` now encodes the same frames in explicit Wine X/Y coordinates; Windows keeps its original layout |

The C# tests use a fake transport and clock. Python receiver tests use synthetic logical input;
the cross-language tests use actual UDP sockets and processes with a diagnostic sink. The UHID
tests use a mocked descriptor and independent kernel-header ABI check. None opens a physical
AB9 or emits force feedback.

Reproduce from the repository root:

```bash
dotnet build AB9ActiveShifter.sln -c Release -p:UseSimHubStubs=true -p:EnableWindowsTargeting=true
dotnet test tests/AB9ActiveShifter.Portable.Tests -c Release
dotnet build tools/LinuxUdpSmoke -c Release
AB9_DOTNET=dotnet python3 -m unittest discover -s linux-bridge/tests -v
dotnet format whitespace AB9ActiveShifter.sln --no-restore --verify-no-changes
```

The original Windows net48 test host was **compiled, not executed** here. Its same test sources
were executed in the portable .NET 8 project. No GitHub Actions workflow was dispatched.

## Local installation follow-up, 2026-11-09

The user subsequently authorized completing local setup. Administrator authentication succeeded,
the reviewed virtual-device rules/group were installed, and `/dev/uhid` became accessible. A
separate exact-device hidraw `uaccess` rule fixed the physical AB9's lack of access under Wine;
this grants access only and sends no hardware reports. UHID is configured to load at boot.

The installed SimHub was located at
`/home/CrooLyyCheck/linux-simracing-utils/pfx/drive_c/Program Files (x86)/SimHub`.
A build against its **real SDK assemblies** passed without warnings. An x86 .NET Framework
probe prepared **1834 methods, 24 skipped, 0 binding failures**, without executing plugin
methods. SimHub loaded the new DLL and both the virtual shifter and physical AB9 appeared in
its joystick log. Saved output is `LinuxUdp` / `127.0.0.1:29709`; the master switch remains off
and unconfirmed polarity remains unconfirmed.

Actual kernel evdev tests passed all button/axis transitions, duplicate-held-report suppression
at the input-event level, and timeout release. A production .NET Framework sender under the
same Wine prefix fed the native bridge while a separate x86 SharpDX DirectInput reader observed
**14 buttons, exactly 10 expected rising edges, full Z=65535 and final buttons/Z=0**. An idle
reader also verified neutral with no UDP sender. Wine can initialize an axis at its midpoint
before the first HID report; a 20 ms idle HID refresh now prevents it from staying there. This
refresh never renews the independent UDP lease; its regression test is included in the 28 native
cases. No force effect or physical calibration was created by these checks.

The bridge runs as the regular user through a transient user systemd unit. The normal SimHub
launcher now starts it when necessary; no permanent system service was enabled. Original DLL,
AB9 settings and launcher are backed up under `artifacts/live-install/backup-before-linux-output`.
Detailed local paths, results and rollback instructions are in
[the local installation record](linux-local-installation.md).

## Wine discovery follow-up, 2026-11-09

Wine's live `COM33` lacked the Windows CDC registry entry expected by the original native
detector. The added Wine path validates sysfs USB VID/PID, driver, class and interface before
matching the exact device to a COM alias with file identity metadata. It opens metadata handles
with zero requested data access and does not configure or send identification probes to other
serial devices. Windows retains its registry path. Multiple physical AB9s are refused.

The production detector returned **COM33** and a standalone production read returned firmware
**1.1.5.2**, **native shifter mode 1**, **CanManage=True**. No hardware parameter writes, preparation,
calibration or force effects were performed. Pure discovery tests cover R9/AB6 exclusion,
malformed metadata, changed tty numbering, duplicate aliases and multiple-base refusal.

The real-SDK build passed with zero warnings/errors. The installed DLL now reports **0.21.0**;
its binding probe prepared **1863 methods**, skipped **24**, with **0 failures**. Settings were
preserved byte for byte. SimHub was left stopped because its existing startup path may apply
onboard settings; in-app verification and supervised preparation/calibration are still pending.
Evidence is in `artifacts/discovery-fix/`; the [installation record](linux-local-installation.md)
contains the installed checksum and backup locations.

## Wine FFB capability follow-up, 2026-11-09

The user's next calibration attempt reached DirectInput but failed with `E_NOTIMPL`. Metadata-only
diagnosis found no advertised FFB on the raw-HID AB9 interface. Testing Wine evdev in an isolated
prefix copy, then the actual SimHub prefix, exposed eleven effect types. A duplicate empty AB9
interface preceded the working interface. The production selector now skips matching interfaces
without the ForceFeedback capability. This is query-only selection; acquisition, reset, effect
creation, safety ordering and force calculations retain their existing paths. Failure dialogs
now show the engine's actual status.

Local WineBus configuration enables evdev and selects it for `346E/1000`, with raw HID retained
for the virtual shifter, other MOZA models and the other known controller identity. The installed
production selector chose the eleven-effect interface while the virtual controller remained
present. Real-SDK build and all 890 portable cases passed. Binding verification prepared 1858
methods, skipped 24, with zero failures. Backups and evidence are in `artifacts/ffb-diagnosis/`.
No agent-run acquisition, effect creation, calibration or force test took place. Actual force
rendering and four-probe polarity results remain for supervised user validation.

The user's next supervised run established a remaining failure: both Y probes physically moved
X, while X measurements succeeded. Y scored zero at both 10% and 20%. Calibration remained
incomplete. One-axis DirectInput-to-evdev force routing is under diagnosis; no axis remapping,
force arithmetic change or polarity override was applied during this read-only investigation.
The [hardware record](hardware.md#wine-calibration-axis-mismatch-2026-11-09) separates observed
behavior from the suspected translation cause. Linux AB9 force operation is not yet validated.

## Explicit force-axis transport correction, 2026-11-09

Wine's one-axis Cartesian conversion loses the distinction between X and Y directions, and
evdev indexes condition parameters in a fixed physical X/Y frame. The corrected Wine adapter
therefore uses two axes with independent unit directions, and two spring slots with only the
intended axis populated. Windows retains the original one-axis encoding. No force arithmetic,
calibration algorithm, sign, cap, geometry, output release or constant-write scheduling changed.
Wine optional conditions stay absent if the paired layout fails instead of falling back to an
incorrect single-axis Y layout.

Twenty new pure tests reproduce both old Y probe failures and pass all four probes in a
downstream Wine/evdev model. All 910 cases passed. A no-device x86 .NET Framework probe tested
the actual production parameter builders and `Apply` for both layouts with a null joystick:
signed magnitudes and every condition field were retained, unused slots stayed zero, and free
frames cleared both forces. Real-SDK and full stub/net48 builds passed with zero warnings/errors.
Installed binding verification prepared 1859 methods, skipped 24, with zero failures.

The new DLL is installed and the preceding build backed up. Settings, polarity and setup flags
were preserved; SimHub was left stopped. The later supervised four-probe confirmation is recorded below.
No agent-run physical acquisition, playback, calibration or CDC write occurred. Logs and checksums
are under `artifacts/axis-fix/` and in the updated delivery archive.

## Successful calibration and COM inventory recovery, 2026-11-09

The user's log at 04:22 confirms all four probes after the axis correction, followed by
`Calibration complete; force cap lifted.` Saved setup and polarity are confirmed. The later
discovery failure did not erase calibration: USB and DirectInput still saw AB9, but the running
host could not resolve its configuration port. The old detector worked after the host stopped.

A controlled missing-inventory regression reproduced the preceding error and verified the fix:
COM33 was temporarily omitted from Windows' reported list, the old DLL failed, and the new DLL
found its actual filesystem alias. The inventory entry was restored in both checks. Wine now
uses current prefix alias names directly, retaining exact sysfs identity, target metadata,
multiple-base refusal and exclusion of other models. Native Windows keeps its registry path.

Both builds and all 914 tests passed. The installed DLL passed binding verification (1863
prepared, 24 skipped, zero failures) and selected COM33. A synchronous production read returned
firmware 1.1.5.2, flight mode 0 and CanManage=True; an earlier standalone threaded helper exceeded
its 12-second wait. No transaction timing or force logic changed. Settings were retained except
for deliberate master-off during diagnosis; setup and measured signs stay confirmed. SimHub
was left stopped without force or configuration writes. Evidence is in `artifacts/port-reconnect/`.

## Outstanding validation and practical limits

- Live SimHub/Wine loading, SDK binding, kernel creation/permissions and DirectInput input were
  confirmed locally as described above. The WPF panel's visual layout, real AB9
  USB-loss/disable/calibration events and physical-loop timing/jitter still need the user's
  installation with supervised hardware operation. The user's four-probe calibration passed;
  the latest agent-run checks did not play forces and do not constitute a force soak.
- Assetto Corsa, ACC, EVO and FH6 were **not launched or tested**. Each needs the manual binding,
  prefix/Proton, Steam Input, device-order and hotplug procedure in the guide. ACC should first
  use sequential bindings; direct H/PRND actions are only usable if the game exposes them.
- Stable HID identity cannot enforce a game's controller index or make it accept arbitrary
  virtual devices. FH6's official guidance sends FFB to **Device 1**; this shifter must not
  displace the steering wheel there. This backend does not merge controllers or redirect FFB.
- A pulse or released re-fire gap that is lost in its entirety can cause a missed/merged
  sequential shift. Current-state snapshots are intentionally not a persistent event queue;
  old shifts are not replayed after reconnection. Lost held-state updates/releases recover
  through later snapshots or the lease timeout.
- `--dry-run` acknowledges packets but deliberately creates no joystick. A healthy ACK alone
  does not establish kernel/game readiness.

No force math, calibrated polarity, force limits, firmware logic or watchdog ordering was
changed. No physical force test ran. Local udev/module and launcher setup and the SimHub DLL
installation were completed only after the follow-up authorization. No commit or push was created.
