<p align="center">
  <b>Windows 实时性能监控悬浮窗</b><br>
  FPS · 1% Low · GPU · VRAM · CPU · 内存 · 网络 · 主板/芯片组
</p>

<p align="center">
  <a href="https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/latest"><b>⬇️ 下载最新版 v1.0.18（Windows x64）</b></a><br>
  <sub>当前版本 <b>v1.0.18</b> · 上一版本 <a href="https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/tag/v1.0.17">v1.0.17</a></sub>
</p>

> 本仓库仅用于发布安装包、版本说明和界面预览，**不包含程序源代码**。

## 版本历史

| 版本 | 状态 | 更新内容 |
| --- | --- | --- |
| [v1.0.18](https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/tag/v1.0.18) | 当前版本 | 新增完整 / 收起 / 极简单行 HUD、半透明磨砂玻璃和大圆角；更直观的模式按钮，极简 HUD 跟随主题与透明度 |
| [v1.0.17](https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/tag/v1.0.17) | 上一版本 | 液态玻璃界面、系统托盘、网络延迟与上下行速率、圆形透明度拉杆；修复免责声明焦点虚线框 |
| [v1.0.16](https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/tag/v1.0.16) | 旧版本 | 修复 NVIDIA App 冲突、单实例运行、设置页开源引用折叠；修复透明度与窗口收起异常 |
| [v1.0.15](https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/tag/v1.0.15) | 旧版本 | 新增 **VRAM 温度 / 占用率**、**Intel PCH 与 AMD 芯片组兼容**；PawnIO 自动安装 |
| [v1.0.14](https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/tag/v1.0.14) | 旧版本 | 新增 **南桥温度** 检测 |
| [v1.0.13](https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/tag/v1.0.13) | 初始版本 |  |

## v1.0.18 更新内容

- **新增单行极简 HUD**：独立置顶的极简单行模式，显示 `FPS`、`1%LOW`、`GPU`、`CPU`、`NET` 五项指标；固定在当前显示器右上角，顶部、右侧各保留与完整 / 收起模式一致的 8px 留白。不显示标题栏，只保留黑白主题、设置、返回三个图标按钮，其余区域鼠标穿透。
- **固定列宽与右对齐数值**：五个指标各有固定列宽，以竖线分隔；数值在固定槽位内右对齐，位数增加时向左扩展，单位、相邻列和分隔线保持固定。`1%LOW` 去掉 `FPS` 单位并收紧列宽，整体 HUD 宽度收窄到 548px。
- **半透明磨砂玻璃**：极简 HUD 实时截取并柔焦模糊后方画面，再叠加与完整 / 收起模式同一套黑白主题的 `panel_bg` 颜色；自带大圆角与玻璃高光描边，窗口像素具有真实半透明，不依赖 Windows 系统透明效果。
- **主题与透明度同步**：极简 HUD 使用和完整 / 收起相同的 `value`、`label`、按钮与描边颜色；设置里的透明度滑杆对三种模式的背景和文字均实时生效（20%～100%）。
- **更直观的模式切换**：原来的三态循环按钮拆成独立的「收起 / 展开」按钮和「极简 HUD」按钮（三条渐短横线图标），点击可直接进入极简。极简 HUD 的返回按钮使用相同图标：从完整 / 展开进入就返回完整，从收起进入就返回收起，并恢复进入前的位置。收起模式宽度调整为 262px，标题栏不拥挤。
- README、使用说明与「关于」版本同步更新到 v1.0.18。

## v1.0.17 更新内容

