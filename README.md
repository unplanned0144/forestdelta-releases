# ForestDelta releases

Downloads for **ForestDelta**, a read-only Active Directory security healthcheck for Windows.

**Website:** https://forestdelta.com

**Download the latest version:** [ForestDelta-win-x64.zip](https://github.com/unplanned0144/forestdelta-releases/releases/latest/download/ForestDelta-win-x64.zip)

Release notes and previous versions are on the [Releases](https://github.com/unplanned0144/forestdelta-releases/releases) page.

## Requirements

64-bit Windows and the [.NET 10 Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0).

## Check the download

Each release includes `ForestDelta-win-x64.zip.sha256`. In PowerShell:

```powershell
(Get-FileHash .\ForestDelta-win-x64.zip -Algorithm SHA256).Hash
```

The value must match the first word of the `.sha256` file (case does not matter).

## About this repository

This repository holds release notes and downloads only. ForestDelta's source code is not published here.

Use ForestDelta only on directories you own or are authorised to assess.
