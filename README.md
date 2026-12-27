# 7T-releases

Release builds for [7T](https://github.com/7wdn/7T-Go) live here.

The application source is in [7wdn/7T-Go](https://github.com/7wdn/7T-Go) (public).
Private build assets (IDE patch payload, certificate files and protocol signing
keys) are kept in the private `7wdn/7T-assets` repository and injected into the
build on CI only.

## Releases

Download the latest installers from the [Releases](../../releases) page:

- Windows x64: `7t-<version>-win-x64.zip` (also the standalone `7t.exe`)
- Linux x64: `7t-<version>-linux-x64.tar.gz`
- macOS: `7t-<version>-mac-<arch>.zip` (contains `7T.app`, ad-hoc signed)

Every release also carries `SHA256SUMS`.

## Triggering a release

From **Actions → Release → Run workflow**, choose the `7wdn/7T-Go` git ref
(tag or branch) and the version. Releases can also be dispatched with
`repository_dispatch` (`types: [release]`, payload `{ "ref": "...", "version": "..." }`).

The version must match the official remote version published for 7T's version
gate; otherwise the desktop app will stop at the version gate page after
updating.

## Feedback

Please open issues in the source repository: https://github.com/7wdn/7T-Go/issues
