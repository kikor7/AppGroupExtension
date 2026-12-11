# Folder Popup with native title bar

This is a community fork of AppGroup's `FolderPopup.Extension`, based on the upstream MIT-licensed source. It keeps the folder popup behavior and sets `OverlappedPresenter.HasTitleBar` to `true` for the extension's own popup windows, so Windows draws the native title bar and caption buttons.

## Build

Requirements: Windows, .NET 8 SDK, Visual Studio Build Tools with the Windows App SDK / PRI packaging tasks, and network access so NuGet can restore packages.

From a Visual Studio Developer PowerShell, run:

```powershell
msbuild .\FolderPopupNativeTitleBar.Extension\FolderPopupNativeTitleBar.Extension.csproj -restore -m -property:Configuration=Release -property:Platform=x64
```

The project packs `FolderPopupNativeTitleBar.agx` under the extension project's `bin\x64\Release\net8.0-windows10.0.19041.0\` directory.

## Install

In AppGroup, open Extensions and choose **Install from file**, then select `FolderPopupNativeTitleBar.agx`. Disable or uninstall another extension that handles `folder` (including the upstream **Folder Popup**) because AppGroup uses only one enabled extension per popup kind.

## Changes

- The extension has its own id, `FolderPopupNativeTitleBar`, so it can be installed as a separate package.
- The folder popup window now enables the native title bar.
- All folder browsing, appearance settings, nested-folder behavior, and actions come from the upstream Folder Popup extension.
- The upstream MIT license is included in `LICENSE`.

## GitHub Actions

The workflow at `.github/workflows/build-agx.yml` builds the extension on Windows whenever code is pushed to `main`, a pull request targets `main`, or the workflow is started manually. It uploads `FolderPopupNativeTitleBar.agx` as the `FolderPopupNativeTitleBar-agx` artifact. Open the workflow run in GitHub Actions and download the artifact to install it in AppGroup.

The source was prepared and NuGet restore succeeded locally. This environment's Visual Studio Build Tools lacks the AppxPackage/PRI MSBuild tasks needed by WinUI, so the `.agx` is built by the Windows GitHub runner instead.
