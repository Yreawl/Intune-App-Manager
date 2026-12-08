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
- **Publish without the clicking.** Upload straight to Intune with dependencies, assign to your DEV group,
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

Application Manager for Intune (project name Intune-AppBuilderUI) is a standalone WinUI 3 app that
packages applications for Microsoft Intune with PSAppDeployToolkit and manages them afterwards.

## What it does

The **New app** tab builds a package from an installer; [Store app](#store-app) builds one from the Microsoft
Store; [Update existing](#update-existing) reworks one you already have; [Promote](#promote) moves apps from DEV to UAT to Live. See
[Version history](#version-history) for what changed when.

![The New app tab: choose a source folder and installer, check the details, then build the package](docs/images/new-app.png)

<details>
<summary>More screens: Store app, Update existing, Promote</summary>

![The Store app tab](docs/images/store-app.png)
![The Update existing tab](docs/images/update-existing.png)
![The Promote tab](docs/images/promote.png)

</details>

- Pick a source folder and installer (EXE, MSI, or a
  [WIM](#wim-files)); Store packages have the [Store app](#store-app) tab. The app starts with none selected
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

When **New app** uploads a source folder over 10 GB, **Use dummy** is offered beside **Build intunewin**.
Very large uploads can fail; with it ticked:

1. The app is created with a dummy package: an untouched PSADT template.
2. That package is replaced with the real one.
3. Only then is the app assigned.

If step 2 fails, the app is left unassigned and may still have the dummy package: do not promote it, and
upload the real package from **Update existing**.

**Expect to finish some by hand.** An upload that takes too long can still fail, even with **Use dummy**.
Then replace the package file on the dummy app in the Intune portal, with the `.intunewin` from the app's
`Package` folder, and assign the app yourself.

## Store app

The **Store app** tab searches the Microsoft Store, then downloads the chosen app and its framework
dependencies for x64, arm64 or x86, packages it and, if ticked, uploads it. It uses Microsoft's Store and
Windows Update services directly. Win32 Store listings cannot be downloaded.

Downloading needs `storeedgefd.dsx.mp.microsoft.com`, `fe3.delivery.mp.microsoft.com` and the
`*.delivery.mp.microsoft.com` download servers. `displaycatalog.mp.microsoft.com` is only a fallback, so a
network that blocks it still works.

- Intune shows the Store listing's name. Detection and uninstall use the package's own name.
- Tick **System**, **User** or both. Both makes two apps; the user one's name ends in `-user`.
- There is no pause to edit the script. To change it afterwards, use **Update existing**.
- When uploading, the package's logo is saved to the icons folder, unless an image there already has the app's
  or vendor's name (`<app name>-user.png` for the user app).

## Steps from an older version

When a new package is built and an earlier version of the app sits beside it
(`<root>\<target>\<vendor>\<product>\<version>`), the steps from the newest earlier one are offered at the
pause. **Steps from an older version** picks a different folder, or shows the offer again. It is also
offered after **Update to PSADT 4.1.8** on an older version 4 package.

- Covers what is written under each `Perform ... tasks here` line: pre-install, install, post-install and
  the three uninstall phases, plus SupportFiles the new package does not have.
- The installer file name, version, MSI product code and WIM mount folder are updated to the new ones.
- A preview lists each phase with the new script's steps and the older version's steps side by side. Tick
  the phases you want to bring across and press **Use ticked** to write them. Press **Keep the new script**
  to leave the new script as it is. Nothing is changed until you press **Use ticked**.
- A phase starts unticked if the installer type changed (Install), or if using it would remove lines the new
  script already has, such as a WIM mount or restart prompt. A ticked phase replaces the whole phase.
- Things to check are listed and logged: lines still naming the old version, files missing from the new
  `Files`, and changes elsewhere in the old script, which are not carried over.
- The script as it was is saved in `Documentation`.
- PSAppDeployToolkit 3 steps are not translated; the log gives the old script's path to copy from.

## Update existing

The **Update existing** tab works on a package you already have.

**Create copy** makes a new version instead of changing this one. Choose the folder with the new installer and
check the details; anything different from the original is shown in red. A new binary and a new version are
required. The copy goes beside the original, with the PSADT files, the new `Files` and the new details, and
the installer's name changed in the script. The original is not changed. It does not create an app in Intune.

Upload needs a folder on PSAppDeployToolkit 4.1.8 or later. For an older one (including version 3,
`Deploy-Application.ps1`), **Update to PSADT 4.1.8** builds a new folder beside it, named
`... (PSADT 4.1.8)`, as a new app would be built: fresh template, the old `Files` and `SupportFiles`, and
generated commands. Custom steps in the old script are not copied, and the old folder is not changed.
Replacing a version 3 app in Intune also changes its setup file and install and uninstall commands.

1. Choose the PSADT folder, or the app folder that holds it in `Source`. The vendor, name and version
   are read from the script.
2. With Intune set up, the app is looked up. One exact match (name, version, publisher) is selected for
   you; otherwise choose it, or **Do not upload**.
3. **Update binary** replaces everything in `Files` with the contents of a folder you choose, after you
   confirm. The old files are kept beside the PSADT folder as `<name> Files.previous`. You are told if the
   script names files the new folder does not have; the script is not changed for you.
4. **Open in VS Code** to edit, then **Regenerate**. The new `.intunewin` goes in the `Package` folder
   beside the PSADT folder; the old one is kept as `*.previous.intunewin`.
5. After you confirm, the package of the existing Intune app is **replaced**. The confirmation lists its
   assignments. Assignments and detection rules are not changed; a changed script version also updates
   the app's version in Intune. Apps not packaged by PSADT are refused.

## Promote

The **Promote** tab moves apps DEV to UAT to Live, in that order. A UAT app can also go back to DEV; once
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
- An app with the placeholder detection rule cannot be promoted.
- The app registration must be allowed to read groups (`Group.Read.All`).

## Sign-in

You sign in through the browser once, and it is kept while the app is open. If Intune is set up and
**Test connection** has passed, this happens at launch; building does not wait for it. An expired token is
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
- **Prerequisites:** likely requirements such as .NET or Visual C++ are listed in the output and saved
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
   | `Group.Read.All` | Find groups, for assigning and **Promote** |
   | `offline_access` | Keep a long upload signed in |

6. Choose **Grant admin consent** and check each permission shows as granted.
7. From **Overview**, copy the **Application (client) ID** and **Directory (tenant) ID** into the app's
   **Target settings**, save, then press **Test connection**.

No client secret or certificate is needed: you sign in as yourself in the browser, so your account also
needs an Intune role that can manage apps.

## Upload to Intune

After building, the output lists the app details, requirements and detection rule, for adding the app
by hand. **Upload to Intune** appears once **Test connection** has passed for the tenant and client ID.
Tick it to create a new app after building; its name is prefixed `DEV: `. It needs the `IntuneWin32App` module and
an [app registration](#create-the-app-registration-in-entra-id) (tenant ID and client ID in settings; **Test connection** checks the sign-in). The app is only assigned if you name a group
and the detection rule is real (not the placeholder). The app's icon is included (see [Icons](#icons)), and
`<root>\Template\OOBEComplete.ps1` is added as a requirement when present.

**Select dependencies** (shown when uploading) lists your Win32 apps with a search box and tick boxes.
They are added to the new app before it is assigned; if that fails, it is left unassigned. **Install
dependencies automatically** is ticked by default; unticked, a dependency is only checked for. The choice
is cleared when you pick another installer.

The new app's **Owner** and **Developer** are the signed-in person's display name, or the user name if there
is none. The PSADT script author is the same.

Once saved or tested, the tenant and client ID show only their first 6 characters; **Change** replaces
one. Both are encrypted in the settings file, so only the same user on the same computer can read them.

## Tests pending

Tested and working: the **Store app** tab, **Update existing** (repackaging with the new PSADT code to make
a new `.intunewin`), **Promote**, WIM installs, **Use dummy** and large uploads (the longest can still need a [manual upload](#very-large-apps)).

Not yet tested:

- [ ] Steps from an older version: the preview, the result on a device, and the MSI product code and WIM
      mount folder updates
- [ ] **Create copy** on **Update existing**, including the red highlighting
- [ ] Updating the binary on **Update existing**
- [ ] Restart and deferral on a device
- [ ] Upload with dependencies

## To do

- [ ] Automated group creation for new apps
- [ ] Import from similar apps: when an installer is chosen, find apps with the same name in the root,
      including older PSAppDeployToolkit packages, and offer their steps, install details and Intune settings
      such as detection rules

## Version history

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
- **Update to PSADT 4.1.8** for older folders, including version 3. Upload is locked until updated.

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
