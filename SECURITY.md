# Security

## Reporting a problem

If you find a security problem in URIT, please report it privately:
[open a private report](https://github.com/abdulmahdi3/URIT/security/advisories/new)
on this repository (GitHub's "Report a vulnerability"). Please do not open a
public issue for it.

Say which version you use (Settings › About), what you did, and what happened.
A way to reproduce it helps most.

## Which versions get fixes

| Version | Fixes |
|---|---|
| URIT 2.x (Windows) | yes |
| URIT 1.0.x (macOS, Linux) | security fixes, until URIT 2 is out for that system |
| older | no: please update |

## How updates are protected

URIT 2 only installs an update whose signature matches a public key built into
the app. The update files in a release (`latest.json`, the installer and its
`.sig`) are made on the release machine with the matching private key, which is
not kept in any repository.

The installers are not code-signed with a Windows certificate yet, which is why
SmartScreen asks on a first install. Each release lists the installer's SHA-256.
