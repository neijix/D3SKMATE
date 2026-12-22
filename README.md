# D3SKMATE

An assistant for your mail, calendar and contacts that runs on your own computer. It keeps a local
index of your mailbox and lets an AI coding CLI you already use (Claude Code, Cursor, Gemini CLI,
GitHub Copilot, Google Antigravity, Grok or OpenCode) search it, summarize it, draft replies and
run routines and alerts. Every send or delete is a proposal first: you approve it in the app. It
works with iCloud, Gmail, Outlook.com, any IMAP server, and a desktop Outlook you are already
signed in to.

## Install

Take the file for your system from the
[releases page](https://github.com/neijix/D3SKMATE/releases/latest).

| System | File |
|---|---|
| Windows 10 or 11 (x64), setup | `d3skmate-<version>-windows-x86_64-setup.exe` |

The macOS and Linux packages come in a later release.

- **Windows setup**: run the `.exe`. It installs for your user, without administrator rights, and
  asks for the install folder, the port (3617 by default) and whether to start at login. The .NET
  runtime is included; you do not install anything else to run it.
- You also need a subscription to one of the AI coding CLIs above. You sign in to that CLI with
  your own account.

## Update

The Update button in the app (also checked at start unless `D3SKMATE_NO_UPDATE_CHECK=1`) looks
for a newer release here, downloads it and installs it in the folder the program already uses,
keeping your settings. No GitHub account or sign-in is needed. Every release carries `SHA512SUMS`
and `SHA512SUMS.sig`, an ML-DSA-87 signature over the checksums file. The app verifies that
signature against the public key built into it before it installs anything.

## License and security

Free to use and redistribute unmodified. All rights reserved. This repository holds no source
code. See [LICENSE](LICENSE) and [SECURITY.md](SECURITY.md).
