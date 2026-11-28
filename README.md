# Harbiu Kernel for elish

Harbiu 是为小米平板 5 Pro 11 英寸 Wi-Fi 版（`elish`）维护的 Linux 内核。当前默认分支 `android17` 面向 HyperOS 4（Android 17 / API 37），内核版本为 `4.19.325-cip136-st20-harbiu-1126 #10`。

## 适配范围

| 底包 | 验证情况 |
| --- | --- |
| NODE54 `OS4.0.4.7.XLZCNXM` | 当前维护基线。已在 elish 上通过临时启动及刷入后重启验证。 |
| `OS4.0.6.10.XLZCNXM` v47 | 独立测试。相同的 #10 内核配合 v47 自己的 ramdisk 和旧 vendor 模块处理后启动通过。 |

启动镜像须匹配具体底包的 ramdisk 和启动链。其他机型、原厂 ROM 和其他底包尚未验证。本仓库提供内核源码和配置。

## #10 的改动

- 加入 `/proc/mv`，供系统读取物理内存档位。6 GB 机型的设置页在 NODE54 上已实测显示 6.0 + 2.0 GB。
- 兼容 SoundTrigger LSM 在 32 位和 64 位调用中的两种参数布局。NODE54 上已实测小爱加载唤醒模型、进入监听并收到实际唤醒事件。

## 构建

使用 ZyC Clang/LLD 16.0.6 和仓库里的 [#10 构建配置](arch/arm64/configs/harbiu_1126_defconfig)。工具链、命令和输出路径见[构建说明](HARBIU.md)。

## 上游与许可证

内核以 LineageOS SM8250 的 `lineage-24.0` 为基线，并合入 Aptusitu Android 17 的小米设备兼容代码。[LineageOS 基线提交](https://github.com/LineageOS/android_kernel_xiaomi_sm8250/commit/6b34d24765327d746074c8e53b5ad0d24a51acc7) · [Aptusitu 基线提交](https://github.com/Kamilek655/android_kernel_xiaomi_sm8250_kamilek655/commit/e1eaf6379deee670d45d041d0ebe4e53995c69f9)

内核整体采用 GPLv2，含 Linux 系统调用例外。各文件的许可证以其 SPDX 标记为准。[内核许可说明](COPYING)
