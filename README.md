# Application Manager for Intune

**From installer to Intune, and all the way to Live, in one place.**

[![Support on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/thegigglinglizard)

> [!WARNING]
> # BETA
> **Application Manager for Intune is currently in beta.** Some features are still being tested, so try new
> versions with a DEV group or on a test tenant first.
>
> The installer and binaries are not code-signed yet, so Windows SmartScreen may warn you when you run the MSI.
>
> **What has and has not been tested.** Each individual function has been tested and works. The **full flow end to end** (for example
> Windows Sandbox test, build, push to Intune, then promote through DEV, UAT and Live) has **not yet been tested as one run**. Treat it as a beta
> until it has.
>
> Feedback and bug reports are welcome as [issues](https://github.com/Yreawl/Intune-App-Manager/issues).

Application Manager for Intune takes the repetitive work out of application packaging. Point it at an
installer and it builds a consistent, ready-to-deploy PSAppDeployToolkit package, uploads it to Intune,
then helps you look after it for the rest of its life.

- **Package in minutes.** Vendor, name and version are picked up for you, and every app is built to the same
  standard. Preview before anything is written, and fine-tune the deployment script when an app needs it.
- **Big apps welcome.** Pick the installer straight from inside a WIM, without administrator rights.
- **Straight from the Store.** Search the Microsoft Store, then download, package and upload the app with its
  dependencies and logo.
- **New versions made easy.** Copy a package, drop in the new binary and see what changed.
- **Restarts handled politely.** Let users defer, then restart on a countdown.
- **Publish without the clicking.** Upload straight to Intune, assign to your DEV group,
  and get a duplicate check before you add the same version twice.
- **Update with confidence.** Swap in a new installer, edit and repackage, then replace the content of the
  existing app. Its assignments stay where they are.
- **Modernise older packages.** Bring them up to PSAppDeployToolkit 4.1.8, leaving the original untouched.
- **Promote with control.** Move apps from DEV to UAT to Live, in order, with the right group at each step.
  Install results are in front of you, failing apps are held back, and UAT can be sent back to DEV.
- **Tidy as you go.** Clear older versions' assignments and remove the ones nobody gets any more.
- **See where you are.** Stage lights, an upload progress bar and log files show what happened and what
  needs you.

Less hand-building, fewer mistakes, and packages your whole team can recognise.

## Why

I have wanted to simplify application management for years, since the days of SCCM. I knew most of it could be
done with PowerShell, but scripts alone are hard to hand to a team and easy to get subtly different. I wanted a
nice, simple interface that anyone can use to keep packages consistent and to look after an app's whole
lifecycle: package it, publish it, update it and promote it, all in one place.

Any decent admin can build an app, and that was never the question. This tool saves the time spent on the
grunt work: the same folder structure, script tweaks, upload steps and chasing of an app from test to live.
There will always be apps that need more advanced, hands-on work. It is not meant to replace that skill. It
takes care of the routine so your time goes on the apps that need you.

## About

Application Manager for Intune is a standalone WinUI 3 app that
packages applications for Microsoft Intune with PSAppDeployToolkit and manages them afterwards.

## Security information for reviewers

If a security or operations team has to approve this tool, give them **[docs/SECOPS.md](docs/SECOPS.md)**. It lists what the app and the installer do, what they connect to (Microsoft Graph, and little else), the permissions asked for, what is checked (PowerShell module hashes, the packaging tool's signature, Store package digests), how the optional Windows Sandbox feature is locked down, what security tools may flag and why (`start-system-shell.ps1`), and what is not done yet (code signing, and an EDR test). It sends no telemetry and uses no client secret.

## What it does

The tabs are **Create**, **Copy**, **Update** and **Manage**. On **Create**, the **App type** box chooses
**Standard App**, which builds a package from an installer, or [Store App](#store-app), which builds one from the
Microsoft Store; the form changes to match. [Copy](#copy) makes a new version of a package you have;
[Update](#update) reworks one you already have; [Manage](#promote) moves apps from DEV to UAT to Live. See
[Version history](#version-history) for what changed when.

![The Create tab with Standard App: choose a source folder and installer, check the details, then build the package](docs/images/new-app.png)

<details>
<summary>More screens: Store App, Update, Manage</summary>

![Create with Store App](docs/images/store-app.png)
![The Update tab](docs/images/update-existing.png)
![The Manage tab](docs/images/promote.png)

</details>

*The screenshots were taken before the tabs were renamed, so they show the old tab names.*

- Pick a source folder and installer (EXE, MSI, or a
  [WIM](#wim-files)); Store packages have the [Store App](#store-app) type. The app starts with none selected
- Save target settings in `%APPDATA%\Intune-AppBuilderUI\Settings.json` (tenant and client ID encrypted)
- Detect vendor, product name and version, all editable
- Preview without writing anything, then build `<root>\<target>\<vendor>\<product>\<version>` and the
  `.intunewin` package
- **Requires restart**: the user can defer the install (3 times by default) and is not asked again for 4
  hours. After installing, a restart
  prompt counts down (2 hours by default; the last 10 minutes cannot be hidden), then restarts. With nobody
  logged on, no restart is forced. A deferred install returns code 1602, which Intune shows as failed
  until it is retried
- Pause before packaging so you can edit the PSADT script (VS Code, or Notepad), then **Build intunewin**

## WIM files

For a large app supplied as a `.wim` in the source folder, choose it as the installer, then the MSI or EXE
inside it. Only that file is extracted, to a temporary folder, to read the app's details. This uses
[7-Zip](https://www.7-zip.org); no administrator rights are needed.

If the details cannot be read (or 7-Zip is not installed), type the path of the MSI or EXE inside the WIM,
such as `Setup\setup.exe`, and fill in the form. The script is built the same way. Check a typed path
carefully if the WIM could not be listed. A typed-in or unread installer usually gets the placeholder
detection rule.

The WIM is packaged in `Files`. The script mounts it in pre-install to a folder under `%ProgramData%` with a
7-character name, such as `%ProgramData%\AB1F3C9` (Windows will not mount it under `Files`), installs from
there, and dismounts in post-install (also if the install fails). It must be a system install and a
single-image WIM. Uninstall is by product name, as for other apps, and does not mount the WIM. 7-Zip is not
needed on the device.

## Building the package

The `.intunewin` is built in a local temporary folder, uploaded from there, and then copied to the app's
`Package` folder, even if the upload failed. The temporary folder's drive needs free space of about twice the
source size.

## Very large apps

When **Create** (Standard App) uploads a source folder over 10 GB, **Use dummy** is offered beside **Build intunewin**.
Very large uploads can fail; with it ticked:

1. The app is created with a dummy package: an untouched PSADT template.
2. That package is replaced with the real one.
3. Only then is the app assigned.

If step 2 fails, the app is left unassigned and may still have the dummy package: do not promote it, and
replace the package file by hand in the Intune portal. A popup with an OK button tells you when this happens.

**Expect to finish some by hand.** An upload that takes too long can still fail, even with **Use dummy**.
Then replace the package file on the dummy app in the Intune portal, with the `.intunewin` from the app's
`Package` folder, and assign the app yourself.

## Store app

On the **Create** tab, choose **Store App** in the **App type** box. It searches the Microsoft Store, then downloads the chosen app and its framework
dependencies for x64, arm64 or x86, packages it and, if ticked, uploads it. It uses Microsoft's Store and
Windows Update services directly. Win32 Store listings cannot be downloaded.

Downloading needs `storeedgefd.dsx.mp.microsoft.com`, `fe3.delivery.mp.microsoft.com` and the
`*.delivery.mp.microsoft.com` download servers. `displaycatalog.mp.microsoft.com` is only a fallback, so a
network that blocks it still works.

- Intune shows the Store listing's name. Detection and uninstall use the package's own name.
- Tick **System**, **User** or both. Both makes two apps; the user one's name ends in `-user`.
- There is no pause to edit the script. To change it afterwards, use **Update**.
- When uploading, the package's logo is saved to the icons folder, unless an image there already has the app's
  or vendor's name (`<app name>-user.png` for the user app).

## Import from an earlier version

When a new package is prepared, the target root is searched for earlier packages of the same app, matched on
the **app name only** (a different vendor, or a folder layout that does not follow the root's, does not hide
one). PSAppDeployToolkit 3 packages are included. When uploading, apps in Intune with the same name are
offered too. **Import from an earlier version** shows the offer again, and **Import from a folder instead**
picks a package by hand. It is also offered after **Create as PSADT 4.1.8** on the Copy tab, for an older version 4 package,
as the older version's steps.

You choose the package and the Intune app, then see everything that could be brought over, as tick boxes
under headings. Nothing is changed unless it is ticked and you press **Import ticked**.

- **Steps:** each phase under a `Perform ... tasks here` line, side by side with the new script's, plus
  custom functions the new script lacks. The installer file name, version, MSI product code and WIM mount
  folder are updated. A phase starts unticked if the installer type changed, or if it would remove lines the
  new script already has, such as a WIM mount or restart prompt.
- **Install details:** settings of the install session that the steps do not cover, such as
  `AppProcessesToClose` and the exit codes. `RequireAdmin` starts unticked, as it follows the install
  context you chose. For a PSADT 3 package, the install and uninstall commands are shown for you to check.
- **Files:** SupportFiles and extra files in `Files` that the new package lacks (never overwriting), and,
  unticked, differing `Assets` and edited `Config` and `Strings` files (the new ones are kept in
  `Documentation\import-backup`).
- **Intune settings** (from the app in Intune): description, detection rule, requirements, return codes and
  logo. The detection rule starts unticked if it uses an MSI product code. The install context is only a
  note, as it has to match the script. Requirements, return codes and the logo are not tested yet.
- **Things to check:** lines still naming the old version, files missing from the new `Files`, and changes
  elsewhere in the old script, which are not carried over.
- The script as it was is saved in `Documentation`.
- PSAppDeployToolkit 3 steps are not translated: they are added as comments for you to rewrite.

## Copy

The **Copy** tab makes a brand new app from the details of one you already have, without leaving the tab. It
never replaces an existing app (use **Update** for that). The new package goes in a new folder; the original is
not changed.

1. Choose the PSADT folder to copy. A folder on an older toolkit (including version 3) cannot be copied as it
   is: **Create as PSADT 4.1.8** builds it as a new app in the target settings' folder structure
   (`<root>\<target>\<vendor>\<product>\<version>`), from a fresh template, with its installer files,
   SupportFiles and silent install arguments (read from the old script where it has them). The details are
   editable. For a version 4 package its steps are then offered as in **Import from an earlier version**.
2. For a folder already on 4.1.8, choose the folder with the new installer, then the installer. Vendor, product
   name and version are read from it. A new version is required, and anything different from the original is
   shown in red. If the original's `Files` folder holds more than its installer (licence files, configs,
   helpers), they are offered as tick boxes, and only what is ticked is copied. Large items start unticked.
   The copy has the PSADT files, the new `Files` and the new details, with the installer's name changed in the
   script.
3. Either way, the new folder then appears below. **Open in VS Code** to check the script, then
   **Build package** makes the `.intunewin`.
4. **Create as new app in Intune** is ticked by default (once Intune is set up). Ticked, **Build package** goes on
   to create a new app named `DEV: <product> (<version>)`, after you confirm. Intune is searched first: if an app
   already has that name, you are asked whether to use it with ` PSADT 4.1.8` added (then ` 2`, ` 3`...), and
   nothing existing is changed. The app is assigned only when its detection rule is real (an MSI product code);
   otherwise set one in Intune. Unticked, only the `.intunewin` is built.
## Update

The **Update** tab works on a package you already have.

Update works on packages already on PSAppDeployToolkit 4.1.8 or later. A folder on an older toolkit (including
version 3, `Deploy-Application.ps1`) is refused here: bring it up to 4.1.8 from the **Copy** tab.
Replacing a version 3 app in Intune also changes its setup file and install and uninstall commands.

1. Choose the PSADT folder, or the app folder that holds it in `Source`. The vendor, name and version
   are read from the script.
2. With Intune set up, the app is looked up. One exact match (name, version, publisher) is selected for
   you; otherwise choose it, or **Do not upload**.
3. **Update binary** copies the contents of a folder you choose into `Files`, after you confirm. Files with the
   same name are replaced, and **everything else in `Files` is left alone**. Any other files (the old installer,
   for one, and supplementary files) are listed in the dialog with tick boxes, all unticked: tick one to remove
   it from the package, so the `.intunewin` does not grow. A removed file is kept only in `Files.previous`, the
   old `Files` folder kept beside the PSADT folder as `<name> Files.previous`. The new installer's vendor,
   product name and version must be the package's own; if they differ, the update is refused and you are
   pointed to the **Copy** tab (a detail the installer does not state is not a difference). You are told if
   the script names old files the new folder does not have; the script is not changed for you.
4. **Open in VS Code** to edit, then **Regenerate**. The new `.intunewin` goes in the `Package` folder
   beside the PSADT folder; the old one is kept as `*.previous.intunewin`.
5. After you confirm, the package of the existing Intune app is **replaced**. The confirmation lists its
   assignments. Assignments and detection rules are not changed; a changed script version also updates
   the app's version in Intune. Apps not packaged by PSADT are refused, unless you press **Force update**.
6. **Force update** appears when the chosen Intune app was packaged around something other than PSADT. It
   builds the package, then, after you confirm, replaces the app's package and changes its setup file and
   install and uninstall commands to PSADT's. The confirmation shows the old and new commands. If the
   commands cannot be changed, the old package is put back.

## Promote

The **Manage** tab moves apps DEV to UAT to Live, in that order. A UAT app can also go back to DEV; once
Live, an app stays Live.

- **Find apps** lists the Win32 apps named `DEV: ` or `UAT: `, with the versions of the same app at each
  stage.
- Promoting needs a group. Groups are offered when their name holds the stage's setting (**UAT group name
  pattern** or **Live group name pattern**) and the app's name. The setting is usually a prefix, such as
  `APP-UAT-`; `*` separates parts. Case, spaces, punctuation and extra text such as versions are ignored.
  When none is found, the name expected is shown. **Refresh** reads the groups again, for one just made.
- The app is assigned to the group as Available, then renamed: `DEV: ` becomes `UAT: `, and `UAT: ` is
  removed for Live. The confirmation offers, unticked, to remove the previous stage's group: the DEV group
  from settings, or groups matching the UAT pattern.
- If lower versions of the same app are still assigned, their assignments are listed, unticked, for removal.
- With three or more versions, if the oldest has no assignments (or none after the removals you ticked),
  you are offered, unticked, to delete it from Intune. Deleting cannot be undone.
- The app's install counts at its current stage are shown. **Promotion is disabled when more devices have
  failed than installed**, and checked again as you promote. If the counts cannot be read, you are told and
  promotion is allowed. Intune's reporting can lag behind devices.
- **Back to DEV** renames `UAT: ` to `DEV: `. It offers, unticked, to remove the UAT groups, and to assign
  the DEV group from settings if it is not already assigned. Install failures do not stop it.
- An app with the placeholder detection rule cannot be promoted. Neither can one with no assignments, such as
  an app left unassigned after **Use dummy**: assign it in Intune once its package is right.
- The app registration must be allowed to read groups (`Group.Read.All`).
- **Create groups**: when no group is found and this is ticked, promoting first creates the expected group
  (a security group, named as shown) and assigns it. This needs `Group.ReadWrite.All`, and is not tested yet.
  If the group cannot be created, nothing is changed.

## Sign-in

You sign in through the browser once, and it is kept while the app is open. The app does not sign in at
launch: the browser opens the first time you do something that needs Intune, such as searching for an app,
uploading or promoting. Building a package without uploading never asks. An expired token is
refreshed silently where possible. **Test connection** always signs in afresh. The token stays in memory
and is gone when the app closes.
Each upload or package replacement starts with a renewed token, and a long one renews it again as it goes.

## Logs

Everything in the output box, every error (with where it happened), PowerShell warnings and upload progress
are logged to `C:\ProgramData\T.G.L\Application Manager for Intune\Logs`, one file per user per day,
kept for 30 days. **Open logs** under the output box shows the folder. Tokens are removed and the tenant and
client ID are masked. Other users of the computer may be able to read these files, which include app names
and folder paths.

## Reporting a problem

Raise an [issue](https://github.com/Yreawl/Intune-App-Manager/issues) and say what you did, what you
expected and what happened. Where you can, attach the log file from the day it happened: press **Open logs**,
or find it in `C:\ProgramData\T.G.L\Application Manager for Intune\Logs`. It has the full error and where
it happened. Tokens are removed and the tenant and client ID are masked, but the log still has app names and
folder paths, so read it first and take out anything you do not want to share.

## Progress

While a package is sent to Intune, a bar shows the chunk being uploaded. It moves without a percentage
while signing in, preparing, and waiting for Intune to process the file. The message says whether it is
still signing in or the upload is in progress.

Lights above the output show each stage of a build: **Checks**, **Prepare**, **Your edits**,
**Package** and, when uploading, **Upload**. Amber is not started, flashing amber is in progress (or
waiting for you), green is complete and red is an error.

## MSI packages

The app reads the MSI's tables directly. Nothing is installed or run.

- **Install type:** shows the authored scope (`ALLUSERS`) and whether admin rights may be needed.
  **Install in user context** is ticked only for a per-user MSI that needs no admin rights.
- **Silent arguments:** PSADT already installs silently. A system-context MSI gets `ALLUSERS=1` by
  default and a user-context one gets nothing extra. Arguments you type are kept as they are.
  User context also sets `RequireAdmin = $false` in the PSADT script.
- **Detection rule:** a "version or later" file rule for each program a shortcut points at, then the
  product code, then a placeholder. With several programs you must choose one. Shortcuts to files with
  no version, or in folders only known at install time, are not offered; per-user folders are offered
  only in user context.
- **Installer options:** choosing an MSI opens a window of the options it offers on its own install pages (tick boxes,
  radio buttons and text fields, with the installer's wording). **Use these** writes the chosen ones into the silent arguments;
  an option that is on by default and unticked is written as `NAME=""`. The **Installer options...** button opens it again.
  The MSI has no list of its options, so this reads its dialog tables: options with no page of their own, feature choices
  (`ADDLOCAL`) and EXE installers are not covered.- **Prerequisites:** likely requirements such as .NET or Visual C++ are listed in the output and saved
  as `Documentation\MSI prerequisites.txt`. These are hints: custom actions and bootstrappers are not
  examined.

## Detection rules from Intune

When **Upload to Intune** is ticked and the installer gives no rule (an EXE, for example), a dialog
searches Intune for apps with a similar name. It only reads.

- Choose an app to copy its detection rules. If a rule holds that app's version, you can have it changed
  to the new version. Check copied product codes and scripts, which often belong to one version only.
- Tick **Brand new app** to use the placeholder rule. A placeholder app is never assigned.

## Description and duplicates

With **Upload to Intune** ticked you can type a description, or copy one from a similar app in Intune.
Before building, the app checks Intune for the same product name and version (`DEV:` copies included)
and asks before creating another.

## Icons

Icons apply when **Upload to Intune** is ticked. The icons location is `<root>\Icons` unless you set
**Icons location** in the settings.

1. A `.png` or `.jpg` there named after the product, otherwise the vendor, is used.
2. If there is none, the largest icon in an EXE or MSI is shown on the form, and **Build package**
   saves it there as `<product>.png`. Existing images are never overwritten.
3. If neither has one, **Choose icon** picks a `.png` or `.jpg` and copies it there, named after the
   product.

Icons are saved at the size stored in the installer; the app warns below 128 px. A setup EXE may carry
the installer maker's icon, so check it on the form. Store packages use their own logo; other types have no extraction.

## Package look: colour and images

Two **Target settings** set how every new package looks. **Accent colour** is the colour of the package's windows
(`FluentAccentColor` in `Config\config.psd1`): type a hex value or use **Pick colour**; the default is `#DF0030`.
**Template images folder** is where the template's `.png` images come from (the PSADT `Assets` files, such as the logo and banner):
**Browse** to choose, or leave it empty to use `Template\Assets` under the target root. Save settings to keep them.

## Testing in Windows Sandbox (experimental)

> **Experimental.** This feature is new, has had little testing, and may change or misbehave. The installer's Sandbox tick box, the
> **Test in Windows Sandbox** button and the scripts that run inside Sandbox are all part of it. Use it on a test PC, and treat what
> it shows as a guide, not proof, until you have also tried the package on a real test device.

This needs Windows Pro, Enterprise or Education with virtualization on, and an all-users install of the app with
**Also turn on Windows Sandbox** ticked (or `ENABLESANDBOX=1`), then a restart. Without that, the button is not shown.
On a Windows 365 Cloud PC it needs an Enterprise Cloud PC with at least 4 vCPUs (nested virtualization); this has not been tried.

1. On **Create**, fill in the form and click **Test in Windows Sandbox** (beside **Build package**). The package is built into
   `C:\ProgramData\T.G.L\Application Manager for Intune\SandboxTest\package\<vendor product version>`, not its real folder.
2. Windows Sandbox starts (not again if it is open) and the test folder opens in VS Code. A PowerShell window opens in the
   package folder running as **SYSTEM**, as Intune runs it (check with `whoami`).
3. In the SYSTEM window, go to the package's `Source` folder (it starts there when it is the only package in the test folder:
   `C:\AppTestPackage\<vendor product version>\Source`) and run the full PSADT command:
   `.\Invoke-AppDeployToolkit.ps1 -DeploymentType Install -DeployMode Interactive`, then the same with `-DeploymentType Uninstall`.
4. To fix something, edit the files in the test folder on your PC and run it again. Nothing in Sandbox is kept.
5. When it works, close Sandbox and click **Continue**. The tested package replaces the one in its real folder and the usual
   edit pause, build and upload follow. **Cancel** deletes the test copy and leaves the real folder alone. **Start Windows
   Sandbox** starts it again if you closed it.

The installer makes the folders, the editable scripts (in `SandboxTest\scripts`; edit them to change what the sandbox does, except `start-system-shell.ps1`, which the app checks against its shipped copy at every start and puts back if it was changed) and the
**IntuneAppManagerUsers** group that lets ordinary users edit them. Removing the app can turn Sandbox off again and remove all of
this (the **Remove configurations** tick box on the remove page). The Sandbox has no network.

**For security reviewers: the SYSTEM window.** To test as Intune runs a package, the Sandbox start-up script
`start-system-shell.ps1` (in `SandboxTest\scripts` on the host) opens a PowerShell window **as SYSTEM** inside the sandbox. It does
what `PsExec -s -i` does: a one-off scheduled task runs the script as SYSTEM, which duplicates SYSTEM's token and starts PowerShell
in the signed-in session (`DuplicateTokenEx`, `CreateProcessAsUser`). It runs only inside Windows Sandbox, a throwaway VM with no
network, whose user is already an administrator, and nothing is kept. It never runs on the host. But the **file** is on the host,
and security tools that scan files may report it as a SYSTEM-token tool. That is expected and by design: it is called out here,
not hidden, changed or restricted. It is installed only with the Sandbox option, and removing the option or the app removes it.
## Prerequisites

The app checks for these and offers to get them:

- `PSAppDeployToolkit` 4.1.8 (Windows PowerShell module)
- `IntuneWinAppUtil.exe`
- `IntuneWin32App` 1.5.0 (optional, only for uploading). Without it the app still builds, and the upload
  settings and **Upload to Intune** are unavailable

Both modules are fixed at those versions. If a newer one is installed too, the app uses the fixed version
and warns. If only a newer one is installed, it is used, with a warning and a button to install the fixed one.
Older versions are not used.

## Create the app registration in Entra ID

Everything that talks to Intune needs an app registration. It is set up once per tenant, by someone who can
register apps and grant admin consent.

1. In the [Microsoft Entra admin center](https://entra.microsoft.com), go to **App registrations** and
   choose **New registration**.
2. Name it, for example `Application Manager for Intune`. Keep **Accounts in this organizational directory
   only**, then **Register**.
3. Under **Authentication**, add a platform: **Mobile and desktop applications**, with the redirect URI
   `http://localhost` (type it as a custom URI).
4. On the same page, set **Allow public client flows** to **Yes** and save.
5. Under **API permissions**, choose **Add a permission**, **Microsoft Graph**, **Delegated permissions**, and
   add:

   | Permission | Why |
   | --- | --- |
   | `DeviceManagementApps.ReadWrite.All` | Read, create, update and assign apps |
   | `DeviceManagementConfiguration.ReadWrite.All` | Requested by the IntuneWin32App sign-in |
   | `DeviceManagementRBAC.Read.All` | Requested by the IntuneWin32App sign-in |
   | `Group.Read.All` | Find groups, for assigning and **Manage** |
   | `offline_access` | Keep a long upload signed in |

6. Choose **Grant admin consent** and check each permission shows as granted.
7. From **Overview**, copy the **Application (client) ID** and **Directory (tenant) ID** into the app's
   **Target settings**, save, then press **Test connection**.

No client secret or certificate is needed: you sign in as yourself in the browser, so your account also
needs an Intune role that can manage apps.

## Upload to Intune

After building, the output lists the app details, requirements and detection rule, for adding the app
by hand. **Upload to Intune** appears once **Test connection** has passed for the tenant and client ID. Until
then everything else that talks to Intune is hidden too: the **Manage** tab, the group settings, searching
Intune on **Update**, and the Intune side of **Import**.
Tick it to create a new app after building; its name is prefixed `DEV: `. It needs the `IntuneWin32App` module and
an [app registration](#create-the-app-registration-in-entra-id) (tenant ID and client ID in settings; **Test connection** checks the sign-in). The app is only assigned if you name a group
and the detection rule is real (not the placeholder). The app's icon is included (see [Icons](#icons)), and
`<root>\Template\OOBEComplete.ps1` is added as a requirement when present.

**List dependencies** (shown when uploading) lists your Win32 apps with a search box and tick boxes. For now they are only
listed: the choice is written to `Documentation\Dependencies.txt` in the package and the log, and no dependency links are
created between apps in Intune. The choice is cleared when you pick another installer.

The new app's **Owner** is the signed-in person's display name, or the user name if there is none. The PSADT
script author is the same.

Once saved or tested, the tenant and client ID show only their first 6 characters; **Change** replaces
one. Both are encrypted in the settings file, so only the same user on the same computer can read them.

## What if...

An idea for later. It is not built, and it is not part of the app today.

What if an AI agent, set up with care and given only the access it needs, could test a package on a separate
test device for you? In outline:

- It installs the package on the test device in the system context, the way Intune does.
- It checks the install really worked: a clean exit, nothing worrying in the logs, and the app is there.
- It watches what the install changed (files, registry keys, the Add/Remove Programs entry, the MSI product
  code) and suggests a **detection rule** from that, in place of a placeholder.
- It uninstalls, checks nothing was left behind, and puts the device back as it was.

The detection rule is the part I would most like help with. It is easy to get wrong by hand, and a poor rule is a
classic reason an app keeps reinstalling or never shows as installed. Today the app reads rules from Intune or
takes an MSI's product code, and sometimes all it can offer is a placeholder.

It would only work with guard rails:

- A disposable test device: a virtual machine, Windows Sandbox, or a test PC kept apart from production.
- A person who approves each step, and who checks a suggested rule before it is used.
- A way to undo everything afterwards.

It would also not replace a pilot group. A test device is not enrolled in your tenant, so it cannot check
requirement rules, assignments or dependencies. The aim is to catch the obvious problems sooner, not to
skip the real test.

## Version history

### 1.1.1.26

The first full release of the beta. It includes everything from the 1.1.1.25 test build, which was never released. It is still a beta: each function has been tested, but the full flow from end to end has not yet been tested as one run. The Windows Sandbox features in it (installer tick box, test button, scripts) are experimental.

- **Changed:** the Start menu shortcut for Windows Sandbox is now called **Application Manager for Intune - Sandbox** (it was **Test a package in Windows Sandbox**; an upgrade removes the old one).
- **Added:** [security information for reviewers](docs/SECOPS.md): what the app and installer do, connect to, check and do not do yet.

- **Security:** the app writes the whole Windows Sandbox start file itself (network, clipboard, microphone, camera, printers and GPU all off; only the memory can be set, 2048 to 16384 MB), checks the shared copy before use and stays off until a changed one is fixed; PowerShell modules are checked against a pinned SHA-256 after install; the packaging tool must be signed by exactly Microsoft Corporation.
- **Security:** the Sandbox test folders are checked for unexpected items (links, extra files) before Sandbox starts, and the uninstaller deletes them without ever following a link.
- **Uninstall:** removes the PowerShell modules the installer itself put there (the exact versions, nothing else), with a tick box on the remove page; `REMOVEMODULES=0` keeps them.

- **Fixed:** installing over a copy of the app that was running could leave files to be deleted at the next restart, so the app would not
  start and showed "You must install .NET Desktop Runtime to run this application". The installer now closes the app first (asking when it has
  a screen, without asking when quiet) and removes an older copy only after the new files are written. **Repair** fixes an install that is already damaged.
- **Changed:** the search for earlier packages is much faster on a network share. Each folder is listed once instead of being probed
  five times, and the first levels of the target root are searched side by side. The same packages are found.
- **Added (experimental):** [Windows Sandbox testing](#testing-in-windows-sandbox-experimental) in the app. A **Test in Windows Sandbox** button beside
  **Build package** (shown when the installer has set Windows Sandbox up) builds the package into the **Windows Sandbox Test**
  folder, starts Sandbox if it is not open and opens the test folder in VS Code. A window explains the steps. Sandbox opens a
  PowerShell that really runs as SYSTEM, in the package folder, where you run PSADT's own
  `.\Invoke-AppDeployToolkit.ps1 -DeploymentType Install -DeployMode Interactive` (no helper commands). **Continue** puts the tested package in its real folder; **Cancel** throws the test copy away.
- **Added:** [Installer options](#msi-packages) for an MSI. Choosing an MSI opens a window of the options it offers on its own
  install pages (tick boxes, radio buttons and text fields, in the installer's own words); the ones you choose are written into the
  silent install arguments, such as `ENABLESANDBOX=1`. Options on removal, repair and maintenance pages and the engine's own
  properties are left out. The **Installer options...** button opens it again.
- **Added:** two Target settings, the [accent colour](#package-look-colour-and-images) of the package windows (colour picker and hex box,
  written to `FluentAccentColor` in each package's `Config\config.psd1`, default #DF0030) and the **template images folder**
  (empty keeps using `Template\Assets` under the target root). Both were fixed in the program before.
- **Changed:** **Select dependencies** is now **List dependencies**: the chosen apps are written to `Documentation\Dependencies.txt` and the log, and no dependency links are created in Intune. The **Install dependencies automatically** box is gone.
- **Changed:** on **Copy**, the vendor, product name and version come from the installer (MSI or EXE), not from the PSADT script;
  the script's own values sit in brackets beside each title, for example `Vendor (PSADT: Acme)`, and a box that differs is red.
  For an older PSADT folder, **Choose another folder** takes the installer from a different folder (the old Files folder is still the
  starting point). Only the SupportFiles and the silent install arguments are carried over from the old package.
- **Added:** the search for earlier packages has its own **Earlier versions** light and writes its progress to the log (a count of
  folders searched). A Target setting, **Search for earlier PSADT packages when building**, turns the search on (it is off by default, as it can be
  slow); when on it looks only in the root\target folder. The **Carry over** button always searches the whole target root.
- **Changed:** on **Manage**, a group fits when it holds every word of the group pattern and the app name, in any order and
  anywhere in its name (so `CG-APP-UAT` finds `CG-APP-UAT-App Name and extras` and `CG-APP-App Name extras UAT`). Spaces and
  punctuation are still ignored.
- **Added (experimental):** installer, with Sandbox: the **IntuneAppManagerUsers** local group (Users is its first member; an enterprise can swap in
  its own accounts), the Sandbox test folders and editable scripts under `C:\ProgramData\T.G.L\Application Manager for Intune\SandboxTest`,
  and a **Test a package in Windows Sandbox** shortcut. Both Start menu shortcuts sit in one **Application Manager for Intune** folder.
- **Added:** on removal the installer undoes what it did: **Also turn off Windows Sandbox** (only if this installer turned it on) and
  **Remove configurations** (the Sandbox test folders, even edited ones, and the group). Both are on by default, so Windows' own
  Uninstall, which uses the basic interface and shows no pages, does it too. Choose **Modify** to untick them, or pass
  `REMOVESANDBOX=0` and/or `REMOVECONFIG=0`. The Modify button is back.
- **Changed:** the Sandbox tick box greys out on Windows Home and when virtualization is off in the BIOS, and comes back when
  Everyone is chosen again. A restart that is needed (turning Sandbox on or off) ends in Windows' own prompt for the basic and full
  interfaces; only a quiet `/qn` install or removal stays silent and ends with 3010. No PowerShell windows flash during the install.
- **Fixed:** removing the app turned Sandbox off only after deleting the note that says this installer turned it on, so Sandbox
  was always left on. **Continue** after a Sandbox test failed with a thread error (0x8001010E). Installer errors 2732 (the
  virtualization check) and 1603 (group description over the 48-character limit); the registry values the installer writes were wiped by
  the Sandbox step.
### 1.1.1.24

- **Added:** an optional **Windows Sandbox** switch in the installer, for trying packages. It is a tick box on the
  scope page (Everyone only, and not on Windows Home), or `ENABLESANDBOX=1` for a silent install. It turns on the
  Windows Sandbox feature; a restart finishes it. It is not undone when the app is removed. The app does not
  use Sandbox yet.
- **Added:** when a restart is needed to finish turning on Windows Sandbox, the install ends with **3010** (restart
  required), and with 0 once Sandbox is in place. A quiet install never restarts the computer by itself, and
  Intune treats 3010 as a soft restart.
- **Not yet:** the tick box does not grey out when Windows cannot run Sandbox (virtualization off in the BIOS, or
  a virtual machine), and a silent `ENABLESANDBOX=1` on such a PC still ends with 3010.
- **Added to this page:** a **What if...** section.

### 1.1.1.23

- **Changed:** **Update binary** copies the new files into `Files`, replacing files of the same name, and leaves
  every other file alone. Those other files (the old installer, for one) are listed with unticked boxes: tick
  one to remove it from the package, and it stays in `Files.previous`. An installer with a different vendor,
  product name or version is refused (use **Copy**).
- **Changed:** the app no longer signs in to Intune when it starts. The browser opens the first time an action
  needs Intune, and the sign-in is then reused.
- **Changed:** the tabs are now **Create**, **Copy**, **Update** and **Manage**. **New app** and **Store app** are
  one tab, **Create**, with an **App type** box (Standard App or Store App); **Promote** is now **Manage**.
- Added when the MSI was replaced, under the same number: **Update existing** is now **Update**, and **Copy** is
  its own tab. Copy still needs a new installer, and offers the original's other files from `Files`.
- Added when the MSI was replaced: everything that talks to Intune (the **Promote** tab and the group settings,
  as well as upload) stays hidden until the tenant ID and app registration are set up and **Test connection**
  has passed.
- **Import from an earlier version** replaces the steps offer on **New app**: it finds earlier packages of the
  same app under the root by app name only (PSADT 3 included), and, when uploading, the same-named app in
  Intune. Steps, install-session settings, custom functions, files and Intune settings are tick boxes, and
  nothing is changed unless ticked. See [Import from an earlier version](#import-from-an-earlier-version).
- **Force update** on **Update** for an Intune app packaged around something other than PSADT: it
  replaces the package and changes its commands to PSADT's, after showing the old and new ones.
- **Create groups** tick box on **Promote**: creates the expected group when none is found. Needs
  `Group.ReadWrite.All`; not tested yet.
- **Use dummy:** if replacing the dummy package fails, a popup says to replace it by hand in the Intune portal.
- **Promote:** an app with no assignments cannot be promoted, so an unfinished dummy app cannot go forward.
- **Changed:** new apps get an **Owner** only; **Developer** is no longer set.
- Fixed a crash in the steps offer on scripts without separator lines.

### 1.1.1.22

- Added when the MSI was replaced, under the same number: steps from an older version can be carried into a
  new one, with a preview first.
- Added when the MSI was replaced: Store app downloads no longer need the Store catalogue server, which some
  networks block.
- **Store app** tab: search the Microsoft Store, download an app with its dependencies, package it and upload
  it, for system, user or both.
- Store packages' logos are used as icons.
- **Create copy** on **Update existing**: a new version in a new folder, from a new binary, with changes shown
  in red.
- **Changed:** WIM installs mount to a 7-character folder under `%ProgramData%`, as Windows will not mount
  under `Files`. Existing WIM packages are not changed.
- **Changed:** **New app** offers only EXE, MSI and WIM. MSU and AppInstaller files are no longer offered.

### 1.1.1.21

- The `.intunewin` is built in a local temporary folder, uploaded from there, then copied to the `Package`
  folder. This applies to **New app** and **Update existing**.
- **Use dummy**, offered for source folders over 10 GB: the app is created with a small dummy package,
  updated with the real one, then assigned.

### 1.1.1.20

- The Promote tab shows install counts, and blocks promotion when failures outnumber installs.
- **Fixed:** long uploads failed when the sign-in token had to be renewed partway.
- Log files, with an **Open logs** button.
- **Refresh** beside the group list on the Promote tab.
- **Requires restart** for a new app, with deferrals and a restart countdown.
- **Select dependencies** for a new upload.
- **Back to DEV** for UAT apps.
- A WIM can be the installer: pick the MSI or EXE inside it, and the script mounts and dismounts it.
- The output box has a limited height and a scroll bar, and follows the newest line.
- New EXE and MSI packages no longer ignore installer exit codes, so a failed install is reported as
  failed. Existing packages are not changed.

### 1.1.1.19

- Sign-in is kept while the app is open, so you are not asked before every Intune action. If Intune is set
  up and tested, you sign in at launch. **Test connection** always signs in afresh.
- The app starts with no source folder selected, instead of the last one used.
- Promotion offers to remove older versions' assignments, and to delete an unassigned oldest version.
- **Update binary** on the Update existing tab replaces a package's `Files` folder.
- The Promote tab shows the group name it expects when none is found.
- Target settings explains how the promotion group names are built.

### 1.1.1.18

- A progress bar for uploads and package replacements, showing the chunk being sent.
- New apps have their Intune **Owner** and **Developer**, and the PSADT script author, set to the signed-in
  person's display name, as in the module. Owner was the company name before.
- The tenant and app registration (client) ID are masked on screen after their first 6 characters once
  saved or tested. **Change** replaces one.
- Both are also encrypted in the settings file (Windows data protection), so only the same user on
  the same computer can read them. An older version of the app cannot read them once encrypted.
- Renamed from Intune App Builder to **Application Manager for Intune**. The company is now T.G.L. It
  upgrades an existing install and keeps its settings.
- **Promote** tab: DEV to UAT to Live, with UAT and Live group patterns in settings.

### 1.1.1.17

- **Update existing** tab: edit a PSADT folder, regenerate the `.intunewin` and, after confirmation,
  replace the package of the matching Intune app.
- **Create as PSADT 4.1.8** (Copy tab) for older folders, including version 3. Update only opens packages already on 4.1.8.

### 1.1.1.16

- Version number only, for test installs. Same features as the final 1.1.1.15 build.

### 1.1.1.15

- MSI installer under `The Giggling Lizard`, for all users (default) or the current user, with uninstall.
  All-users installs also get the PowerShell modules.
- `PSAppDeployToolkit` fixed at 4.1.8 and `IntuneWin32App` at 1.5.0, with a warning for newer versions.
- Stage lights showing build progress.
- Detection rule and description copied from an existing Intune app, and a duplicate check before upload.
- Icons from the icons folder, the installer or a file you choose.

### Before version numbering

- App building with PSADT, script editing before packaging, and Intune upload with a connection test.
- MSI inspection: install type, silent arguments, shortcut detection rules and a prerequisite report.
- Giggling Lizard branding, `DEV: ` prefix on new uploads, and `IntuneWin32App` made optional.

## Requirements

See [REQUIREMENTS.md](REQUIREMENTS.md).

## Support

### Getting help

Raise an [issue](https://github.com/Yreawl/Intune-App-Manager/issues) and say what you did, what you
expected and what happened. Where you can, attach the log file from the day it happened: press **Open logs**,
or find it in `C:\ProgramData\T.G.L\Application Manager for Intune\Logs`. It has the full error and where
it happened. Tokens are removed and the tenant and client ID are masked, but the log still has app names and
folder paths, so read it first and take out anything you do not want to share.

### Supporting the project

[![Support on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/thegigglinglizard)

If you enjoy this you can support it on [Ko-fi](https://ko-fi.com/thegigglinglizard).
