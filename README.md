<p align="center">
  <img src="banner.png?v=1.0.15-2" alt="MUMU性能监控">
</p>

<p align="center">
  <b>Windows 实时性能监控悬浮窗</b><br>
  FPS · 1% Low · GPU · VRAM · CPU · 内存 · 主板/芯片组
</p>

<p align="center">
  <a href="https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/latest"><b>⬇️ 下载最新版 v1.0.15（Windows x64）</b></a><br>
  <sub>当前版本 <b>v1.0.15</b> · 上一版本 <a href="https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/tag/v1.0.14">v1.0.14</a></sub>
</p>

> 本仓库仅用于发布安装包、版本说明和界面预览，**不包含程序源代码**。

## 版本历史

| 版本 | 状态 | 更新内容 |
| --- | --- | --- |
| [v1.0.15](https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/tag/v1.0.15) | 当前版本 | 新增 **VRAM 温度 / 占用率**、**Intel PCH 与 AMD 芯片组兼容**；PawnIO 自动安装 |
| [v1.0.14](https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/tag/v1.0.14) | 上一版本 | 新增 **南桥温度** 检测 |
| [v1.0.13](https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/tag/v1.0.13) | 旧版本 | 新增 1% Low 帧率显示、关于页面与设置弹窗优化等 |

## v1.0.15 更新内容

- **GPU 显卡框新增 VRAM 占用率与 VRAM 温度**，并调整顺序为：`GPU 占用率` → `GPU 温度` → `VRAM 占用率` → `VRAM 温度` → `风扇转速`。
  - VRAM 温度：NVIDIA 优先读取 GPU Memory Junction，AMD / Intel 使用 GPU Memory 温度；显卡没有显存温度传感器时显示 `--`。
  - VRAM 占用率：优先读取 GPU Memory Load，缺失时用已用 / 总显存计算。
- **新增 Intel PCH 专用温度读取**：使用 PawnIO 官方 `IntelPCHThermal` 模块读取 Intel PCH 内部温度（支持 PWRM 与旧款 TBAR 两种设备路径）。
- **主板/芯片组温度兼容性提高**：Intel / AMD 平台统一支持；有 ASUS AsIO3 时读取 AMD Promontory 21 芯片组，否则自动回退 LibreHardwareMonitor 的主板/芯片组温度，**不再强制要求 Armoury Crate**。「主板 南桥」组已改名为「主板/芯片组」。
- **旧 AMD 平台 CPU 温度兼容**：AM3 / AM3+ 等平台 LHM 不提供核心温度时，回退到主板 SuperIO 的 CPU / Socket 温度。
- **首次运行自动安装 PawnIO**：以管理员身份启动时会静默安装随包的官方 PawnIO 2.2.0 驱动，不需要手动运行安装脚本；发布包目录也移除了测试脚本和驱动安装包。
- 扩大主板温度回退范围，包含 Northbridge / System / Motherboard / Mainboard / Auxiliary 等传感器。
- 「关于」页面版本更新到 v1.0.15，补充 PawnIO / PawnIO Modules 开源引用；使用说明和 README 同步更新。

## 简介

**MUMU性能监控** 是一个轻量、可拖动、始终置顶的 Windows 桌面性能监控悬浮窗。
它把游戏和日常使用中最常看的指标集中在一个小窗口里，随时看一眼就能了解当前机器状态。

## 功能特性

- **实时帧率**：自动获取前台画面的实时 FPS，并显示 **1% Low**（最近 5 秒内按时间占比取最慢 1% 的帧率）；在部分环境下会降级显示显示器刷新率。
- **GPU 监控**：GPU 占用率、GPU 温度、VRAM 占用率、VRAM 温度、风扇转速。
- **CPU 监控**：占用率、温度、频率；AM3 / AM3+ 等旧平台可回退到主板 CPU / Socket 温度。
- **内存监控**：占用率、温度（DDR4 / DDR5 SPD 温度传感器）。
- **主板/芯片组温度**：Intel 平台优先通过 PawnIO IntelPCHThermal 模块读取 PCH 温度；AMD 平台有 AsIO3 时读取 Promontory 21，否则使用 LHM 的芯片组 / 主板温度；读不到时显示 `--`。
- **黑色 / 白色主题**：一键切换深色和浅色外观。
- **自定义透明度**：20%～100% 实时调节，背景和文字一起变化。
- **收起模式**：收起后只显示帧率、1% Low 与 GPU / CPU / RAM 占用率，适合常驻桌面角落。
- **置顶与拖动**：窗口始终置顶，按住任意位置即可拖动。
- **启动权限可选**：每次询问 / 默认管理员 / 默认普通用户，开机自启动也可在设置中开启。
- **设置、免责声明与关于**：在设置中统一管理，并显示版本、作者和开源组件信息。

