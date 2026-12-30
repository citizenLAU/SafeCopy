# SafeCopy · Verified camera card backups

[简体中文](README.md) · [繁體中文](README.zh-Hant.md) · **English** · [Español](README.es.md)

**Free, no account required** · [Mac stable release](https://github.com/citizenLAU/SafeCopy/releases/tag/v1.1.2) · [Windows beta](https://github.com/citizenLAU/SafeCopy/releases/tag/v1.1.1-win-beta.1)

## Mac stable release

Apple silicon only · Notarized by Apple · [Release notes](https://github.com/citizenLAU/SafeCopy/releases/tag/v1.1.2)

| Your Mac | Recommended version | Download |
| --- | --- | --- |
| **macOS 26 or later** | **1.1.2 (build 12)** | [**DMG**](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.2/SafeCopy-1.1.2-arm64.dmg) · [ZIP](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.2/SafeCopy-1.1.2-arm64.zip) |
| macOS 12–15 | 1.1.0 (build 10) | [**DMG**](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.0-10/SafeCopy-1.1.0-arm64.dmg) · [ZIP](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.0-10/SafeCopy-1.1.0-arm64.zip) |

Copy, Library, Reports, Sequential and Parallel now use a consistent warm orange selection in both light and dark themes. The controls keep their native Mac appearance.

Use **View → Zoom In** to read filenames and check progress. The navigation bar stays the same size. The Sequential, Parallel and checksum controls scale with the rest of the window and keep their native Mac appearance.

## Windows beta · 1.1.1 Beta 1

**Windows 10 / 11 · x64 (Intel / AMD)**

[**EXE installer**](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.1-win-beta.1/SafeCopy-1.1.1-win-x64-beta-Setup.exe) · [**Portable ZIP**](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.1-win-beta.1/SafeCopy-1.1.1-win-x64-beta-portable.zip) · [Beta notes](https://github.com/citizenLAU/SafeCopy/releases/tag/v1.1.1-win-beta.1)

> The Windows build is unsigned. Testing so far has been in Wine. Physical Windows hardware is still untested. Try it with footage you already have backed up and keep the original card.

<details>
<summary>Preview the Windows workspace</summary>

![Preview the Windows workspace](images/windows/1.1.1-beta.1/workspace.png)

</details>

_The feature screenshots below show the stable Mac release._

## “Can I format this card yet?”

Look at the first row. **Copying has reached 100%. Verification is at 58%.** And the same card, A003, is still copying to the second drive in the third row. I'd hold on to that card.

![Four jobs from two camera cards and two drives. Copy and verification progress are shown separately.](images/1.1.0/en-US/copy.png)

I built SafeCopy because I shoot with several SD cards. A single card can leave a fast SSD waiting for data, and I don't want to spend the end of every shoot juggling Finder windows. I want to know which copies are ready to hand over.

Put the cards on the left and the drives on the right. SafeCopy sets up a job for each pair, reads back the copies and checks each file against the source checksum.

| On set | Sources | Destinations | Jobs |
| --- | --- | --- | --- |
| Consolidate three cameras | 3 cards | 1 drive | 3 |
| Keep a second copy | 1 card | 2 drives | 2 |
| Back up both cameras twice | 2 cards | 2 drives | 4 |
| A setup I've used myself | 8 cards | 2 drives | **16** |

Run jobs in parallel when your readers and drives have bandwidth to spare. If the drives share a busy hub, try running them in sequence.

**Pick what goes to each drive.** Keep **All files** for an archive with the original folders and sidecars. Send just video and audio to the editor. A filtered copy covers only the selected media types. When camera metadata is available, you can also see counts by model and use the model in folder names.

<details>
<summary><b>See which files have passed verification</b></summary>

![Individual file progress on the source and destination sides](images/1.1.0/en-US/verify.png)

Start with SHA-256 for general use. Choose XXH64 to compare with existing XXH64 records, or XXH3-64 for fast checks on new jobs. They produce different values. Your choice carries over to new jobs. Rechecks keep the original algorithm.

</details>

## “Which drive has the sunrise shot?”

Search the **Library** before you reach for a cable. Scan folders on older drives or import SafeCopy JSON reports. Once indexed, you can search by file name, camera model, path, drive label or note while the drives are offline. Queue the shots, plug in the right disk and retrieve verified copies.

![The offline Library shows the drive label, folder path and other copies of a clip.](images/1.1.0/en-US/library.png)

## A drive came loose halfway through

Reconnect the original card and drive. Review the interrupted jobs. SafeCopy skips files that still match, copies incomplete files again from the beginning and verifies the results.

SafeCopy records the temporary files it creates during recovery. If the app quits again, SafeCopy can more reliably identify and clean up its own empty files. It leaves files of uncertain origin in place.

![Resume interrupted jobs after reconnecting the original devices](images/1.1.0/en-US/recovery.png)

With a complete local verification record, you can check a backup again without the camera card. If a file is missing or damaged, reconnect the original media to repair eligible files. SafeCopy keeps the displaced copy.

<details>
<summary><b>Hand off a report with your drives</b></summary>

Select jobs by date and export HTML or JSON with file locations and verification results. Optional iCloud report sync and separate Library catalog backups do not include your original footage.

![Light appearance with a week of jobs selected in Reports](images/1.1.0/en-US/reports.png)

</details>

## Try it without a card

1. **Mac** — Open the matching DMG and drag SafeCopy into Applications. **Windows** — Run the installer or extract the entire ZIP and open SafeCopy.exe.
2. Follow the Copy guide to back up two sample cards to two drives.
3. Find a clip in the Library and open the report to see where it went.

**Updating on Mac** Wait for copying and verification to finish, quit SafeCopy and replace it with the app from the appropriate DMG. On macOS 12–15, you can keep using 1.1.0 (build 10). If you installed SafeCopy through the [Mac App Store](https://apps.apple.com/app/id6834344181), update it there. The two editions may store local records separately.

[Support](https://citizenlau.github.io/safecopy-support/support/) · [Feedback](https://github.com/citizenLAU/safecopy-support/issues) · [Privacy](https://citizenlau.github.io/safecopy-support/privacy/)

Screenshots show sample jobs. Speeds are illustrative. This repository hosts downloads and release notes. Choose **Watch → Custom → Releases** for update notifications.
