# VGN/VXE Keyboard Battery

<a href="https://macro-deck.app/store/com.mumumortis.vgn-vxe-keyboard-battery">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Dark.png">
    <img alt="Open in the Macro Deck Store" src="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Light.png" height="56">
  </picture>
</a>

A Macro Deck 3 plugin that shows the battery level of VGN and VXE keyboards on your deck, read over
the 2.4G dongle or the USB cable.

This is a standalone fork of [PyFlat's Device Battery Info](https://github.com/PyFlat/Device-Battery-Info),
trimmed down to VGN/VXE keyboards only. The **Battery panel** and **Battery tile** widgets, their
settings, the variables, the events and Macro Deck's battery catalog support are kept from the
original.

- **Two widgets:** the **Battery panel** shows several keyboards at once, the **Battery tile** shows one
  keyboard large. Colours, icons and what each widget shows are up to you.
- **Variables and events** for every keyboard: put the level, the charging state or the time to full on
  any button, and react when charging starts or stops or the battery runs low.
- Runs on **Windows** and **Linux**.

## Supported keyboards

| Brand | Model     | Connection        | Notes                                                                     |
| ----- | --------- | ----------------- | ------------------------------------------------------------------------- |
| VXE   | V87       | 2.4G dongle, cable | Verified on real hardware over the 2.4G dongle.                          |
| VXE   | V87 RGB   | cable             | From VGN VHUB's device table; not tested here.                            |
| VXE   | VXE75     | 2.4G dongle, cable | From VGN VHUB's device table; not tested here.                           |
| VXE   | VXE75 V2  | 2.4G dongle, cable | From VGN VHUB's device table; not tested here.                          |
| VGN   | S99       | 2.4G dongle, cable | From VGN VHUB's device table; not tested here.                          |
| VGN   | V98pro    | 2.4G dongle, cable | From VGN VHUB's device table; not tested here.                         |
| VGN   | V98pro V2 | 2.4G dongle, cable | From VGN VHUB's device table; not tested here.                         |
| VGN   | N75 PRO   | 2.4G dongle, cable | From VGN VHUB's device table; not tested here.                         |
| VGN   | S87       | 2.4G dongle, cable | From VGN VHUB's device table; not tested here.                         |

These models share VGN VHUB's "weisheng" keyboard protocol (also called the Evision protocol elsewhere):
report id 4, command 26, level in byte 8 and a charging flag in byte 9.

**Not supported:** VXE V87 Pro and V87 V2 (they use a different protocol), VGN/VXE mice, and any model
not listed above. A model that is not listed does not work, even if it is the same brand.

## Getting started

1. Install **VGN/VXE Keyboard Battery** from the [Macro Deck Store](https://macro-deck.app/store/com.mumumortis.vgn-vxe-keyboard-battery)
   (in Macro Deck open **Store** and search for it). For development builds, see
   [docs/development.md](docs/development.md).
2. Open Macro Deck's **Integrations** page, open **VGN/VXE Keyboard Battery** and add a configuration
   (one per keyboard):
   - enter a **Display name** (for example `VXE V87`),
   - pick the **Brand** (`VXE` or `VGN`) and the **Model**.
3. Put a **Battery panel** or **Battery tile** on your deck and choose its keyboards in the widget's
   settings.

The keyboard has to be connected over its 2.4G dongle or the USB cable. Bluetooth mode is not read.

## Linux

Linux needs a one-time udev rule to let the user open the keyboards' hidraw nodes. See
[docs/linux-setup.md](docs/linux-setup.md). The rule is also shipped in
[packaging/linux/70-vgn-vxe-keyboard-battery.rules](packaging/linux/70-vgn-vxe-keyboard-battery.rules).

## Credits and license

The widget UI, the variable and event model and most of the plumbing come from
[Device Battery Info](https://github.com/PyFlat/Device-Battery-Info) by PyFlat and its contributors
(MIT license). The VGN/VXE keyboard protocol and the standalone fork were added on top of it.
This project is released under the [MIT license](LICENSE).

---

## 中文说明

这是一个 Macro Deck 3 插件，在你的面板上显示 VGN 和 VXE 键盘的电量，数据通过 2.4G 接收器或 USB 线读取。

本项目是 [PyFlat 的 Device Battery Info](https://github.com/PyFlat/Device-Battery-Info) 的独立分支，只保留了 VGN/VXE 键盘。原版的 **Battery panel** 和 **Battery tile** Widget、它们的设置、变量、事件以及 Macro Deck 电池目录支持全部保留。

- **两个 Widget**：**Battery panel** 可以同时显示多把键盘，**Battery tile** 用大号样式显示一把键盘。颜色、图标和显示的设备都由你决定。
- **每把键盘都有变量和事件**：可以把电量、充电状态或充满所需时间显示在任意按钮上，也可以在开始/停止充电或电量低时触发自动化。
- 支持 **Windows** 和 **Linux**。

### 支持的键盘

| 品牌 | 型号 | 连接方式 | 备注 |
| ---- | ---- | -------- | ---- |
| VXE | V87 | 2.4G 接收器、有线 | 已用真实硬件的 2.4G 接收器验证过 |
| VXE | V87 RGB | 有线 | 来自 VGN VHUB 的设备列表；本项目未实测 |
| VXE | VXE75 | 2.4G 接收器、有线 | 来自 VGN VHUB 的设备列表；本项目未实测 |
| VXE | VXE75 V2 | 2.4G 接收器、有线 | 来自 VGN VHUB 的设备列表；本项目未实测 |
| VGN | S99 | 2.4G 接收器、有线 | 来自 VGN VHUB 的设备列表；本项目未实测 |
| VGN | V98pro | 2.4G 接收器、有线 | 来自 VGN VHUB 的设备列表；本项目未实测 |
| VGN | V98pro V2 | 2.4G 接收器、有线 | 来自 VGN VHUB 的设备列表；本项目未实测 |
| VGN | N75 PRO | 2.4G 接收器、有线 | 来自 VGN VHUB 的设备列表；本项目未实测 |
| VGN | S87 | 2.4G 接收器、有线 | 来自 VGN VHUB 的设备列表；本项目未实测 |

这些型号共用 VGN VHUB 的 "weisheng" 键盘协议（别处也叫 Evision 协议）：report id 4、命令 26，第 8 字节是电量，第 9 字节是充电标志。

**不支持：** VXE V87 Pro 和 V87 V2（用的是另一套协议）、VGN/VXE 鼠标，以及上面没列出的任何型号。未列出的型号即使同品牌也不可用。

### 使用方法

1. 在 **Macro Deck 商店**（[商店页面](https://macro-deck.app/store/com.mumumortis.vgn-vxe-keyboard-battery)；或打开 Macro Deck 的 **商店** 搜索 **VGN/VXE Keyboard Battery**）安装。开发构建见 [docs/development.md](docs/development.md)。
2. 打开 Macro Deck 的 **集成** 页面，进入 **VGN/VXE Keyboard Battery**，添加配置（每把键盘一个）：
   - 填写 **Display name**（例如 `VXE V87`）；
   - 选择 **Brand**（`VXE` 或 `VGN`）和 **Model**。
3. 在面板上放一个 **Battery panel** 或 **Battery tile**，在 Widget 设置里选择要显示的键盘。

键盘必须通过 2.4G 接收器或有线连接；不支持蓝牙模式。

### Linux

Linux 需要一次性配置 udev 规则，允许普通用户打开键盘的 hidraw 设备。见 [docs/linux-setup.md](docs/linux-setup.md)。规则文件也随仓库提供：[packaging/linux/70-vgn-vxe-keyboard-battery.rules](packaging/linux/70-vgn-vxe-keyboard-battery.rules)。

### 致谢与许可

Widget UI、变量与事件模型以及大部分底层代码来自 PyFlat 及其贡献者的 [Device Battery Info](https://github.com/PyFlat/Device-Battery-Info)（MIT 许可）。VGN/VXE 键盘协议和独立分支是在此基础上增加的。本项目使用 [MIT 许可](LICENSE) 发布。
