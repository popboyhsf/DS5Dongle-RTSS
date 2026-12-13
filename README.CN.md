# 基于 DS5Dongle 的 RTSS 电量显示

[English](./README.md) · **简体中文**

在游戏里通过 RivaTuner Statistics Server（RTSS）查看 DualSense 或 DualSense Edge 的电量和充电状态，例如 `DualSense 90% (charging)`。Windows 托盘程序还内置离线配置页，可调整手柄设置和电量显示格式。

[下载 Windows x64 版](https://github.com/popboyhsf/DS5Dongle-RTSS/releases/latest/download/DS5DongleBattery-win-x64.zip)

## 运行环境

- Windows 10 或 11（x64），手柄已通过运行 [DS5Dongle v0.8.0](https://github.com/awalol/DS5Dongle) 固件的适配器连接到电脑。
- 游戏内显示需要单独安装 RTSS。离线配置页优先使用 Chrome，找不到 Chrome 时使用 Edge。

本项目独立维护 Windows 桌面程序。适配器固件和刷机说明由 [awalol/DS5Dongle](https://github.com/awalol/DS5Dongle) 提供。

## 快速开始

1. 如果拿到的是程序压缩包，请完整解压，保留与 `DS5DongleBattery.exe` 同级的 `web-0.8` 文件夹。如果下载的是源码，请先按下方说明构建。
2. 启动 RTSS，开启 **Show On-Screen Display**，然后运行 `DS5DongleBattery.exe`。
3. 打开游戏即可查看电量。程序每两秒读取一次，手柄断开时清除电量行，重新连接后恢复显示。右键单击托盘图标并选择 **退出** 可停止监测。

## 离线配置

双击托盘图标打开配置页，再次双击可将已有窗口恢复到前台。首次使用时，点击 **连接**，在浏览器中选择 DS5 Bridge 设备。本地页面需要单独授予 WebHID 权限。可在此调整常规配置、按键映射和快捷键，读取设置、保存到 Flash 或重连 USB。关闭窗口后，托盘程序继续运行。

程序仅在本机 `127.0.0.1:38508` 提供配置页，首次打开也可离线使用。如果网页文件缺失或校验失败，请重新完整解压程序包或重新构建。

在 **常规配置 → 操作 → RTSS** 中可以调整以下设置。

- **自定义显示文本**。输入模板后点击 **保存显示文本**，约两秒后生效。清空再保存可恢复默认显示。
- **登录 Windows 时自动启动托盘程序**。默认关闭，仅对当前账户生效。取消勾选立即移除启动项。程序移到新路径后，请在新位置重新勾选。如果曾在 Windows 的“启动应用”中禁用该程序，还需在那里重新启用。

托盘菜单、悬停提示、电量状态和 RTSS 连接提示跟随配置页语言，重启后沿用上次选择。首次启动时使用 Windows 显示语言，未支持的语言回退到英语。

## 电量显示模板

| 写法 | 电量 90%、充电时的显示 |
| --- | --- |
| 留空 | `DualSense 90% (charging)` |
| `D{电量}C` | `D90%C` |
| `D{数值}C` | `D90C` |
| `DS5 {电量} [{状态}]` | `DS5 90% [charging]` |

模板占位符可使用网页当前语言书写。切换语言会更新输入框中的已知占位符、提示和预览。四种写法在 RTSS 中都显示相同的英文状态，如 `90% [charging]`。自己输入的普通文字会原样保留。

| 网页语言 | 电量与状态模板 | 仅数字 |
| --- | --- | --- |
| 中文 | `{电量} [{状态}]` | `{数值}` |
| English | `{power} [{status}]` | `{value}` |
| Русский | `{заряд} [{статус}]` | `{значение}` |
| Français | `{batterie} [{état}]` | `{valeur}` |


支持重复占位符和单行文本，最多 120 个 UTF-16 单元。电量按固件的 10% 档位显示，充满显示 100%，未知电量用 `?` 表示。字符显示取决于 Windows ANSI 代码页与 RTSS 字体。模板保存在 `HKCU\Software\DS5DongleBattery\DisplayTemplate`，与适配器的 Flash 设置独立。

## 源码目录

- `src/` 存放托盘程序、手柄通信和 RTSS 显示逻辑，`tests/` 存放自动化测试。
- `resources/` 存放 Windows 图标和资源定义。
- `web/web-0.8/` 保留原版离线配置页，`web/rtss/` 存放自定义面板、样式和翻译。
- `cmake/` 存放资源校验与嵌入脚本，`vendor/` 存放第三方依赖。

## 从源码构建

安装 Visual Studio 2022 的“使用 C++ 的桌面开发”工作负载、Windows SDK 和 CMake 3.21 或更新版本。构建可离线完成，无需固件源码或 Pico SDK。在仓库根目录打开 PowerShell，运行以下命令。

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

运行 `build\Release\DS5DongleBattery.exe`。同一目录下包含使用说明、许可和完整的 `web-0.8` 目录。连接适配器和手柄后，可运行 `.\build\Release\battery_checks.exe --probe` 读取一次固件版本和电量。

## 来源与许可

| 组件 | 来源与许可 |
| --- | --- |
| 固件、设备协议 | 基于 [awalol/DS5Dongle v0.8.0](https://github.com/awalol/DS5Dongle/tree/77d378effcda11abee87f9be1ac31d6518e87560)。保留 © 2026 awalol 和随附的 [MIT 许可](./LICENSE)。 |
| 桌面代码、RTSS 文本设置 | 本项目新增代码采用 MIT。RTSS 共享内存布局参考已安装 SDK 的 RTSSSharedMemory.h。[公开槽位示例](https://github.com/spencerhakim/RTSSSharedMemoryNET/blob/master/RTSSSharedMemoryNET/OSD.cpp) |
| 0.8 原版网页与美术资源 | 此版本随包保留[上游 0.8 发布版](https://ds5-0.8.awalol.eu.org/)的原始文件。文件清单和固定哈希见 cmake/web_assets.cmake。[网页 0.8 源码](https://github.com/awalol/ds5dongle-config-web/tree/0.8)及打包依赖保留各自权利和声明。 |
| cpp-httplib | [yhirose/cpp-httplib v0.69.0](https://github.com/yhirose/cpp-httplib/tree/v0.69.0)，MIT。本机 HTTP 服务使用原始头文件。构建时将许可复制为 `LICENSE-cpp-httplib.txt`。 |
| 托盘图标 | 使用 resources/DS5 Bridge Config.ico，来自原版网页应用。图标权利归原权利人。 |
| RTSS | RTSS 由用户单独安装，适用原供应商许可。 |
