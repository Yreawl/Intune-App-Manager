# Security information for reviewers

For a security or operations team deciding whether to allow **Application Manager for Intune** 
version 1.1.1.26 (a beta). It says what the app and its installer do, what they touch, what they connect to, what they check, and what is not
done yet. Everything here was checked against the code. Nothing is claimed that has not been looked at.

## What it is

A WinUI 3 desktop app (.NET 10, self-contained) that packages applications for Microsoft Intune with PSAppDeployToolkit (PSADT) and manages
them afterwards. It runs as the signed-in user, in a normal window. It is not a service, opens no listening port, has no background
process and sends **no telemetry**. It uses no client secret or certificate: you sign in as yourself in the browser.

## What it connects to

| To | For |
| --- | --- |
| `graph.microsoft.com` (and the Microsoft sign-in pages, through the IntuneWin32App module) | Intune: read, create, update, assign apps |
| `github.com` (Microsoft's `IntuneWinAppUtil.exe`) | Only when you press **Download** for the packaging tool |
| The PowerShell Gallery (`www.powershellgallery.com`) | The two PowerShell modules, when they are not already installed |
| Microsoft Store services (`displaycatalog`, `storeedgefd.dsx`, `fe3.delivery`) | Only for **Store App**, to find and download a Store package |

Nothing else is contacted. The Windows Sandbox feature runs with **no network** and that cannot be switched on from the app.

## Permissions in Entra ID

The app registration is yours (created once per tenant, steps in the README). Delegated Microsoft Graph permissions only:
`DeviceManagementApps.ReadWrite.All`, `DeviceManagementConfiguration.ReadWrite.All` and `DeviceManagementRBAC.Read.All` (requested by the
IntuneWin32App sign-in), `Group.Read.All` and `offline_access`. `Group.ReadWrite.All` is needed only for the optional **Create groups**
step, which is off until you add it. The signed-in person also needs an Intune role that can manage apps. The token is kept **in
memory only** and is gone when the app closes. The tenant and client IDs in the settings file are encrypted with Windows data
protection (the user, then the machine) and are masked in the logs.

## What the installer does

The MSI installs per machine (Program Files) by default, or per user with `ALLUSERS=2 MSIINSTALLPERUSER=1` (no admin rights). An all-users
install, run as SYSTEM, also:

| Action | Detail |
| --- | --- |
| Gets two PowerShell modules | `PSAppDeployToolkit` 4.1.8 and `IntuneWin32App` 1.5.0 from the PowerShell Gallery, **only if missing**. Each is checked against a pinned SHA-256 after install and **deleted if it differs**. The installer records the exact versions it installed. |
| Optional: turns on Windows Sandbox | Only with **Also turn on Windows Sandbox** (or `ENABLESANDBOX=1`), and only on Windows Pro, Enterprise or Education with virtualization on. A restart is needed. |
| Optional: Sandbox test folders and a local group | `ProgramData\T.G.L\Application Manager for Intune\SandboxTest` and the local group `IntuneAppManagerUsers` (see below) |
| Registry | `HKLM\SOFTWARE\T.G.L\Application Manager for Intune`: a few notes used only by the uninstaller |
| Logs | `%SystemRoot%\Logs\Software\ApplicationManagerForIntune-*.log` (modules, Sandbox) |

**Why PowerShell with `-ExecutionPolicy Bypass`.** The installer runs its own scripts (`Install-Modules.ps1`, `Enable-Sandbox.ps1` and so on)
from its install folder, which only administrators can write. The scripts are not signed, so Bypass lets them run whatever the machine's
execution policy is. They are files the MSI installed, not downloaded code. The app itself runs its Intune scripts in its own PowerShell child process, fed over that process's standard input (no other process can send it a script), and the data goes in as JSON in environment variables, not pasted into script text.

**Removing the app** removes the app and its files. It also removes, if the installer put them there: the exact module versions it
installed (**Also remove the PowerShell modules**), Windows Sandbox (**Also turn off Windows Sandbox**, a restart follows), and the Sandbox
test folders and `IntuneAppManagerUsers` group (**Remove configurations**). Anything that was already on the PC, or another version, is
never touched. An upgrade never removes any of it. The log files, which the app and the scripts create, are not part of the removal.

## What is checked

- **PowerShell modules**: pinned versions with a SHA-256 over every file, checked after install, in the installer and in the app. (`IntuneWin32App`
  is not Authenticode-signed, so a hash is used instead of a signature.)
- **Packaging tool** (`IntuneWinAppUtil.exe`): the downloaded file must have a valid signature whose organisation is exactly `Microsoft Corporation`, or
  it is deleted.
- **Store packages**: the downloaded file's SHA-256 is checked against the Store's digest.
- **Generated PowerShell**: every value that is put into a script goes through quoting (single and curly quotes, `$`, backtick) or is passed as
  data. A red-team review of the code found no injection. The 18 PowerShell scripts embedded in the app were extracted and run through the
  PowerShell parser and PSScriptAnalyzer: no parse errors; the only warnings are by design (the IntuneWin32App module itself needs
  `$Global:AuthenticationHeader`). The installer's own scripts were run through it as well: the remaining notes are by design (`Write-Host` in the interactive windows, and a false positive on the `Log` parameter that the logging function uses).
- **Tests**: 153 automated tests, including hostile names and quotes in package details.

## Windows Sandbox (optional, experimental)

Lets an admin try a package in a throwaway Windows Sandbox before it goes to Intune. If you do not want it, do not tick the box; nothing
of it is installed.

- **The start file (`.wsb`) is written by the app, not trusted.** Networking, clipboard, microphone, camera, printers and the GPU are all written as
  `Disable`; the package and script folders are shared **read-only**; only the results folder is writable. Only the amount of memory (2048 to 16384 MB)
  can be set. The app checks the shared copy before Sandbox starts and at start-up, and **will not start Sandbox until a changed one is fixed**
  (it offers a one-click fix). A setting that is missing counts as changed, because Windows turns a missing setting on.
- **`start-system-shell.ps1` is verified at every start.** The app keeps a shipped copy in its own install folder (administrators only) and compares the shared script with it by SHA-256 each time the app starts and before every Sandbox start. If it was changed or deleted, Sandbox stays off until the shipped copy is put back (one click). The other scripts can be edited on purpose.
- **The test folders are checked for anything unexpected** (links such as junctions, extra files in the scripts folder, anything else) before Sandbox
  starts, and the uninstaller deletes them without ever following a link.
- **`IntuneAppManagerUsers`**: the local group that may use the test folders. Everyone (the Users group) is added only when the group is first made, so an
  enterprise can replace Users with its own accounts. **Members can write the test folders, so keep the group small.** One accepted edge case:
  a member could change a package after it was tested and before it is promoted. The control is who is in the group.
- **`start-system-shell.ps1` may be flagged by security tools.** To test as Intune runs a package, a script opens a PowerShell window **as SYSTEM inside the
  sandbox**. It uses the `PsExec -s -i` technique (a scheduled task as SYSTEM, then `DuplicateTokenEx` and `CreateProcessAsUser`). It runs only inside the
  throwaway VM (no network, whose user is already an administrator) and never on the host. The **file** is on the host, so antivirus or EDR that scans files
  may report it as a SYSTEM-token tool. That is expected and by design; it is installed only with the Sandbox option and is not hidden. Without it, Sandbox
  would open an ordinary administrator window and PSADT would not run as SYSTEM.

## Could the SYSTEM-window technique be misused on a host?

Threat model, stated plainly. Getting a SYSTEM shell on a Windows host needs **local administrator rights** (or a separate privilege-escalation exploit,
which this has nothing to do with). Someone with admin can already do it with `schtasks /ru SYSTEM`, a service, PsExec, NSudo or any of many public scripts that use
the same calls (`DuplicateTokenEx`, `CreateProcessAsUser`). **`start-system-shell.ps1` gives no capability beyond what an administrator already has**, and a
person who knows the technique does not need our file. A standard user cannot use it: it must start as SYSTEM and needs privileges (`SeTcb` and others) that a
standard user does not hold. On a host nothing runs it automatically, and the app never runs it there.

So the controls that matter are host-level, and belong to security operations rather than to this app:

- **Keep local administrator rights rare and visible:** LAPS, just-in-time or privileged access, MFA and tiering for admin accounts.
- **Detect the technique, not our file** (the file is legitimately present on pilot devices): a SYSTEM scheduled task created and run at once (Event 4698); PowerShell
  script block logging (Event 4104) showing `Add-Type` code that imports token APIs; a SYSTEM process started into an interactive user session. The task this feature
  creates is named `AppTestSystemShell` and should exist only inside a sandbox, so seeing it on a host is a clear signal.
- **PowerShell Constrained Language Mode through WDAC** blocks `Add-Type`, and with it scripts like this one. Trade-off: the sandbox script needs `Add-Type` and the
  sandbox inherits the host's policy, so test it on a pilot device first, or exempt the sandbox's script path (`C:\AppTestScripts`).
- **A path rule** (AppLocker or WDAC) that denies scripts from the Sandbox folders under `ProgramData` on the host and allows `C:\AppTestScripts` (the path it runs from
  inside the sandbox) is a cheap extra layer. Test it too, for the same reason.
- Keep the pilot to named devices and a small group. Later, once the script is code-signed, allow only the signed copy.

What the sandbox itself adds is the reverse protection: whatever runs as SYSTEM in there is in a throwaway VM with no network and nothing writable on the host except one results folder.

## Not done yet, and known limits

- The MSI and the app are **not code-signed**, so SmartScreen will warn. Signing is planned.
- `start-system-shell.ps1` has **not yet been tested against Defender or other EDR**.
- A review of the sign-in handling and of what reaches the logs is still to do (the token is in memory only, and tenant and client IDs are masked in logs).
- Windows Sandbox support is experimental, and the new installer and Sandbox checks of this version have not yet been tried on a real device. Each function has been tested on its own; the full flow has not yet been tested end to end.
- The first run after upgrading from an older build shows a one-time "Sandbox start file was changed" dialog, because the old file lacks the new settings. **Fix it** updates it.

## Reporting a problem

See [Reporting a problem](../README.md#reporting-a-problem) in the README. The full change history is in the [README](../README.md#version-history).
