<p align="center"><img src="logo.png" alt="NehraXterm logo" width="120"></p>

# NehraXterm downloads

Official installers of **NehraXterm**, a remote access and server-management tool by [Nehra Classes](https://www.nehraclasses.in/) for Windows, Linux, macOS and Android. It is free for personal use and for learning.

**[Download from the website](https://www.nehraclasses.in/nehra-xterm/)** or see [all releases](https://github.com/nehraclasses/NehraXterm-Releases/releases).

This repository holds the installers, release notes and known limitations. It does not contain the source code. The "Source code" files that GitHub adds to every release contain only this page, the logo and the licence.

## Demo videos

| Windows, Linux and macOS | Android |
|:---:|:---:|
| [<img src="https://img.youtube.com/vi/RM-unL3pU4c/hqdefault.jpg" alt="NehraXterm demo video" width="360">](https://youtu.be/RM-unL3pU4c) | [<img src="https://img.youtube.com/vi/CRISaRKc8mc/hqdefault.jpg" alt="NehraXterm Android demo video" width="360">](https://youtube.com/shorts/CRISaRKc8mc) |
| [Watch the demo](https://youtu.be/RM-unL3pU4c) | [Watch the short demo](https://youtube.com/shorts/CRISaRKc8mc) |

## Which file do I need?

| System | File |
|---|---|
| Windows (recommended) | `..._x64-setup.exe` |
| Windows, managed installation | `..._x64_en-US.msi` |
| Debian, Ubuntu | `..._amd64.deb` |
| Fedora, AlmaLinux and other RPM systems | `...x86_64.rpm` |
| macOS, Apple Silicon | `..._aarch64.dmg` |
| macOS, Intel | `..._x64.dmg` |
| Android 7.0 or newer | `NehraXterm-Android-v....apk` |

Releases for computers are called `v1.2.3`, releases for Android `android-v1.2.3`. The two have their own version numbers.

The files ending in `.sig`, `.app.tar.gz` and `latest.json` are for the built-in updater. You do not need to download them.

## Main features

- SSH, SFTP, RDP, VNC, Telnet, FTP and serial sessions in tabs, and local terminals
- Saved sessions, with passwords in an encrypted vault
- File browser, folder sync and editing of remote files
- SSH tunnels, X11 forwarding and nine built-in servers
- Server manager, package manager and an IT toolbox

## Check your download

Each release has `SHA256SUMS` files. Compare the value with your file:

```
Windows:  Get-FileHash .\FILE -Algorithm SHA256
Linux:    sha256sum FILE
macOS:    shasum -a 256 FILE
```

Windows may show a SmartScreen message for new programs. Continue only if you downloaded the file from this repository or from nehraclasses.in.

## Help

- Report a problem: [open an issue](https://github.com/nehraclasses/NehraXterm-Releases/issues). Do not post passwords, keys or server addresses.
- Email: nehraclasses@gmail.com
- Telegram: [t.me/NehraClasses](https://t.me/NehraClasses/)

## Licence

Copyright (c) 2026 Nehra Classes (Vikas Nehra). All rights reserved. See [LICENCE](LICENCE).
