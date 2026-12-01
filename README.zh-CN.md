# ATScope releases

![Release](https://img.shields.io/github/v/release/yangpeng-dev/atscope-releases)
![Downloads total](https://img.shields.io/github/downloads/yangpeng-dev/atscope-releases/total)
![Downloads latest](https://img.shields.io/github/downloads/yangpeng-dev/atscope-releases/latest/total)

[English](README.md) | 中文

ATScope 的发布包。ATScope 用来查看 Apple ATS（Accessory Test System）抓包，
也可以通过 USB 从 iPhone 实时抓取蓝牙和 Wi-Fi 流量。

[![ATScope 消息列表](docs/screenshots/mac-list.png)](docs/screenshots/mac-list.png)

## 网页版直接用

不用安装：打开 <https://yangpeng-dev.github.io/atscope-web/>，把 `.ats` 文件拖进页面就能看。
文件只在浏览器本地解析（WebAssembly），不会上传。网页版和桌面端用同一套渲染代码，
看到的内容是一致的。

| 平台 | 安装包 |
|---|---|
| macOS | `atscope-<版本>-macos-<arch>.dmg`（安装用）、`atscope-<版本>-macos-<arch>.zip`（程序内更新用） |
| Windows | `atscope-<版本>-windows-<arch>.zip`（便携版，解压即可运行） |
| Linux | `atscope-<版本>-linux-<arch>.AppImage`、`atscope_<版本>_<arch>.deb`、`atscope-<版本>-1.<arch>.rpm`、`atscope-<版本>-linux-<arch>.tar.gz` |

每个 Release 都附带 `SHA256SUMS` 和它的 minisign 签名 `SHA256SUMS.minisig`，
程序安装更新前会验证这两项。手动校验下载的文件：

```sh
minisign -Vm SHA256SUMS -P RWRPEkF8Vr6wEMusaKr3XZ9GD8HiS35spynF6sCcDcYZ5M8t9n2WVlnj
shasum -a 256 -c SHA256SUMS --ignore-missing
```
