# 7T-releases

7T's release builds live here.

The application source is kept in a private repository; only release packages
are published here.

## Releases

Download the latest builds from the [Releases](../../releases) page:

- Windows x64: `7t-<version>-win-x64.zip` (also the standalone `7t.exe`)
- Linux x64: `7t-<version>-linux-x64.tar.gz`
- macOS: `7t-<version>-mac-<arch>.zip` (contains `7T.app`, ad-hoc signed)

Every release also carries `SHA256SUMS`.

## Triggering a release

From **Actions → Release → Run workflow**, choose the source git ref (tag or
branch) and the version. Releases can also be dispatched with
`repository_dispatch` (`types: [release]`, payload `{ "ref": "...", "version": "..." }`).

The version must match the official remote version published for 7T's version
gate; otherwise the desktop app will stop at the version gate page after
updating.
