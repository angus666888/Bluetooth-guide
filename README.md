# Bluetooth-guide

Standalone macOS Bluetooth driver index — 独立、零依赖 macOS 原生蓝牙驱动总库。

---

> [!WARNING]
> **使用前必读**：如果你此前使用过其他第三方蓝牙方案，请务必检查系统中的 `bluetoothd` 是否被打过补丁（Patch）。被修改后的 `bluetoothd` 行为不可控，普遍特征是拒绝加载原生 Broadcom（BCM）蓝牙协议栈，从而直接阻断本系列驱动的加载与运行。

---

## Drivers

| Project | Vendor / Chipset | Repository |
| :--- | :--- | :--- |
| **MT7922Bluetooth** | MediaTek MT7922 | [angus666888/MT7922Bluetooth](https://github.com/angus666888/MT7922Bluetooth) |
| **MTKallBluetooth** | MediaTek（联发科） | [angus666888/MTKallBluetooth](https://github.com/angus666888/MTKallBluetooth) |
| **IntelAllBluetooth** | Intel（英特尔） | [angus666888/IntelAllBluetooth](https://github.com/angus666888/IntelAllBluetooth) |
| **ARallBluetooth** | Qualcomm / Atheros（高通） | [angus666888/ARallBluetooth](https://github.com/angus666888/ARallBluetooth) |
