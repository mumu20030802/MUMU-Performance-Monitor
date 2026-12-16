<p align="center">
  <img src="banner.png" alt="MUMU性能监控">
</p>

<p align="center">
  <b>Windows 实时性能监控悬浮窗</b><br>
  FPS · 1% Low · GPU · CPU · 内存 · 南桥温度
</p>

<p align="center">
  <a href="https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/latest"><b>⬇️ 下载最新版 v1.0.14（Windows x64）</b></a><br>
  <sub>当前版本 <b>v1.0.14</b> · 上一版本 <a href="https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/tag/v1.0.13">v1.0.13</a></sub>
</p>

> 本仓库仅用于发布安装包、版本说明和界面预览，**不包含程序源代码**。

## 版本历史

| 版本 | 状态 | 更新内容 |
| --- | --- | --- |
| [v1.0.14](https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/tag/v1.0.14) | 当前版本 | 新增 **南桥温度** 检测 |
| [v1.0.13](https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/tag/v1.0.13) | 上一版本 | 新增 1% Low 帧率显示、关于页面与设置弹窗优化等 |

## v1.0.14 更新内容

- **新增「主板 南桥 / 温度」检测**：AMD Promontory 21 平台通过系统已安装的 **ASUS AsIO3** 驱动读取芯片组内部温度；其他平台优先回退 LibreHardwareMonitor 的 Southbridge / Chipset / PCH 传感器。
- 可执行文件调整为 ASCII 名称 `MUMU-Performance-Monitor.exe`，界面、窗口标题和桌面快捷方式仍显示「MUMU性能监控」；这是在当前环境下让 ASIO3 正常初始化所需的兼容调整。
- 新增开机自启动路径自动修复：移动或升级程序文件夹后，运行一次程序即可自动更新自启动路径。
- 「关于」页面版本更新到 v1.0.14，并补充 prom21-xhci 参考。
- 更新使用说明、README 与打包说明。

## 简介

**MUMU性能监控** 是一个轻量、可拖动、始终置顶的 Windows 桌面性能监控悬浮窗。
它把游戏和日常使用中最常看的指标集中在一个小窗口里，随时看一眼就能了解当前机器状态。

## 功能特性

- **实时帧率**：自动获取前台画面的实时 FPS，并显示 **1% Low**（最近 5 秒内按时间占比取最慢 1% 的帧率）；在部分环境下会降级显示显示器刷新率。
- **GPU 监控**：占用率、温度、风扇转速。
- **CPU 监控**：占用率、温度、频率。
- **内存监控**：占用率、温度。
- **南桥温度**：AMD Promontory 21 平台读取主板芯片组（南桥）内部温度；需要 Armoury Crate 提供的 ASUS AsIO3 驱动与管理员权限，其他平台回退 LHM 或显示 `--`。
- **黑色 / 白色主题**：一键切换深色和浅色外观。
- **自定义透明度**：20%～100% 实时调节，背景和文字一起变化。
- **收起模式**：收起后只显示帧率、1% Low 与 GPU / CPU / RAM 占用率，适合常驻桌面角落。
- **置顶与拖动**：窗口始终置顶，按住任意位置即可拖动。
- **启动权限可选**：每次询问 / 默认管理员 / 默认普通用户，开机自启动也可在设置中开启。
- **设置、免责声明与关于**：在设置中统一管理，并显示版本、作者和开源组件信息。

## 界面预览

<p align="center">
  <img src="preview-dark.png" width="300" alt="深色主题">
  <img src="preview-light.png" width="300" alt="浅色主题">
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <img src="preview-settings.png" width="300" alt="设置与关于">
    </td>
    <td align="center" valign="top">
      <img src="preview-collapsed.png" width="360" alt="收起模式"><br>
      <img src="preview-permission.png" width="450" alt="启动权限询问">
    </td>
  </tr>
</table>

## 下载与安装

