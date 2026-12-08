# Local installation record — 2026-11-09

Installation was completed after the user's follow-up request to do the setup on their behalf.
No physical force or calibration test was run by the agent. The user's later successful
four-probe calibration is recorded below. No commit or push was created.

## Forza local configuration follow-up — 2026-11-22

The user restored R9 FFB by restarting Forza Horizon 6 with KS Pro already fitted, while
SimHub was closed. The preceding R9-only comparison had coincided with a rim change and USB
re-enumeration; device order alone was not established as the cause.

In the game's separate Xodus Nexus prefix, `HKCU\Software\Wine\DirectInput\Joysticks`
now hides **only the physical `Gudsen MOZA AB9 FFB Base`**. The virtual shifter was temporarily
hidden for diagnosis and has been restored. SimHub's prefix and calibration were not changed.
The agent's query-only helper verifies that this game prefix exposes the virtual shifter and
FFB-capable R9, without the physical AB9 competing for the game's FFB selection.

The current user-selected SimHub profile is **Sequential (stiff, short)** and the saved master
is enabled; the earlier master-off statements below describe the November 9 deployment state.
Forza's unused **Custom Wheel Profile 4** now copies profile 3's KS Pro/R9 controls, with
sequential up/down on virtual shifter buttons 8/9 (zero-based), and H gears on 0–7. Profile 3's
paddles, every other profile and the active selection were preserved at that stage. The current
configuration described below uses AB9 in profiles 3 and 4 and preserves the original paddle
bindings in profile 5. The initial combined result
and the later ordering correction follow below. Input-file backup and metadata are recorded under
`artifacts/forza-ffb-diagnosis/`.

The subsequent normal SimHub launch exited during initialization. Clearing only stale helper
processes in its own Wine prefix recovered startup; no launcher, DLL or settings change was
needed. The normal launcher then reached `Game successfully loaded`, opened AB9 with eleven
effects, and connected to the UDP receiver. This user-requested startup resumed the saved
enabled sequential profile and its normal onboard setup checks/writes. No standalone force
probe or calibration was run. The combined Forza/profile-4 result follows below.

The next combined test showed working AB9 shifts but no R9 FFB, with R9 Device 2. Forza had
also rewritten profile 4's primary/FFB destination to the original virtual shifter. The local
receiver and automatic SimHub launcher therefore now enable `--forza-alias`: a second
input-only **AB9 Virtual Shifter (Forza)** at `7F09:AB09`, leaving the existing `0001:AB09`
controller intact for other games. In only the Forza prefix, both the original virtual device
and physical AB9 are hidden. Profile 4's ten gear bindings now use the mirror, with steering
and FFB restored to R9. Other profiles were preserved and the input file backed up.

Read-only metadata in the actual game runtime verified R9 first with FFB and the mirror second
without FFB, with identical order and GUIDs after receiver restart. SimHub's prefix still sees
the original virtual controller and physical AB9 FFB. The mirror's event node already has
working access through Fedora's generic joystick uaccess rules; the installed udev rules
were not changed. All 34 Python bridge tests passed, including both C# sender integration
checks. Deployment backups, metadata and profile edits are under
`artifacts/forza-ffb-diagnosis/alias-install/`. The user confirmed **R9 Device 1 with FFB and
AB9 sequential shifting both working** after a normal SimHub launch and Forza startup on
profile 4. At that test, its saved primary/FFB destination pointed to R9. H-pattern, analog handbrake and
long-term USB stability are separate checks. No per-start device hiding sequence is used.

The later live-edit check found a separate limitation: changing a bind, including assigning
throttle to the same input, stops FFB despite R9 remaining Device 1 and saved FFB routing
remaining R9. The user confirmed that restarting **only Forza** restores FFB and retains the
changed bindings with SimHub still running. Finish all mapping edits, save and restart Forza
once. No unverified runtime patch or force command was applied to mask this reload issue.

