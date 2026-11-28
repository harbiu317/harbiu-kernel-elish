# Harbiu Kernel for elish

Harbiu 是为小米平板 5 Pro 11 英寸 Wi-Fi 版（`elish`）维护的 Linux 内核。本分支和 `android17` 面向 HyperOS 4（Android 17 / API 37）。

## 当前实验版

- 内核版本为 `4.19.325-cip136-st20-harbiu.usb-hid.exp.1-20261128`，适配 `OS4.0.6.10.XLZCNXM` full-01 的启动链。
- 基于 Harbiu #10，合入 cip137 中 USB 唤醒、USB hub、FunctionFS 和 HID core 的四项修复。#10 的物理内存显示和 SoundTrigger 参数布局兼容修复也包含在源码中。
- 在 elish 上通过临时启动与 A 槽刷入后启动。USB 供电下短时息屏唤醒、Pogo USB 重新枚举、USB ADB 和 Wi-Fi 已验证。电池长待机及实体键盘输入尚待确认。

## 构建

使用 ZyC Clang/LLD 16.0.6。构建说明给出了从 [#10 配置](arch/arm64/configs/harbiu_1126_defconfig) 生成实验版配置的命令。[构建说明](HARBIU.md)

## 上游与许可证

内核以 LineageOS SM8250 的 `lineage-24.0` 为基线，并合入 Aptusitu Android 17 的小米设备兼容代码。[LineageOS 基线提交](https://github.com/LineageOS/android_kernel_xiaomi_sm8250/commit/6b34d24765327d746074c8e53b5ad0d24a51acc7) · [Aptusitu 基线提交](https://github.com/Kamilek655/android_kernel_xiaomi_sm8250_kamilek655/commit/e1eaf6379deee670d45d041d0ebe4e53995c69f9)

内核整体采用 GPLv2，含 Linux 系统调用例外。各文件的许可证以其 SPDX 标记为准。[内核许可说明](COPYING)
