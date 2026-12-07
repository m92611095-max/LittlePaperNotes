# 纸上小事 · Little Paper Notes

在桌面的纸卷上记下一件小事，点虚线撕下便签。做完后把便签拖进马桶，水流会把它卷走，随后弹出像素字「Achievement unlocked: No. 2」。

## 下载安装

- [Windows 免安装版 ZIP](https://github.com/m92611095-max/LittlePaperNotes/raw/refs/heads/main/downloads/PaperNotes-Windows-Portable.zip)，适用于 Windows 10 和 11，需要 .NET Framework 4.8 或更高版本。下载后右键选择「全部解压」，再双击 PaperNotes.exe 打开。
- [macOS 安装镜像 1.6](downloads/PaperNotes-macOS.dmg?raw=true)，适用于 macOS 12 或更高版本，包含 Intel 和 Apple 芯片版本。打开镜像，把应用拖入「应用程序」。

Mac 应用采用本地签名，未经 Apple 公证。Windows 应用未做发布者签名。

## 桌面上的操作

在纸面输入文字，向下拖纸边可以加长。点虚线把纸撕下来，拖动便签摆放位置，双击可以继续编辑。用完拖进马桶。重新打开应用可以查看「记录中」和「已冲走」。便签保存在使用者自己的电脑上。

Windows 版可在「我的记录」中将桌面组件设为 100%、150% 或 200%。

## 源码

macOS 使用 Swift 和 AppKit，入口为 macos/Paper.swift。Windows 桌面应用使用 C# 和 WPF，入口为 windows/Desk.cs，安装程序位于 windows/Setup.cs。两端的绘图资源位于 assets。