## 界面预览

<p align="center">
  <img src="preview-dark.png?v=1.0.15" width="300" alt="深色主题">
  <img src="preview-light.png?v=1.0.15" width="300" alt="浅色主题">
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <img src="preview-settings.png?v=1.0.15" width="300" alt="设置与关于">
    </td>
    <td align="center" valign="top">
      <img src="preview-collapsed.png?v=1.0.15" width="360" alt="收起模式"><br>
      <img src="preview-permission.png?v=1.0.15" width="450" alt="启动权限询问">
    </td>
  </tr>
</table>

## 下载与安装

1. 打开 [Releases](https://github.com/mumu20030802/MUMU-Performance-Monitor/releases) 页面，下载最新的 `MUMU-Performance-Monitor-v1.0.15-win64.zip`。上一版本 v1.0.14 仍保留在它的 [Release 页面](https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/tag/v1.0.14)。
2. 将压缩包完整解压到任意文件夹。
3. **保持 `MUMU-Performance-Monitor.exe` 与 `_internal` 文件夹在同一目录**，双击 `MUMU-Performance-Monitor.exe` 启动即可。

> 本项目为免安装绿色版，不需要运行安装程序；请不要只复制 exe，否则程序无法正常启动。
>
> 以管理员身份首次启动时，程序会自动静默安装随包的 PawnIO 传感器驱动（安装器、许可证和模块源码位于 `_internal`）。
>
> `v1.0.13` 及更早版本的 exe 名称为 `MUMU性能监控.exe`；`v1.0.14` 起改为 ASCII 的 `MUMU-Performance-Monitor.exe`，界面名称仍为「MUMU性能监控」。

### 系统要求

- Windows 10 / 11 64 位
- 建议以管理员权限运行，以便读取 CPU、内存、主板/芯片组温度并启用完整的帧率采集
- 普通权限也可运行，此时内存温度、CPU 温度和主板/芯片组温度会显示 `--`
- 主板/芯片组温度：Intel 平台使用 PawnIO IntelPCHThermal 模块；AMD 平台有 AsIO3 时读取 Promontory 21 芯片组，否则回退到 LibreHardwareMonitor；仍然不可用时显示 `--`
- 内存温度需要 DDR4 / DDR5 内存条的 SPD 温度传感器；DDR3 通常无法读取
- 如果程序文件夹带有 Windows 的 `Low Mandatory Level`（部分下载 / 沙盒目录），程序会以低完整性运行，ASIO3 与开机自启动写入会被系统拒绝；请将整个文件夹移到普通目录，或以管理员身份执行 `icacls "<程序文件夹>" /setintegritylevel (OI)(CI)High /T` 后重新启动

### 首次启动

- 首次启动会弹出「是否以管理员身份启动？」询问窗口。
- 需要先勾选「我已阅读并同意」，才可以选择「是」或「否」。
- 点击《免责声明》可以查看完整条款。
- 若当前不是管理员，选择「是」会请求 Windows UAC 提权；选择「否」则以普通权限启动。
- 也可以在设置中改为默认管理员、默认普通用户或每次询问（下次启动生效）。
- 如果系统还没有 PawnIO 驱动，以管理员身份启动时会自动静默安装；安装失败或提示需要重启时，重启电脑后再试。

> 本版本尚未进行数字签名，Windows SmartScreen 可能提示未知发布者。点击「更多信息 → 仍要运行」即可。

## 使用说明

- **拖动**：按住窗口任意位置拖动。
- **收起 / 展开**：点击标题栏右侧的箭头按钮。
- **切换主题**：点击月亮 / 太阳按钮切换黑色和白色主题。
- **设置**：点击齿轮按钮，可设置开机自启动、启动权限和透明度，也可以查看关于信息。
- **退出**：在窗口上点击右键，选择退出。
- **开机自启动**：在设置中勾选「开机自启动」后会为当前用户写入启动项。

## 常见问题

**为什么 VRAM 温度显示 `--`？**

部分显卡或核显没有可读的显存温度传感器。NVIDIA 优先读取 GPU Memory Junction，AMD / Intel 读取 GPU Memory；传感器不存在时程序显示 `--`。VRAM 占用率通常仍可读取。

**为什么内存温度和 CPU 温度显示 `--`？**

请先确认是否以管理员权限启动。内存温度还需要 DDR4 / DDR5 内存条的 SPD 温度传感器支持；DDR3 内存条通常没有温度传感器，会一直显示 `--`。AM3 / AM3+ 等旧平台 CPU 核心温度在 LHM 0.9.6 中不可用，程序会回退到主板 CPU / Socket 温度。

**为什么内存温度显示的是主板温度或 `--`？**

DDR3 内存条通常没有 SPD 温度传感器，Windows 下也没有通用接口读取 DDR3 的温度。DDR4 / DDR5 需要内存条本身带温度传感器。

**为什么主板/芯片组温度显示 `--`？**

请先确认以管理员权限启动。Intel 平台依赖 PawnIO 的 IntelPCHThermal 模块，AMD 平台优先尝试 AsIO3，然后回退到 LibreHardwareMonitor 的芯片组 / 主板传感器。旧平台或部分主板本身没有可用的芯片组温度传感器时，程序会显示主板/系统温度或 `--`。

如果在程序文件夹位于低完整性目录（`Low Mandatory Level`），Windows 会拒绝 ASIO3 初始化和开机自启动写入。请把整个文件夹移到普通目录，或以管理员身份执行：

```powershell
icacls "<程序文件夹>" /setintegritylevel (OI)(CI)High /T
```

然后重新启动程序。

**为什么 GPU 风扇转速显示 `--`？**

部分显卡在待机或低负载时会停转（智能启停），此时读不到转速属于正常现象。

**第一次启动没有温度数据？**

程序会在后台静默安装 PawnIO 驱动；等待安装完成后重新打开程序即可。如果仍显示 `--`，请确认是以管理员身份运行，并查看程序目录 `_internal\pawnio` 是否存在安装器。

**为什么帧率显示的是 60 而不是实际游戏帧率？**

帧率读取依赖 PresentMon 或桌面复制。若当前环境无法实时捕获，程序会降级显示显示器的刷新率，因此看起来是 60。以管理员权限运行通常能改善帧率读取效果。

**1% Low 和帧率有什么区别？**

帧率是当前画面的平均帧率；1% Low 是最近 5 秒内按时间占比统计的最慢 1% 帧率，用于观察短时卡顿，通常会低于平均帧率。它采用 MSI Afterburner / CapFrameX 的时间占比口径，个别占比不足 1% 的极慢帧不一定会被计入。

**程序会联网或上传数据吗？**

不会。本程序只在本机读取系统指标，没有账号登录、云同步或联网上传功能。

## 关于

- **程序版本**：v1.0.15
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
- [PawnIO](https://github.com/namazso/PawnIO)（GPL-2.0-or-later，附特殊例外）
- [PawnIO Modules](https://github.com/namazso/PawnIO.Modules)（LGPL-2.1-or-later；使用官方 IntelPCHThermal 模块）
- [RAMSPDToolkit](https://github.com/Blacktempel/RAMSPDToolkit)（Blacktempel，MPL-2.0）
- [DiskInfoToolkit](https://github.com/Blacktempel/DiskInfoToolkit)（Blacktempel，MPL-2.0）
- [BlackSharp.Core](https://github.com/Blacktempel/BlackSharp)（Blacktempel，MPL-2.0）
- [HidSharp](https://github.com/IntergatedCircuits/HidSharp)（James F. Bellinger，Apache-2.0）
- [Task Scheduler Managed Wrapper](https://github.com/dahall/TaskScheduler)（David Hall，MIT）
- [Microsoft .NET libraries](https://github.com/dotnet/runtime)（Microsoft，MIT）
- [PresentMon](https://github.com/GameTechDev/PresentMon)（Intel，MIT）

**1% Low 计算口径参考**

- [CapFrameX](https://github.com/CXWorld/CapFrameX)（MIT；仅作为 1% Low 计算口径参考，未使用其代码）

**主板/芯片组温度参考**

- [Linux kernel prom21-xhci 驱动](https://github.com/torvalds/linux/blob/master/drivers/hwmon/prom21-xhci.c)（GPL-2.0；仅参考 xHCI 温度寄存器访问顺序与换算公式，未包含其代码）

**构建 / 打包**

- [PyInstaller](https://github.com/pyinstaller/pyinstaller)（PyInstaller Development Team，GPL-2.0 + bootloader exception）

以上组件按其各自的开源许可证分发，版权归原作者所有。

---

<p align="center">
  <sub>本仓库仅用于发布程序安装包与介绍，不包含源代码。</sub>
</p>
