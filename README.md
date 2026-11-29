# Link Migrator for Excel, Word and PowerPoint

**Fix every broken Excel, Word and PowerPoint link after a file server or SharePoint move.**

Moved a file server or migrated to SharePoint? Every link inside your Office files still points at
the old place. Link Migrator finds every external link in a folder of documents, shows which ones
are broken and why, and rewrites old paths to new ones in safe copies. Scanning is free. It runs on
your PC; your documents are never uploaded.

**[Download from the Microsoft Store](https://apps.microsoft.com/detail/9NS6HLT4ZPGS)** (recommended) ·
**[Latest installer](https://github.com/choreless-apps/office-link-migrator-releases/releases/latest)** ·
**[Website and help](https://office-link-migrator.choreless.workers.dev/?ref=github)**

This repository holds the installers and release notes. It contains no source code.

## How it works

1. **Scan (free).** Point it at a folder. Get a report of every external link in every file: where
   it lives, what it points to, and whether the target exists.
2. **Map.** Enter one table: old location to new location. UNC paths, mapped drives and SharePoint
   addresses all work. Preview the exact change count per rule and per file.
3. **Apply.** Corrected copies are written to a separate folder and each one is verified. Swap
   them in when you are happy.

What it covers:

- `.xlsx`, `.xlsm`, `.docx`, `.docm`, `.pptx` and `.pptm` files, including links hidden in defined
  names and charts.
- A check of whether each link's target still exists, with a short timeout so a dead server never
  hangs the scan.
- Your originals are not touched by default. An optional in-place mode writes a backup ZIP first.
- A command line with exit codes, for RMM tools and batch jobs.
- No Microsoft Office needed: it reads and writes the file formats directly.

Legacy `.xls`, `.doc` and `.ppt` files and password-protected files are listed as skipped and left
alone.

## Download and install

**Microsoft Store (recommended).** Signed by Microsoft and updates itself:
[Link Migrator in the Microsoft Store](https://apps.microsoft.com/detail/9NS6HLT4ZPGS).

**Direct installer.** For PCs without the Store:

1. Open the [latest release](https://github.com/choreless-apps/office-link-migrator-releases/releases/latest)
   and download `OfficeLinkMigrator-Setup-<version>.exe` (the installer keeps this file name).
2. Optional: check the file against `SHA256SUMS.txt` from the same release. In PowerShell, in the
   folder where you saved it:
   ```powershell
   Get-FileHash .\OfficeLinkMigrator-Setup-*.exe
   ```
   The hash shown must match the one in `SHA256SUMS.txt`.
3. Run it. By default it installs for your Windows user only and needs no administrator rights.

The installer is not code-signed yet, so Windows SmartScreen may say "Windows protected your PC".
Choose **More info**, then **Run anyway**. The Microsoft Store version does not show this.

**Upgrade:** run the new installer; it replaces the old version and keeps your licence.
**Uninstall:** Windows Settings > Apps > Installed apps > Link Migrator > Uninstall.

**Requirements:** Windows 10 (version 1809 or later) or Windows 11, 64-bit. No Office or Python
needed.

## Price

- **Free forever:** scanning folders, seeing every result on screen, previewing changes and
  exporting a report of the first 200 links.
- **Licence to apply changes:** US$49 one-time (2 PCs), or US$149 a year for technicians.
  [Pricing on the website](https://office-link-migrator.choreless.workers.dev/?ref=github#pricing).

## Privacy

Files are processed on your PC and never uploaded. The only internet connection is activating and
occasionally re-checking the licence.
[Privacy policy](https://office-link-migrator.choreless.workers.dev/privacy).

## Help and contact

- [Help and FAQ](https://office-link-migrator.choreless.workers.dev/help)
- Email: **choreless.apps@outlook.com**. Attach the scan report rather than your documents; it is
  almost always enough to diagnose a problem.
- [Licence agreement](https://office-link-migrator.choreless.workers.dev/terms) ·
  [Refund policy](https://office-link-migrator.choreless.workers.dev/refund) ·
  [Accessibility](https://office-link-migrator.choreless.workers.dev/accessibility)

---

Link Migrator is made by Aayush Choudhary for **[Choreless](https://choreless.pages.dev/?ref=github)**,
small Windows tools for office chores. © 2026 Aayush Choudhary. Link Migrator is not affiliated
with Microsoft. Microsoft, Excel, Word, PowerPoint and SharePoint are trademarks of the Microsoft
group of companies.
