# Requirements

Versions in brackets are the ones on the development PC (December 2026), not tested minimums.

## To build the app

| Requirement | Notes |
| --- | --- |
| Windows 11 | Apps the tool uploads are set to require Windows 11 24H2 or later on target devices |
| Visual Studio (Community 2026, 18.12) | With the **WinUI application development** workload (`Microsoft.VisualStudio.Workload.Universal`) |
| VS extension: Single-project MSIX Packaging Tools (1.7) | Packaging support for the single-project app |
| VS extension: Windows App SDK C# VS Templates | Only needed to create new WinUI items from templates |
| .NET SDK 10 or later (11.0.100) | The projects target .NET 10, so running the tests also needs the .NET 10 runtime |
| Windows Developer Mode | To run the packaged app from Visual Studio |
| Internet access to nuget.org | Windows App SDK, Windows SDK Build Tools, xUnit and the WiX 5 toolset (for the MSI) are restored from NuGet |

Visual Studio is optional if you only build from the command line with the .NET SDK.

## To run the app

| Requirement | Notes |
| --- | --- |
| Windows PowerShell 5.1 | Part of Windows; the app calls it for module work |
| PSAppDeployToolkit module 4.1.8 | The app offers to install it |
| IntuneWinAppUtil.exe (Microsoft Win32 Content Prep Tool) | The app offers to download it |
| Visual Studio Code | Optional, for editing the PSADT script; Notepad is used otherwise. The PowerShell extension (`ms-vscode.PowerShell`) is recommended but not required |

## To upload to Intune

| Requirement | Notes |
| --- | --- |
| IntuneWin32App module (1.5.0) | Optional. The app offers to install it under **Prerequisites** |
| Entra ID app registration | Its client ID and your tenant ID go in the app's settings. See [Create the app registration](README.md#create-the-app-registration-in-entra-id) for the permissions and redirect URI |
| 7-Zip (only for WIM files) | Used to look inside a WIM without administrator rights |
| An account with rights to create Intune apps | Sign-in is interactive, in the browser |