- **液态玻璃质感界面**：黑白主题均采用多层半透明渐变、柔和高光描边、更大圆角与胶囊按钮；设置、免责声明、权限询问和提示气泡同步适配。
- **新增系统托盘**：主窗口不再出现在任务栏和 Alt+Tab；托盘图标位于系统通知区域（可能收进隐藏图标区）。左键单击切换显示 / 隐藏，右键菜单提供显示、隐藏、设置和退出。关闭窗口默认隐藏到托盘，需在窗口或托盘菜单选择「退出」才真正退出。
- **新增网络监测**：显示当前延迟、实时上行速率、实时下行速率，收起模式显示延迟。延迟通过 ICMP 探测公共 DNS 获取，上下行统计所有在线非回环网卡流量；网络卡片只显示延迟与速率。
- **透明度拉杆**：改为自绘的 13×13 逻辑像素正圆玻璃拉杆，带渐变高光，不再出现椭圆。
- **修复免责声明焦点虚线框**：点击《免责声明》以及开源引用链接后不再残留虚线焦点框。
- README、使用说明与「关于」版本同步更新到 v1.0.17。

## 简介

**MUMU性能监控** 是一个轻量、可拖动、始终置顶的 Windows 桌面性能监控悬浮窗。
它把游戏和日常使用中最常看的指标集中在一个小窗口里，随时看一眼就能了解当前机器状态。
v1.0.18 起提供完整、收起和单行极简 HUD 三种显示模式。

## 功能特性

- **实时帧率**：通过 DXGI Desktop Duplication 获取实时 FPS，并显示 **1% Low**（最近 5 秒内按时间占比取最慢 1% 的帧率）；在部分环境下会降级显示显示器刷新率。不启动 PresentMon/ETW，可与 NVIDIA App 的性能统计浮窗同时使用。
- **GPU 监控**：GPU 占用率、GPU 温度、VRAM 占用率、VRAM 温度、风扇转速。
- **CPU 监控**：占用率、温度、频率；AM3 / AM3+ 等旧平台可回退到主板 CPU / Socket 温度。
- **内存监控**：占用率、温度（DDR4 / DDR5 SPD 温度传感器）。
- **主板/芯片组温度**：Intel 平台优先通过 PawnIO IntelPCHThermal 模块读取 PCH 温度；AMD 平台有 AsIO3 时读取 Promontory 21，否则使用 LHM 的芯片组 / 主板温度；读不到时显示 `--`。
- **网络监测**：当前延迟、实时上行速率、实时下行速率。延迟通过 ICMP 探测公共 DNS 获取；上下行统计在线非回环网卡的流量，包含系统其他程序。
- **液态玻璃主题**：黑色 / 白色主题一键切换，采用半透明渐变、柔和高光描边与圆角玻璃卡片。
- **单行极简 HUD**：独立置顶的单行显示 `FPS`、`1%LOW`、`GPU`、`CPU`、`NET`；固定在当前显示器右上角，顶部、右侧保留 8px 留白。五个指标固定列宽、数值右对齐、竖线分隔。
- **半透明磨砂玻璃**：极简 HUD 实时截取并柔焦模糊后方画面，再叠加与完整 / 收起模式同一套主题的颜色；真实半透明，圆角抗锯齿，带主题高光描边。
- **更直观的模式切换**：标题栏有独立的收起 / 展开按钮和极简 HUD 按钮；极简 HUD 的返回按钮与进入按钮同图标，从完整 / 展开进入即返回完整、从收起进入即返回收起，并恢复进入前的位置。
- **自定义透明度**：20%～100% 实时调节，完整 / 收起 / 极简三种模式的背景和文字一起变化。
- **收起模式**：收起后只显示帧率、1% Low、GPU / CPU / RAM 占用率与延迟，适合常驻桌面角落。
- **置顶与拖动**：完整 / 收起模式始终置顶，按住任意位置即可拖动；极简 HUD 固定在右上角不能拖动，除黑白主题、设置、返回三个按钮外整窗鼠标穿透。
- **启动权限可选**：每次询问 / 默认管理员 / 默认普通用户，开机自启动也可在设置中开启。
- **单实例运行**：同一 Windows 会话只允许一个实例，重复双击 exe 或快捷方式不会启动新的悬浮窗。
- **系统托盘运行**：不占用任务栏按钮；托盘图标可显示 / 隐藏窗口、打开设置或退出。
- **设置、免责声明与关于**：在设置中统一管理，并显示版本、作者和折叠的开源组件信息。

