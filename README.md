<img src="assets/squirrel.svg" width="96" height="96" alt="Copper squirrel with a curled tail on midnight blue">

# Squirrel PC Manager — proprietary testing preview

[Download the Windows x64 testing ZIP](https://github.com/calvinjohnssr/squirrel-pc-manager-releases/raw/refs/heads/main/Squirrel-6.2.0.0-Testing-x64.zip) | [Personal-use license](LICENSE.txt)

ZIP SHA-256 13D30485C9E7F1470B9A64B4D227D0D967FBBAD53E882B6DA6A8B4F59FFCB4F4

## About version 6.2.0.0

A Windows x64 desktop utility for inspecting a PC and launching selected Windows maintenance tools. This is an unsigned preview awaiting independent review. No claim of malware detection, repair success or compatibility with every PC is made.

## Why a squirrel?

My nickname is **Squirrel**. That’s where the app got its name and why I chose a squirrel for its icon. The copper squirrel you see here is a preview. The original 6.2 download still has its previous icon.

## Before running

Read LICENSE.txt first. Use Windows x64 with .NET Framework 4.8 and Windows PowerShell 5.1. Check the downloaded file in PowerShell with `Get-FileHash .\Squirrel.exe -Algorithm SHA256`. The expected digest is

```
7B2DE3F619DF19FC0D4D8A7435F820F4AB700C688EFBB02E44CFE56DD27834A3
```

A matching hash checks the file against this release. It does not authenticate the publisher or establish that the program is safe. Windows may warn about or block this unsigned application. Keep Windows protections enabled. If blocked, stop.

## Using the preview

Start Squirrel.exe as a normal user. Quick check previews system information. Choose a task, review its description and use Run check to save a report. Some tasks require local Windows services and permission to read system data. Missing data is inconclusive. The built-in self-test only exercises a subset of the 29 entries.

Network health sends local router probes. HP support opens a vendor site. Driver comparisons target one HP model and use fixed reference versions. Do not apply these references to other devices. Several menu items open Windows settings. DNS flush, SFC and DISM request approval through Windows. Back up important files before any repair. There is no built-in rollback.

## Privacy

Reports may include your computer name, paths, device details, process names, software, security events and permissions. Reports are written to Desktop\Squirrel-Reports or %LOCALAPPDATA%\Squirrel\Reports. Desktop folders may be synchronized by your settings. Review and redact reports before sharing. Never post private logs, keys, personal details or screenshots with identifiers in a public issue.

This distribution contains no developer diagnostic logs. Source and internal audit materials are maintained privately.
