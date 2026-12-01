# ATScope releases

![Release](https://img.shields.io/github/v/release/yangpeng-dev/atscope-releases)
![Downloads total](https://img.shields.io/github/downloads/yangpeng-dev/atscope-releases/total)
![Downloads latest](https://img.shields.io/github/downloads/yangpeng-dev/atscope-releases/latest/total)

English | [中文](README.zh-CN.md)

Release packages of ATScope, a viewer for Apple ATS (Accessory Test System) captures that can also capture Bluetooth and Wi-Fi traffic live from an iPhone over USB.

[![ATScope message list](docs/screenshots/mac-list.png)](docs/screenshots/mac-list.png)

## Try it in the browser

No install needed: open <https://yangpeng-dev.github.io/atscope-web/>, drop an `.ats` file into the page and browse it. Files are parsed locally in your browser (WebAssembly) and are never uploaded. The web viewer renders with the same code as the desktop app, so what you see matches.

| Platform | Package |
|---|---|
| macOS | `atscope-<version>-macos-<arch>.dmg` (install), `atscope-<version>-macos-<arch>.zip` (in-app update) |
| Windows | `atscope-<version>-windows-<arch>.zip` (portable, unzip and run) |
| Linux | `atscope-<version>-linux-<arch>.AppImage`, `atscope_<version>_<arch>.deb`, `atscope-<version>-1.<arch>.rpm`, `atscope-<version>-linux-<arch>.tar.gz` |

Every release carries `SHA256SUMS` and its minisign signature `SHA256SUMS.minisig`. The app verifies both before installing an update. To check a download by hand:

```
minisign -Vm SHA256SUMS -P RWRPEkF8Vr6wEMusaKr3XZ9GD8HiS35spynF6sCcDcYZ5M8t9n2WVlnj
shasum -a 256 -c SHA256SUMS --ignore-missing
```