## 界面预览

<p align="center">
  <img src="preview-dark.png?v=1.0.18" width="300" alt="深色主题">
  <img src="preview-light.png?v=1.0.18" width="300" alt="浅色主题">
</p>

<p align="center">
  <img src="preview-mini.png?v=1.0.18" width="480" alt="单行极简 HUD">
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <img src="preview-settings.png?v=1.0.18" width="300" alt="设置与关于">
    </td>
    <td align="center" valign="top">
      <img src="preview-collapsed.png?v=1.0.18" width="360" alt="收起模式"><br>
      <img src="preview-permission.png?v=1.0.18" width="450" alt="启动权限询问">
    </td>
  </tr>
</table>

## 下载与安装

1. 打开 [Releases](https://github.com/mumu20030802/MUMU-Performance-Monitor/releases) 页面，下载最新的 `MUMU-Performance-Monitor-v1.0.18-win64.zip`。上一版本 v1.0.17 仍保留在它的 [Release 页面](https://github.com/mumu20030802/MUMU-Performance-Monitor/releases/tag/v1.0.17)。
2. 将压缩包完整解压到任意文件夹。
3. **保持 `MUMU-Performance-Monitor.exe` 与 `_internal` 文件夹在同一目录**，双击 `MUMU-Performance-Monitor.exe` 启动即可。

> 本项目为免安装绿色版，不需要运行安装程序；请不要只复制 exe，否则程序无法正常启动。
>
> 以管理员身份首次启动时，程序会自动静默安装随包的 PawnIO 传感器驱动（安装器、许可证和模块源码位于 `_internal`）。
>
> `v1.0.13` 及更早版本的 exe 名称为 `MUMU性能监控.exe`；`v1.0.14` 起改为 ASCII 的 `MUMU-Performance-Monitor.exe`，界面名称仍为「MUMU性能监控」。


### 系统要求

- Windows 10 / 11 64 位
- 建议以管理员权限运行，以便读取 CPU、内存、主板/芯片组温度；从旧版升级时，管理员权限也可用于清理旧版残留的 ETW 会话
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
- 同一 Windows 会话只允许运行一个实例；程序已在运行时，再次双击 exe 或快捷方式会直接退出。
- 主窗口不再占用任务栏；运行后请在 Windows 通知区域（可能收进隐藏图标区，可点击任务栏的 `^` 查看）找到托盘图标。左键单击可切换显示 / 隐藏；右键菜单可打开设置或退出。
- 关闭窗口默认只隐藏到托盘，要真正退出请在监控窗口右键菜单或托盘菜单选择「退出监控」/「退出 MUMU性能监控」。
- 从 v1.0.17 或更早版本升级时，请先退出旧版，再启动 v1.0.18；新版以管理员身份启动时会自动尝试清理旧版残留的 `PM_Monitor` 会话。

> 本版本尚未进行数字签名，Windows SmartScreen 可能提示未知发布者。点击「更多信息 → 仍要运行」即可。

## 使用说明

- **切换模式**：标题栏的收起 / 展开按钮只在完整与收起之间切换；点击三条渐短横线的极简 HUD 按钮可直接进入极简。极简 HUD 右侧的返回按钮与进入按钮使用同一个图标，点击后回到进入前的完整或收起模式。
- **极简 HUD**：固定在当前显示器右上角，显示 FPS、1%LOW、GPU、CPU、NET；固定列宽、数值右对齐、竖线分隔。可点击黑白主题、设置、返回三个按钮；其余区域鼠标穿透，不能拖动。
- **透明度**：在设置中调节 20%～100%，完整 / 收起 / 极简三种模式的背景和文字一起变化，拖动时实时预览。
- **拖动**：完整 / 收起模式按住窗口任意位置拖动；极简 HUD 不能拖动。
- **切换主题**：点击月亮 / 太阳按钮切换黑色和白色主题，极简 HUD 同步切换。
- **设置**：点击齿轮按钮，可设置开机自启动、启动权限和透明度，也可以查看关于信息。
- **开源引用**：设置中的「开源引用」默认折叠，点击标题行展开；展开后可在滚动列表中查看依赖组件、许可证和项目链接。
- **系统托盘**：左键单击托盘图标显示 / 隐藏窗口；右键托盘图标可选择「显示监控窗口」「隐藏到托盘」「设置」「退出」。
- **退出**：在监控窗口上点击右键选择「退出监控」，或右键托盘图标选择「退出」；关闭窗口默认只会隐藏到托盘。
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

帧率通过桌面复制读取显示输出。如果当前环境无法实时捕获（例如远程桌面或无桌面输出），程序会降级显示显示器的刷新率，因此看起来可能是 60。v1.0.16 不再使用 PresentMon/ETW。

**MUMU 和 NVIDIA App 的统计浮窗能同时使用吗？**

v1.0.16 已不再创建 PresentMon/ETW 会话，正常情况下可以与 NVIDIA App 的性能统计浮窗同时使用。若升级后 NVIDIA 的 FPS 仍显示 N/A，请确认旧版 v1.0.15 已退出，重启电脑后再试，或在管理员终端执行 `logman stop PM_Monitor -ets` 后重新打开 NVIDIA App。NVIDIA App 自身也有 FPS N/A 的已知问题；若清理旧会话并重启后仍没有数据，可尝试修复或重新安装 NVIDIA App。

**1% Low 和帧率有什么区别？**

帧率是当前画面的平均帧率；1% Low 是最近 5 秒内按时间占比统计的最慢 1% 帧率，用于观察短时卡顿，通常会低于平均帧率。它采用 MSI Afterburner / CapFrameX 的时间占比口径，个别占比不足 1% 的极慢帧不一定会被计入。

**程序会联网或上传数据吗？**

除了网络延迟检测外，本程序不主动联网。网络延迟检测约每秒向一个公共 DNS（`223.5.5.5` 或 `119.29.29.29`）发送一次不含个人数据的 ICMP Echo 探测包，用于显示当前延迟；不会上传监控数据。它没有账号登录、云同步或遥测上报功能。

**网络延迟和上下行速率是怎么来的？**

延迟是程序用 Windows ICMP API 测量到公共 DNS 的往返时间，约每秒一次；启动时会选择一个能响应的 DNS，之后持续探测同一目标，连续 8 次失败才尝试备用目标。它反映的是到该公共 DNS 的延迟，不是游戏服务器的延迟，也不是宽带测速。上下行速率来自 `psutil` 的本机网卡字节计数，统计所有在线非回环网卡，包含系统其他程序的流量。

## 关于

- **程序版本**：v1.0.18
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

**1% Low 计算口径参考**

- [CapFrameX](https://github.com/CXWorld/CapFrameX)（MIT；仅作为 1% Low 计算口径参考，未使用其代码）

**主板/芯片组温度参考**

- [Linux kernel prom21-xhci 驱动](https://github.com/torvalds/linux/blob/master/drivers/hwmon/prom21-xhci.c)（GPL-2.0；仅参考 xHCI 温度寄存器访问顺序与换算公式，未包含其代码）

**构建 / 打包**

- [PyInstaller](https://github.com/pyinstaller/pyinstaller)（PyInstaller Development Team，GPL-2.0 + bootloader exception）

**界面设计参考（未引入依赖或代码）**

- [liquid-glass-pyqt6](https://github.com/Xinzhe99/liquid-glass-pyqt6)（MIT）——参考其玻璃渐变、镜面高光、圆角与玻璃滑杆的视觉方向。
- [glass-refraction](https://github.com/Z1Code/glass-refraction)——参考其液态玻璃的高光边缘与折射层次思路。

以上组件按其各自的开源许可证分发，版权归原作者所有。

---

<p align="center">
  <sub>本仓库仅用于发布程序安装包与介绍，不包含源代码。</sub>
</p>
