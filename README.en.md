# SafeCopy · Verified camera card backups for Mac

[简体中文](README.md) · [繁體中文](README.zh-Hant.md) · **English** · [Español](README.es.md)

[**Download SafeCopy 1.1.0 (build 10) for Mac**](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.0-10/SafeCopy-1.1.0-arm64.dmg) · [Release notes](https://github.com/citizenLAU/SafeCopy/releases/tag/v1.1.0-10)

Apple silicon · macOS 12 or later · Notarized by Apple · **Free, no account required**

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

**New in 1.1.0** — pick what goes to each drive. Keep **All files** for an archive with the original folders and sidecars. Send just video and audio to the editor. A filtered copy covers only the selected media types. When camera metadata is available, you can also see counts by model and use the model in folder names.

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

**Build 10** records temporary files earlier during recovery. If the app quits again, SafeCopy can more reliably identify and clean up its own empty files. It leaves files of uncertain origin in place.

![Resume interrupted jobs after reconnecting the original devices](images/1.1.0/en-US/recovery.png)

With a complete local verification record, you can check a backup again without the camera card. If a file is missing or damaged, reconnect the original media to repair eligible files. SafeCopy keeps the displaced copy.

<details>
<summary><b>Hand off a report with your drives</b></summary>

Select jobs by date and export HTML or JSON with file locations and verification results. Optional iCloud report sync and separate Library catalog backups do not include your original footage.

![Light appearance with a week of jobs selected in Reports](images/1.1.0/en-US/reports.png)

</details>

## Try it without a card

1. [Download the DMG](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.0-10/SafeCopy-1.1.0-arm64.dmg) and drag SafeCopy into Applications.
2. Follow the copy guide with sample files. Find the same clips in the Library, then open the report.
3. Using the GitHub edition? Check for updates in Settings. If you have 1.1.0 (build 9), the updater sees the same version number and won’t prompt you. Wait for copying and verification to finish, quit SafeCopy, then use the DMG above to replace the app. If you installed from the [Mac App Store](https://apps.apple.com/app/id6834344181), update there. The two editions may store local records separately.

[ZIP download](https://github.com/citizenLAU/SafeCopy/releases/download/v1.1.0-10/SafeCopy-1.1.0-arm64.zip) · [Support](https://citizenlau.github.io/safecopy-support/support/) · [Feedback](https://github.com/citizenLAU/safecopy-support/issues) · [Privacy](https://citizenlau.github.io/safecopy-support/privacy/)

Screenshots show sample jobs. Speeds are illustrative. This repository hosts downloads and release notes. Choose **Watch → Custom → Releases** for update notifications.
