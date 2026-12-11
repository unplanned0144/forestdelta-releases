# ForestDelta releases

Downloads for **ForestDelta**, a read-only Active Directory security healthcheck for Windows.

**Website:** https://forestdelta.com

**Current version:** [v1.0.0-beta.1](https://github.com/unplanned0144/forestdelta-releases/releases/tag/v1.0.0-beta.1) (public beta): [ForestDelta.exe](https://github.com/unplanned0144/forestdelta-releases/releases/download/v1.0.0-beta.1/ForestDelta.exe)

Release notes and all versions are on the [Releases](https://github.com/unplanned0144/forestdelta-releases/releases) page.

## Requirements

64-bit Windows and any authenticated domain account. `ForestDelta.exe` is a single file that includes the .NET runtime: nothing to install or unzip.

## Check the download

Each release includes `ForestDelta.exe.sha256`. In PowerShell:

```powershell
(Get-FileHash .\ForestDelta.exe -Algorithm SHA256).Hash
```

The value must match the first word of the `.sha256` file (case does not matter).

## Licence

Free to use under the [ForestDelta End-User Licence Agreement](https://forestdelta.com/licence). `ForestDelta.exe --license` shows it, and `ForestDelta.exe --notices` the licences of the components inside the EXE.

## About this repository

This repository holds release notes and downloads only. ForestDelta's source code is not published here.

Use ForestDelta only on directories you own or are authorised to assess.
