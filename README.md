# 7T-releases

7T's release builds live here.

The application source is kept in a private repository; only release packages
are published here.

## Releases

Download the latest installers from the [Releases](../../releases) page:

- Windows NSIS: `7-Tool_<version>_x64-setup.exe`, `7-Tool_<version>_arm64-setup.exe`
- Linux: `7-Tool_<version>_amd64.deb`, `7-Tool_<version>_arm64.deb`,
  `7-Tool-<version>-1.x86_64.rpm`, `7-Tool-<version>-1.aarch64.rpm`
- macOS: `7-Tool_<version>_x64.dmg`, `7-Tool_<version>_aarch64.dmg` and `.app.zip`

Every release also carries `SHA256SUMS`.

## Triggering a release

From **Actions → Release → Run workflow**, choose the source git ref (tag or
branch) and the version. Releases can also be dispatched with
`repository_dispatch` (`types: [release]`, payload `{ "ref": "...", "version": "..." }`).

The version must match the official remote version published for 7T's version
gate; otherwise the desktop app will stop at the version gate page after
updating.
