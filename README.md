# Cortex AI IDE for Mac

Built releases of [Cortex AI IDE](https://cortex-ide.app) for macOS. This
repository holds the app only; the source code is private.

## Install

On a Mac with Apple Silicon (M1 or later) and macOS 13 or later, paste this
into Terminal:

```bash
curl -fsSL https://cortex-ide.app/install-mac.sh | bash
```

The installer checks your Mac, downloads the latest `Cortex-macos-arm64.tar.gz`
from this repository's releases, verifies its SHA-256 checksum and signature,
puts Cortex in Applications and opens it. It never asks for a password.

## Update

```bash
cortex-ide update
```

Your settings, chats and API keys are kept. If an update fails, the reason is
in `~/Library/Logs/Cortex/update.log`.

## Uninstall

Move Cortex from Applications to the Trash and delete `~/.local/bin/cortex-ide`.
Your settings stay in `~/.cortex` until you delete that folder.

## Windows and Linux

Get Cortex for Windows from the Microsoft Store, and for Linux (`.deb` and
`.rpm`) from [cortex-ide.app/download](https://cortex-ide.app/download/).

## Licence

Cortex is proprietary software © Pasons Group. You may install and use these
builds; you may not redistribute or modify them without written permission.
