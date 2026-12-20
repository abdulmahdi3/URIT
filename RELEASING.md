# What a release here must contain

Installed copies of URIT read this repository's **latest** release to update
themselves. A file missing from it breaks updates for the people who depend on
it, so every release marked "latest" carries all of the following.

## For URIT 2 (Windows)

| File | Why |
|---|---|
| `URIT-<version>-x64-setup.exe` | The installer, for a first install and for updates. |
| `URIT-<version>-x64-setup.exe.sig` | Its signature, made with URIT's release key. |
| `latest.json` | What the app reads: the version, the notes, and for `windows-x86_64` the installer's address and the text of its signature. |

`latest.json` must name a version higher than the one before it, and its
`url` must be the installer of this same release.

## For URIT 1 (still installed on some computers)

URIT 1 looks in the latest release for its own files. They say "1.0.5 is the
newest", so those copies stay quiet instead of failing their update check:

| File | Read by |
|---|---|
| `latest.yml`, `URIT-1.0.5-Setup-x64.exe`, `URIT-1.0.5-Setup-x64.exe.blockmap` | URIT 1 on Windows |
| `latest-linux.yml`, `URIT-1.0.5-x86_64.AppImage`, `urterminal_1.0.5_amd64.deb` | URIT 1 on Linux |
| `latest-mac.yml`, `URIT-1.0.4-arm64-mac.zip`, `URIT-1.0.4-mac.zip` | URIT 1 on macOS |

They are copied unchanged, each time, from the releases they were first
published in (v1.0.5; v1.0.4 for macOS). Each must still match the hash its
`.yml` names.

## Before marking a release as latest

1. Download every file back and compare its SHA-256 with the one built.
2. Check `releases/latest/download/latest.json` answers and names this version.
3. Put the installer's SHA-256 in the release notes.