Later that evening, the user reported missing FFB without editing bindings in the new
session. Profile 4 had persisted **`PrimaryDeviceVidPid=FFBDeviceVidPid=2131340041`**, the
input-only Forza mirror, while its steering inputs still used R9. Query-only metadata with
both applications closed again verified R9 first with ten effect types and the mirror second
without FFB. Both destination fields were restored to R9 **879624210**, preserving all input
bindings and other profiles.

The local Nexus launch options for this game now contain
`/home/CrooLyyCheck/.local/bin/ab9-forza-launch-guard %command%`. The wrapper runs
`~/.local/share/ab9-build-tools/forza-input-metadata/fix_saved_routing.py` before the game's
Wine entry point. Its initial version repaired only the two profile-4 destination fields;
the subsequent version below covers profiles 3/4 and their sequential bindings. It then
executes the original command unchanged. Missing first-run settings are left to the game;
backups are stored under `~/.local/state/ab9-forza-routing/`. The installed Nexus parser,
wrapper execution, actual bad-profile correction, binding preservation and repeated-run
behavior were checked without commanding a base. Nexus and SimHub were restarted normally.
The first repeat had another R9 USB removal 27.851 s after game start, and the user reported
R9 no longer Device 1. A subsequent game restart with the guard still active returned working
FFB according to the user. That repeat's 120-second USB capture has one stable R9 address
and no recorded URB errors or in-window USB removals; its saved routing remains R9.
This protects startup routing; it does not
repair a live USB disconnect or the separately observed live-binding reload failure.

After FFB returned, the user reported shifter forces but no gear changes. The bridge was
connected, but the saved active raw-controller mapping was **profile 3**, whose up/down
commands use R9 paddle buttons 13/12. Profile 4 already held the Forza mirror's sequential
buttons 9/8 and R9 FFB. With Forza closed and SimHub left running, only
`LastUsedProfile.RawGameControllerInputMappingProfile` was changed to profile 4's id.
Keyboard/controller/native-wheel choices and every binding were preserved. The next launch
retained profile 4, and the user confirmed **R9 FFB and AB9 sequential shifting working
together**. A further failure at 22:53 again showed profile 3 active; the cause of that
selection change was not established. Merely selecting profile 4 therefore did not give
the user a lasting working configuration.

With Forza closed, **profiles 3 and 4 were configured for AB9 sequential shifting plus R9
FFB**. Previously empty raw-controller profile 5 now preserves every binding from the user's
original profile 3, including R9 paddles. Other profile-3 controls were retained. The
Forza-mirror bindings now use `IsPrimary=0`, following the game's shipped multi-USB examples
for external shifters/pedals; R9 remains the primary/FFB destination. The launch guard now
repairs R9 destinations in profiles 3/4 and copies profile 4's sequential assignments to
profile 3, preserving the user's swapped direction. It never overwrites profile 5 during
ordinary launches. Actual-file migration, paddle preservation and a second unchanged guard
run were checked; user confirmation of this new profile-3 configuration is pending.

## Version-label correction

The installed Linux DLL was incorrectly labelled `0.16.0-linuxudp` by an explicit build
parameter. Its source base was already **v0.21.0**: upstream tag `v0.21.0` resolves to the same
`22b3214be775ef29ec67b4924f76d934d1500667` commit used throughout this implementation. The
original pre-install backup DLL also matches the official v0.21.0 asset byte for byte
(SHA-256 `091460fd4be82c3d2206b012f3632c7d5a22c51da8d6dd0064ba391c8a5426af`). The old ZIP filename
was not evidence that the installed code was v0.16.0.

The project now defaults to `VersionPrefix=0.21.0`. The corrected version was installed with
the Wine discovery fix below, while SimHub was stopped. The installed DLL reports assembly
version `0.21.0.0` and product version `0.21.0+22b3214be775ef29ec67b4924f76d934d1500667`.

