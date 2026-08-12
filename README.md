# Content Creators Studio — Releases

Downloads for **Content Creators Studio**, a Mac app for reviewing a shoot and
cutting it into a social reel.

The app itself, and what it does, is at
[www.contentcreatorsstudio.co.uk](https://www.contentcreatorsstudio.co.uk).

## Downloading

Take the newest release from the [Releases](../../releases) page and open the
`.dmg`, then drag the app to your Applications folder.

Every build here is signed with a Developer ID certificate and notarised by
Apple, so macOS opens it without complaint. If you see a warning, the download
didn't finish — fetch it again rather than working around it.

## Checking a download

Each release carries a `release.json` beside the disk image with the file's size
and its SHA-256. To check a download is byte-for-byte what was published:

```sh
shasum -a 256 ContentCreatorsStudio-2.0.1.dmg
```

The app does this for you when it updates itself, and refuses to open anything
that doesn't match.

## Why this repository

Only the releases live here. The source is private; this is public so downloads
work without an account, and so the app's own update check has somewhere to read
from.
