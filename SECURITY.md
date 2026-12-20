# Security

`beans` runs 100% locally and offline on macOS. It opens no listening network sockets, stores no credentials, and makes no outbound network requests.

## Reporting a Security or Privacy Issue

If you discover a security or privacy vulnerability in a public `beans` release, please report it through GitHub Security Advisories on this repository rather than opening a public issue:

- https://github.com/seanjosephs/beans-public/security/advisories/new

Include your macOS version, chip model, and steps to reproduce.

## Verifying Release Integrity

Always verify downloaded DMGs against the published checksum in [`SHA256SUMS.txt`](./SHA256SUMS.txt):

```bash
shasum -a 256 -c SHA256SUMS.txt
```
