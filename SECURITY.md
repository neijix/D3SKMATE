# Security

## Reporting a vulnerability

Report it privately through GitHub: open the **Security** tab of this repository and choose
**Report a vulnerability**. Please do not open a public issue for it. You get an answer within a
few days; a fix ships as a new release.

## Supported versions

Only the latest release is supported. The app checks for updates from this repository's releases.

## Verifying a download

Every release carries `SHA512SUMS` and `SHA512SUMS.sig`, an ML-DSA-87 signature over the checksums
file. The app verifies the signature against the public key built into it before it installs an
update. To check a download by hand, compare its SHA-512 with the line in `SHA512SUMS`:

```bash
sha512sum --ignore-missing -c SHA512SUMS
```