## Installed components

| Component | Local path or setting |
| --- | --- |
| SimHub installation | `/home/CrooLyyCheck/linux-simracing-utils/pfx/drive_c/Program Files (x86)/SimHub` |
| Installed plugin | `AB9ActiveShifter.dll`, local build `0.21.0+22b3214`, with Linux output, Wine discovery, FFB interface selection and explicit X/Y force transport |
| DLL SHA-256 | `9cd06488e8fa348e51a165d86e5ff70098c8176886db59da04f08c3bd9e25d0f` |
| Selected output | `Linux Virtual Controller (UDP)`, `127.0.0.1:29709`, saved on the machine and all existing profiles |
| Native bridge | `/home/CrooLyyCheck/.local/share/ab9-virtual-shifter/ab9_bridge.py` |
| Bridge process | `ab9-virtual-shifter.service`, transient **user** systemd unit created by the launcher; regular-user process, not root |
| SimHub launcher | `/home/CrooLyyCheck/.local/bin/ab9-simhub`; the existing menu shortcut starts this wrapper |
| Virtual-device permissions | `/etc/udev/rules.d/70-ab9-virtual-shifter.rules`, group `ab9-shifter`, current-session user ACL on `/dev/uhid` |
| AB9 HID permissions | `/etc/udev/rules.d/70-ab9-simhub-access.rules`, exact physical AB9 `0003:346E:1000.*` with desktop `uaccess` |
| Kernel module at boot | `/etc/modules-load.d/ab9-virtual-shifter.conf`: `uhid` |

No permanent system service or boot-time bridge process was enabled. Opening SimHub from its
normal shortcut starts the bridge if it is not already active. The transient unit disappears
when the user's session ends; the launcher creates it again as needed. The native process
keeps the joystick present while SimHub is restarted or disabled.

The current diagnostic deployment leaves the shifter master switch **off**. The user's successful
calibration and completed setup remain **true**; the agent did not change their signs, force
cap logic, tune or profile selection. This is a custom Linux-output build, so replacing it with
an upstream DLL can remove the UDP backend and Wine discovery fix. Automatic update installation
was not performed and update preferences were not changed.

## Wine discovery fix

After reconnecting the powered base, Linux and AZOM saw it but the plugin still could not find
its native configuration port. Wine exposed a live COM alias without the Windows CDC `usbser`
registry entry required by the original detector. Discovery now validates the exact AB9 CDC
identity in sysfs and matches the physical device to a live alias using zero-access file
metadata. No ports are scanned with protocol probes; R9/AB6 are excluded.

The production detector found **COM33**. A standalone production `RefreshAsync` returned
firmware **1.1.5.2**, **native shifter input mode 1**, and **CanManage=True**. This was a read-only
transaction: no preparation, parameter writes, forces or polarity calibration. The virtual
provider requires flight mode; **Prepare base** is the separate user action for that change.

The new DLL was copied into SimHub with settings byte-for-byte unchanged. A fresh installed-DLL
binding check prepared **1863 methods**, skipped **24**, and reported **0 failures**. All **890**
portable C# tests passed, including **31** new discovery cases. Discovery, read, build, binding,
version and checksum logs are under `artifacts/discovery-fix/`.

SimHub was left stopped after replacement. Its existing Moza AB9 startup path can automatically
apply the active profile's onboard settings after a successful read, even with the virtual
master switch off; the read-only diagnosis therefore used a standalone reader rather than
launching the host. The user's next attempt is recorded below.

## Calibration open-failure follow-up

The user launched SimHub and attempted **Measure polarity**. CDC discovery/preparation worked,
but DirectInput returned `E_NOTIMPL` while opening the base. A read-only capability probe found
zero effect types on Wine's raw-HID interface. An isolated prefix copy confirmed that evdev
exposes eleven effects, while a second empty AB9 interface must be skipped. The production
selector now requires the matching interface to advertise ForceFeedback, and the calibration
dialog includes the engine's detailed failure status.

