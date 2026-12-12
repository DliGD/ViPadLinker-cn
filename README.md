# ViPadLinker

**两个手柄，一个玩家。也可以将虚拟手柄放到指定的 XInput 插槽。**

ViPadLinker 是一款轻量、便携的 Windows 托盘工具，用于管理 XInput 手柄插槽，以及将一个或两个手柄合并成一个虚拟手柄。

## 功能

- **手柄合并（Pad Link）**：将一个或两个手柄合并为一个虚拟手柄，让两个人可以合作控制只支持单人操作的游戏。
  - **合并模式（LINKED）**：两个手柄的按键输入合并；扳机取按压力度较大的一方；摇杆取偏离中心幅度较大的一方。
  - **分离模式（SPLIT）**：手柄 1 控制左侧，手柄 2 控制右侧。
- **按键映射**：通过可视化手柄编辑器重新映射按键、屏蔽输入，或交换扳机和摇杆。
- **插槽占位（Slot Holder）**：创建虚拟手柄占用 XInput 插槽，让实体手柄进入指定插槽。
- **系统托盘运行**：显示实时插槽状态，并在手柄连接、断开时提供提示音和通知。

## 使用要求

- Windows 10 / 11
- .NET Framework 4.8（Windows 10/11 通常已自带）
- [ViGEmBus 驱动](https://github.com/nefarius/ViGEmBus/releases)：每台电脑只需安装一次，需要管理员权限。驱动不包含在 ViPadLinker 压缩包中。

## 快速开始

1. 从 [ViGEmBus Releases](https://github.com/nefarius/ViGEmBus/releases) 下载并安装 `ViGEmBus_setup.exe`。
2. 解压 ViPadLinker，运行 `ViPadLinker.exe`。
3. 单击系统托盘中的 ViPadLinker 图标，选择 **开始合并**。
4. 等待程序创建虚拟手柄后，连接第一个输入手柄；第二个手柄可以随后连接并自动加入。
5. 启动游戏。游戏应识别到一个位于 XInput 插槽 1 的虚拟 Xbox 360 手柄。

## 工作原理

```text
手柄 1 ─┐
        ├─► ViPadLinker ─► 一个虚拟 Xbox 360 手柄 ─► 游戏
手柄 2 ─┘       （映射与合并）
```

ViPadLinker 基于 [ViGEmBus](https://github.com/nefarius/ViGEmBus)，读取输入手柄的状态，应用映射规则，再将合并后的状态写入一个虚拟 Xbox 360 手柄。

## 文档

- [简体中文使用手册](docs/README.zh-CN.md)
- [English manual](docs/README.md)
- [开发说明](docs/DEVNOTES.md)

## 从源码构建

```bat
BUILD.bat
```

需要安装 .NET SDK。构建结果位于 `bin\release\`。

## 许可

MIT，详见 [LICENSE](LICENSE)。感谢 [ViGEmBus / ViGEm.Client](https://github.com/nefarius/ViGEmBus) 项目。
