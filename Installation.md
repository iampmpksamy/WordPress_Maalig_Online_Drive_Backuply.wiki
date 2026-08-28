# Installation

Use this experimental release on a disposable or staging site only.

1. Download `maalig-online-drive-backuply.zip` from the [v1.0.0 release](https://github.com/iampmpksamy/WordPress_Maalig_Online_Drive_Backuply/releases/tag/v1.0.0).
2. In WordPress, open **Plugins → Add New Plugin → Upload Plugin**.
3. Install and activate the ZIP.
4. Confirm PHP can use `ZipArchive` and WordPress can write to `wp-content/maalig-backups/`.
5. Run one manual backup on staging and inspect the archive before relying on it for any recovery test.

Do not treat a successful progress message as proof of a recoverable backup. Validate the ZIP and database export independently.