With the engine already stopped and master off, SimHub was closed for diagnosis/deployment.
The prefix's WineBus key was backed up, `DisableInput` changed from 1 to 0, and the per-device
`Hidraw=0` preference added for `346E/1000`. Raw HID remains explicitly selected for the virtual
shifter (`0001/AB09`), the previously known `054C/05C4` controller and other MOZA models (`346E`).
SDL remains disabled. No system udev rules, force caps or polarity flags were changed.

The installed production selector skipped the empty interface and selected **eleven effects**.
The installed DLL passed binding verification (**1858 methods, 24 skipped, 0 failures**), and
all **890** portable C# cases passed. SimHub settings remained byte-for-byte unchanged during
deployment. Logs, the preceding DLL and registry backups are in
`artifacts/ffb-diagnosis/backup-before-ffb` and its parent directory. The original WineBus key
had `DisableInput=1` and no per-device overrides; rollback removes the four newly added
`Devices` subkeys (`0001/AB09`, `054C/05C4`, `346E`, `346E/1000`) and restores that root value.
Keep SimHub stopped while replacing the DLL or restoring settings.

The agent performed no calibration, effect creation/acquisition, reset, playback or CDC write.
The user's preceding setup/calibration action did write onboard parameters, as its SimHub log
records. SimHub remains stopped for the user to retry supervised calibration; advertised effect
support alone does not establish that the full force path works.

