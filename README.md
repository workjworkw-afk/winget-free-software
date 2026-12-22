# Free Windows software available through winget

A list of 6,198 free, open-source and freemium Windows programs with their winget IDs, licenses and official homepages.

Snapshot date: 2026-12-22. Source file: [`programs.csv`](programs.csv).

## Numbers

| License type | Programs |
|---|---|
| Open source | 3,176 |
| Free | 3,016 |
| Freemium | 6 |

## Install a program

```powershell
winget install --id <winget_id> -e
```

## Columns

`name`, `developer`, `license`, `spdx`, `winget_id`, `version`, `homepage`, `catalog_page`

`spdx` holds the license string as found in the source manifest and is not normalised. Empty cells mean the value is unknown.

## Where the data comes from

Package metadata comes from the [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs) manifests. License types are assigned automatically, so check the vendor's site before relying on them.

This list is maintained by the owner of [freewareindex.com](https://freewareindex.com/), where each program has its own page. Corrections are welcome: open an issue.
