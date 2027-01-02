# SmartLoader lure tracker

> **No longer updated since 2 January 2027.** This repository is archived and read-only. The data stays here as it was on that day; the words "daily" and "updated" below describe the time before it.

GitHub repositories that pose as ordinary tools and libraries and carry a ZIP archive with **SmartLoader**, a LuaJIT-based malware loader.

**Status on 2027-01-02:** 5644 lure repositories listed. 5642 were reported to GitHub between 2026-12-11 and 2026-12-15.
**5495 of the 5642 (97.4%) still serve the archive.** In 100 the archive is gone, 47 repositories are no longer available.

> **Warning.** The repositories listed here contain live malware. Names are given as plain text, not links, on purpose.
> Do not download or run the archives outside an isolated analysis environment.

## Status by report date

| Reported to GitHub | Reported | Archive online | Archive gone | Repository gone | Unknown |
|---|---|---|---|---|---|
| 2026-12-11 | 509 | 475 | 29 | 5 | 0 |
| 2026-12-14 | 3184 | 3101 | 53 | 30 | 0 |
| 2026-12-15 | 1949 | 1919 | 18 | 12 | 0 |

## Data

`data/lures.csv`, one row per repository:

| Column | Meaning |
|---|---|
| `repository` | owner/name on GitHub |
| `archive_path` | path of the ZIP archive; for entries from MalwareBazaar it starts with the branch name (`main/...`) |
| `archive_bytes` | size of the archive, where known |
| `last_push` | date of the last push, where known |
| `reported_to_github` | date of our abuse report; empty if not reported |
| `status` | `archive online`, `archive gone`, `repository gone` or `unknown` |
| `evidence` | `emulated` or `pattern`, see below |
| `archive_sha256` | SHA-256 of the archive, for `emulated` rows |

`data/summary.csv` is the table above. `data/history.csv` has the totals for each day. The status is checked and published daily.

## How sure is each entry

- **`emulated` (371 repositories):** the archive was run through an emulator in an isolated virtual machine without network access,
  and the loader tried to read its fallback C2 address from a Polygon smart contract, as SmartLoader does.
- **`pattern` (5273 repositories):** the archive itself was not analysed. These are either listed as a SmartLoader source on MalwareBazaar,
  or match the campaign's pattern: the README links to a ZIP archive in the same repository, with a typical name or several links to it, and a
  typical size (430-600 KB or about 1.4 MB). Of 382 archives emulated, 371 were SmartLoader; the other 11 are not listed here.

"Repository gone" means GitHub no longer returns it. It does not say who removed it.

## An entry is not an accusation

Some of these accounts may have been stolen from their owners. The list says what a repository contains, not who put it there.
If your repository is listed by mistake or has been cleaned, open an issue and it will be corrected.

## Related

- [smartloader-c2-tracker](https://github.com/studennikov-serg/smartloader-c2-tracker): C2 addresses and Polygon contracts of the same loader.
- Most of these repositories had already been submitted to [URLhaus](https://urlhaus.abuse.ch/) by other researchers.

Data: CC0, no rights reserved.