The user's subsequent attempts did open the base and run calibration, but did **not** complete
polarity confirmation: both Y probes moved the lever left/right, with Y scores zero at 10%
and 20%. X measurements were conclusive. This exposed the force-axis compatibility problem
addressed below; AB9 forces on Linux still need physical validation of the correction.
See the [axis mismatch evidence](hardware.md#wine-calibration-axis-mismatch-2026-11-09).

## Explicit Wine X/Y force transport

The corrected DLL uses two-axis Cartesian vectors for Wine constant forces and two physical
condition slots for each spring. Y data goes to slot 1; inactive slots remain entirely zero.
The native Windows layout, composed magnitudes, signs, force cap and calibration logic remain
unchanged. Optional Wine conditions cannot fall back to the old one-axis Y encoding.

All **910** portable cases passed, including 20 new routing regressions. A no-device .NET
Framework probe exercised actual production builders and `Apply` with a null joystick for
both Windows and Wine layouts, including signed values, all spring fields and zeroing.
Real-SDK and full stub/net48 builds passed with zero warnings/errors; the installed DLL's
binding probe prepared **1859 methods**, skipped **24**, with **0 failures**. Evidence is under
`artifacts/axis-fix/`; the preceding DLL is in `backup-before-axis` there.

Settings were preserved byte for byte, master off, polarity unconfirmed and setup incomplete.
SimHub was left stopped and no physical effect, calibration or parameter write was run by the
agent. At that stage a supervised four-probe measurement and **Finish setup** were still needed.
The subsequent log confirms that both were completed. Setup was not bypassed; the source-level
and parameter tests were supplemented by that physical measurement.

## COM inventory recovery

The next reported loss was CDC discovery: Linux USB and DirectInput still listed AB9, while
the running host could not match its COM port. After stopping SimHub, the preceding detector
worked again. A controlled regression then temporarily omitted COM33 from Windows' serial
inventory while retaining its real Wine alias. The preceding DLL reproduced the error; the
new DLL found COM33. The inventory entry was restored after both checks.

Wine discovery now enumerates current `dosdevices` aliases directly, validates their names and
matches their metadata to the exact AB9 sysfs identity. The Windows registry path is unchanged;
other MOZA models, including the connected R9 variant, cannot qualify. A synchronous production
read-only transaction returned firmware **1.1.5.2**, flight mode **0**, **CanManage=True**.

The updated DLL passed both builds, all **914** portable tests, whitespace verification and
installed binding verification (**1863 prepared, 24 skipped, 0 failures**). Evidence and the
preceding DLL/settings are in `artifacts/port-reconnect/`. The preceding settings had master
enabled; this diagnostic deployment changed only `SessionEnabled` to false and preserved
completed setup, all measured signs and every profile value. No further calibration is needed
for this discovery correction. SimHub was left stopped; no forces or parameter writes were run.

## Verified locally

- A Release build against **real installed SimHub libraries** completed with zero warnings/errors.
- An x86 .NET Framework binding probe prepared 1834 plugin methods, skipped 24 abstract/generic
  cases and reported zero binding failures. It JIT-prepared methods without executing them.
- SimHub restarted and logged creation/initialization of `AB9ActiveShifter.AB9ShifterPlugin`.
- SimHub/Wine enumerated **AB9 Virtual Shifter** and **MOZA AB9 FFB Base**. The latter was
  initially absent because its hidraw node was root-only; the exact-device access rule fixed it.
- UHID created a real input-only joystick with evdev, joydev and hidraw nodes, accessible to
  this user. At test time these were `/dev/input/event30`, `/dev/input/js3` and `/dev/hidraw19`;
  node numbers can change.
- Real evdev checks passed 1 → neutral → 2, direct 2 → 3, Reverse, sequential up/down, P/R/N/D,
  full handbrake Z and zero after a sender timeout. Repeated held reports produced no duplicate
  kernel key presses.
- A production .NET Framework UDP sender ran under the SimHub Wine prefix while an independent
  SharpDX DirectInput client read **only the virtual joystick**, nonexclusively. It observed
  14 buttons, exactly 10 expected rising edges, full Z=65535 and final buttons/Z=0.
- Idle DirectInput reading without a sender reached neutral. The bridge now refreshes the
  current HID report every 20 ms even when idle, without extending the 500 ms UDP failsafe.
  Wine can briefly initialize an axis at its midpoint before the first input report; it no
  longer remains there indefinitely while the sender is disabled.
- The updated native regression suite passed **28/28**, including the idle-refresh lease test.

The games were not launched. Game bindings, Steam Input behavior, controller ordering and
actual AB9 force-loop operation remain manual checks. See [the game procedures](linux-virtual-controller.md#per-game-binding-and-acceptance-procedure).

## Logs, controls and backup

Local verification files are under
`artifacts/live-install/`, especially `real-sdk-build.log`, `wine-verify-final.log`,
`wine-enumerate-final.log`, `wine-idle-neutral-test.log`, `wine-full-input-test.log`,
`kernel-input-test.log` and `bridge-tests-final.log`.

```bash
systemctl --user status ab9-virtual-shifter.service
journalctl --user -u ab9-virtual-shifter.service -n 30
systemctl --user stop ab9-virtual-shifter.service
# Starting SimHub with its normal shortcut starts the bridge again.
```

Original DLL, AB9 settings/effect settings and the original `SimHub.desktop` are preserved in
`artifacts/live-install/backup-before-linux-output`. To roll back, close SimHub, restore those
files to their original locations, and stop the user bridge unit. Restore the desktop entry to
`/home/CrooLyyCheck/.local/share/applications/wine/Programs/SimHub/SimHub.desktop`.
Restore settings only while SimHub is stopped.

The previous custom Linux DLL, before the discovery/version correction, is separately preserved
in `artifacts/discovery-fix/backup-before-discovery`.

The three installed system files listed above can be removed manually with administrator
authentication if reverting the device setup. Reload udev rules afterward; an existing ACL may
remain until the device is recreated. The added group membership takes effect at next login;
the current-session UHID ACL makes the bridge usable immediately. No system files were removed
during installation. Following the subsequent reboot, the user is a member of `ab9-shifter`;
the group rule now provides access without relying on the earlier temporary ACL.