1. 打开 [Releases](https://github.com/mumu20030802/MUMU-Performance-Monitor/releases) 页面，下载最新的 `MUMU-Performance-Monitor-v1.0.14-win64.zip`。上一版本 v1.0.13 仍保留在它的 [Release 页面](https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/tag/v1.0.13)。
2. 将压缩包完整解压到任意文件夹。
3. **保持 `MUMU-Performance-Monitor.exe` 与 `_internal` 文件夹在同一目录**，双击 `MUMU-Performance-Monitor.exe` 启动即可。

> 本项目为免安装绿色版，不需要运行安装程序；请不要只复制 exe，否则程序无法正常启动。
>
> `v1.0.13` 及更早版本的 exe 名称为 `MUMU性能监控.exe`；`v1.0.14` 起改为 ASCII 的 `MUMU-Performance-Monitor.exe`，界面名称仍为「MUMU性能监控」。

### 系统要求

- Windows 10 / 11 64 位
- 建议以管理员权限运行，以便读取 CPU / 内存温度并启用完整的帧率采集
- 普通权限也可运行，此时内存温度和 CPU 温度会显示 `--`
- 南桥温度：AMD Promontory 21（B650 / B850 / X870 等）需要系统已安装 Armoury Crate（提供 ASUS AsIO3 驱动）并具有管理员权限；其他平台优先回退 LibreHardwareMonitor，无法读取时显示 `--`
- 如果程序文件夹带有 Windows 的 `Low Mandatory Level`（部分下载 / 沙盒目录），程序会以低完整性运行，ASIO3 与开机自启动写入会被系统拒绝；请将整个文件夹移到普通目录，或以管理员身份执行 `icacls "<程序文件夹>" /setintegritylevel (OI)(CI)High /T` 后重新启动

### 首次启动

- 首次启动会弹出「是否以管理员身份启动？」询问窗口。
- 需要先勾选「我已阅读并同意」，才可以选择「是」或「否」。
- 点击《免责声明》可以查看完整条款。
- 若当前不是管理员，选择「是」会请求 Windows UAC 提权；选择「否」则以普通权限启动。
- 也可以在设置中改为默认管理员、默认普通用户或每次询问（下次启动生效）。
- 南桥温度还需要系统已安装 Armoury Crate（ASUS AsIO3 驱动）；普通权限下显示 `--`。

> 本程序未做数字签名，Windows SmartScreen 可能提示未知发布者。点击「更多信息 → 仍要运行」即可。

## 使用说明

- **拖动**：按住窗口任意位置拖动。
- **收起 / 展开**：点击标题栏右侧的箭头按钮。
- **切换主题**：点击月亮 / 太阳按钮切换黑色和白色主题。
- **设置**：点击齿轮按钮，可设置开机自启动、启动权限和透明度，也可以查看关于信息。
- **退出**：在窗口上点击右键，选择退出。
- **开机自启动**：在设置中勾选「开机自启动」后会为当前用户写入启动项。

## 常见问题

**为什么内存温度和 CPU 温度显示 `--`？**

请先确认是否以管理员权限启动。内存温度还需要 DDR5 内存条的 SPD 温度传感器支持；如果内存条不支持或传感器不可用，就会一直显示 `--`。

**为什么南桥温度显示 `--`？**

请先确认是以管理员权限启动，并且系统已安装 Armoury Crate（需要 ASUS AsIO3 驱动）。AMD Promontory 21 平台通过 AsIO3 读取芯片组内部温度；LibreHardwareMonitor 在部分主板上不暴露该传感器，其他平台会回退到 LHM，读不到时显示 `--`。

如果程序文件夹位于低完整性目录（`Low Mandatory Level`），Windows 会拒绝 ASIO3 初始化，南桥温度和开机自启动都无法工作。请把整个文件夹移到普通目录，或以管理员身份执行：

```powershell
icacls "<程序文件夹>" /setintegritylevel (OI)(CI)High /T
```

然后重新启动程序。

**为什么 GPU 风扇转速显示 `--`？**

部分显卡在待机或低负载时会停转（智能启停），此时读不到转速属于正常现象。

**为什么帧率显示的是 60 而不是实际游戏帧率？**

帧率读取依赖 PresentMon 或桌面复制。若当前环境无法实时捕获，程序会降级显示显示器的刷新率，因此看起来是 60。以管理员权限运行通常能改善帧率读取效果。

**1% Low 和帧率有什么区别？**

帧率是当前画面的平均帧率；1% Low 是最近 5 秒内按时间占比统计的最慢 1% 帧率，用于观察短时卡顿，通常会低于平均帧率。它采用 MSI Afterburner / CapFrameX 的时间占比口径，个别占比不足 1% 的极慢帧不一定会被计入。

**程序会联网或上传数据吗？**

不会。本程序只在本机读取系统指标，没有账号登录、云同步或联网上传功能。

## 关于

- **程序版本**：v1.0.14
- **作者**：MUMU_暮木（Developer & Designer）
- **工作室**：MUMU AUDIO
- **版权**：Copyright © 2026 MUMU AUDIO. All rights reserved.

## 开源引用

本程序使用了以下开源组件，感谢原作者和贡献者：

**运行依赖**

- [Python](https://www.python.org/)（Python Software Foundation，PSF-2.0）
- [PySide6 / Qt for Python](https://doc.qt.io/qtforpython-6/)（Qt Group，LGPL-3.0）
- [pythonnet](https://github.com/pythonnet/pythonnet)（Python.NET contributors，MIT）
- [clr-loader](https://github.com/pythonnet/clr-loader)（Benedikt Reinartz，MIT）
- [cffi](https://github.com/python-cffi/cffi)（Armin Rigo & contributors，MIT；内含 libffi）
- [psutil](https://github.com/giampaolo/psutil)（Giampaolo Rodola，BSD-3-Clause）
- [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor)（LHM contributors，MPL-2.0）
- [RAMSPDToolkit](https://github.com/Blacktempel/RAMSPDToolkit)（Blacktempel，MPL-2.0）
- [DiskInfoToolkit](https://github.com/Blacktempel/DiskInfoToolkit)（Blacktempel，MPL-2.0）
- [BlackSharp.Core](https://github.com/Blacktempel/BlackSharp)（Blacktempel，MPL-2.0）
- [HidSharp](https://github.com/IntergatedCircuits/HidSharp)（James F. Bellinger，Apache-2.0）
- [Task Scheduler Managed Wrapper](https://github.com/dahall/TaskScheduler)（David Hall，MIT）
- [Microsoft .NET libraries](https://github.com/dotnet/runtime)（Microsoft，MIT）
- [PresentMon](https://github.com/GameTechDev/PresentMon)（Intel，MIT）

**1% Low 计算口径参考**

- [CapFrameX](https://github.com/CXWorld/CapFrameX)（MIT；仅作为 1% Low 计算口径参考，未使用其代码）

**南桥温度参考**

- [prom21-xhci 驱动](https://github.com/torvalds/linux/blob/master/drivers/hwmon/prom21-xhci.c)（GPL-2.0；仅作为南桥温度读取协议参考，未使用其代码）

**构建 / 打包**

- [PyInstaller](https://github.com/pyinstaller/pyinstaller)（PyInstaller Development Team，GPL-2.0 + bootloader exception）

以上组件按其各自的开源许可证分发，版权归原作者所有。

---

<p align="center">
  <sub>本仓库仅用于发布程序安装包与介绍，不包含源代码。</sub>
</p>
