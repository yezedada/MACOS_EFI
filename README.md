# ROG STRIX B760-G GAMING WIFI S 双系统 EFI 参考

**i5-14600KF · RX 6800 XT · macOS 15.5 Sequoia / macOS 26 Tahoe**

这两套配置来自同一台实机。15.5 版保留升级前的日常配置，26 版采用本机 USB 映射和 CpuTopologyRebuild 2.0.2。实测记录来自脱敏前的原机。分享版已移除机器身份，发布前做了静态校验，未在其他电脑上试启动。

> **第一次使用请先填好自己的四项身份信息，并备份现有引导。** 不要拿空值登录 Apple 账户。先用独立 U 盘测试，不要直接覆盖内置盘的 EFI 分区。

## 选哪个文件

| 目标系统 | 目录 | OpenCore | USB 方案 |
|---|---|---|---|
| macOS 15.5 Sequoia | `Sequoia-15.5-OC1.0.4` | 1.0.4 RELEASE | USBInjectAll 0.8.0 + XHCI-unsupported 0.9.2 |
| macOS 26 Tahoe | `Tahoe-26-OC1.0.8` | 1.0.8 RELEASE | USBToolBox 1.2.0 + UTBMap 1.1 |

完整包 `EFI` 中，每个系统目录下都有独立的 `EFI/BOOT` 和 `EFI/OC`。精简包 `ConfigOnly` 只提供两个版本的 `config.plist` 和 Tahoe 的 `UTBMap.kext/Contents/Info.plist`，用于对照配置，不能直接启动。两个包都不含 macOS 安装介质、系统卷补丁或个人系统备份。只选一套使用，不混用两版的 OpenCore、驱动和配置。

## 原机与实测范围

| 部件 | 原机配置与注意事项 |
|---|---|
| 主板 | ASUS ROG STRIX B760-G GAMING WIFI S。其他 B760 型号的 ACPI、网卡路径和端口可能不同 |
| CPU | Intel Core i5-14600KF，6P + 8E，共 14 核 20 线程，无可用核显 |
| GPU | AMD Radeon RX 6800 XT 16 GB，显示器连接独显，保留 `agdpmod=pikera` |
| 内存 | 32 GB DDR5，16 GB × 2 |
| 网络 | Intel AX211 无线、I226-V 有线，蓝牙走内部 USB |
| USB | Intel xHCI `8086:7A60`，ACPI 路径 `\_SB.PC00.XHCI` |
| 引导 | UEFI + GPT，OpenCore 与 Windows Boot Manager 在同一块 NVMe 的 EFI 系统分区共存 |

- **15.5** 为升级前使用的备份，升级后未重新安装 15.5 复测。
- **26** 已实测进入桌面、USB 键鼠、AX211 Wi-Fi 联网和单盘双系统引导。CPU 工具显示 6 个物理核心、20 个逻辑核心。
- **未完整验证** 有线网速、全部 USB 接口、睡眠稳定性及连续互通功能。曾有 exFAT U 盘在部分接口无反应，手机 USB 和蓝牙共享网络也未成功。请勿据此推断所有功能都可用。

## 使用前必改

在自己电脑上用支持 plist 类型的编辑器打开所选版本的 `EFI/OC/config.plist`。定位到 `PlatformInfo → Generic`，保留机型 `MacPro7,1`。可用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 为该机型生成前三项，或保留自己原来在同一台机器上稳定使用的身份。不要复制其他人的身份信息。

| 字段 | 分享包内的值 | 使用者填写 |
|---|---|---|
| `SystemSerialNumber` | 空字符串 | 自己的系统序列号，String |
| `MLB` | 空字符串 | 与该组身份配套的主板序列号，String |
| `SystemUUID` | 空字符串 | 独立的 UUID，String，按 8-4-4-4-12 格式填写 |
| `ROM` | 6 个零字节 | 自己稳定且唯一的 6 字节数据，通常取本机有线网卡永久 MAC。编辑器切换到 Data 的十六进制视图后填 12 位十六进制数，不带冒号 |

不要把 ROM 保存成字符串。若直接编辑 XML，`<data>` 内容使用 Base64。不要把填好的配置、序列号截图或包含完整设备信息的日志重新上传。

## 试启动与恢复

1. 先核对压缩包内的 `SHA256SUMS.txt`。在 macOS 终端进入解压后能看到该文件的目录，运行 `shasum -a 256 -c SHA256SUMS.txt`。修改身份后，配置文件的哈希会正常变化。
2. 备份现有 EFI，确认 Windows 或原系统有独立的启动路径。若 Windows 开启了 BitLocker，先确认能取得恢复密钥。
3. 核对主板型号、独显、USB 控制器、ACPI 和 PCI 路径。按上表填好身份，使用对应版本 [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg/releases) 中的 `ocvalidate` 检查修改后的配置。工具通过仅说明配置满足其检查规则。
4. 使用完整包时，将选定版本中的整个 `EFI` 复制到已准备好的 FAT32 启动 U 盘根目录，检查 `EFI/BOOT/BOOTx64.efi` 和 `EFI/OC/config.plist` 能直接找到。不要多套一层 `EFI`。
5. 在华硕主板开机时按 `F8`，选 U 盘的 UEFI 项，进入 OpenCore 后选择已有的 macOS。菜单默认倒计时 10 秒，空格显示辅助项，`Ctrl + Enter` 可设置默认启动项。
6. 测试冷启动、重启、输入设备、网络、显卡输出和睡眠唤醒。若失败，拔掉测试 U 盘并从原引导启动。确认稳定后再考虑迁移。迁移时只处理目标分区的 `EFI/OC` 和 `EFI/BOOT`，保留 `EFI/Microsoft`、`EFI/APPLE` 和其他已有目录。

若机器有多个 EFI，请先从固件启动项确认实际加载的磁盘。原机曾因修改的 EFI 和实际启动的 EFI 位于不同磁盘，出现配置已经改好但开机毫无变化的情况。OpenCore 的直接入口为 `\EFI\OC\OpenCore.efi`，Windows 的入口为 `\EFI\Microsoft\Boot\bootmgfw.efi`。

## 驱动与关键设置

| 项目 | 15.5 | 26 |
|---|---|---|
| 启动参数 | `watchdog=0 agdpmod=pikera -ctrsmt` | `watchdog=0 agdpmod=pikera -amfipassbeta` |
| Lilu / WhateverGreen | 1.7.0 / 1.6.9 | 1.7.2 / 1.7.1 |
| VirtualSMC / SMCProcessor / SMCSuperIO | 1.3.6 | 1.3.8 |
| CPUFriend / CpuTscSync | 1.2.9 / 1.1.1 | 1.3.0 / 1.1.2 |
| CpuTopologyRebuild | 1.1.0 | 2.0.2 |
| AppleALC / layout-id | 1.9.4 / 1 | 1.9.8 / 1 |
| AppleIGC | 1.6d1 | 1.9d2 |
| 匹配本系统的 AirportItlwm | 2.3.0 | Tahoe 2.0.0 |
| IntelBluetoothFirmware / IntelBTPatcher | 2.5.0 | 2.5.4 |
| BlueToolFixup | 2.6.9 | 2.7.2 |
| XhciPortLimit | 开 | 关 |
| csr-active-config 原始字节 | `ff0f0000` | `03080000` |

两版都启用 `SSDT-AWAC`、`SSDT-EC-USBX`、`SSDT-PLUG-ALT`，并开启 `ProvideCurrentCpuInfo` 和 `DisableIoMapper`。CPU 标识、CPUFriendDataProvider、声卡和网卡设备属性均按原机保留。换 CPU 或主板时需重新核对。

**安全设置**　两版均将 OpenCore 的 `SecureBootModel` 设为 `Disabled`，放宽了 SIP，并启用了 AMFIPass。系统保护低于原生默认设置。请先评估风险，勿将这组参数当成所有电脑的通用要求。主板固件中的 Secure Boot 另行管理。

**CPU**　[CpuTopologyRebuild](https://github.com/b00t0x/CpuTopologyRebuild) 2.0.2 默认将 E 核表示成额外的逻辑线程。原机显示 6/20 与这种拓扑一致，不能据此判断 E 核关闭或具体任务的调度位置。

**Wi-Fi**　26 版包含两份 AirportItlwm。旧版的 `MaxKernel=24.99.99`，Tahoe 版的 `MinKernel=25.0.0`，请保留互斥条件。还使用 IOSkywalkFamily、IO80211FamilyLegacy 及其 AirPortBrcmNIC 插件，并配置对应的 Kernel Block。原机系统卷的历史补丁状态未独立核实，全新安装或系统更新后需重新检查。不能保证复制 EFI 就能恢复 Wi-Fi。

## Tahoe USB 端口对照

[USBToolBox](https://github.com/USBToolBox/tool) 在原机枚举出 25 个逻辑端口，选用 15 个。下表数字是控制器端口号，与机箱插口顺序无关。机箱前置接线或内置设备不同，请重新定制映射。

| 控制器端口 | UTBMap 名称 | 原机用途 |
|---|---|---|
| 6、7 | HS05、HS06 | 键盘、鼠标 |
| 5 | HS04 | USB 音频 |
| 2、14 | HS02、HS10 | 灯控、Intel 蓝牙，均标为内置 |
| 10、25 | HS08、SS03 | ASM107x 集线器的 USB 2 和 USB 3 通道 |
| 11 | HS09 | USB 2 集线器 |
| 1、17 | HS01、SS01 | 推测为 Type-C 配对，未逐口验证 |
| 3、18 | HS03、SS02 | 推测为 USB 3 Type-A 配对，未逐口验证 |
| 8、15、16 | HS07、HS11、HS12 | 预留 USB 2 通道，未逐口验证 |

同一物理接口可能分别使用 USB 2 和 USB 3 通道。键鼠可用时，仍应拿 USB 3 设备单独验证。U 盘不显示，先看“系统信息 → USB”是否枚举到设备，再查“磁盘工具 → 显示所有设备”。macOS 支持 exFAT，请先排查端口和挂载状态，避免误抹数据。

## 分享与来源

身份字段已清空或置零，移除了 Finder 的 `.DS_Store`。没有打包历史日志、原机校验清单、磁盘备份、Windows 启动目录和安装脚本。硬件型号、USB 映射和必要的硬件配置保留，供同型号用户对照。

可参考 [OpenCore 1.0.4](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.4)、[OpenCore 1.0.8](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8)、[USBToolBox.kext](https://github.com/USBToolBox/kext)、[Lilu](https://github.com/acidanthera/Lilu) 和 [OpenIntelWireless](https://github.com/OpenIntelWireless)。完整包沿用原机已有的二进制文件，包含社区修改版和 Apple 组件。各组件遵循各自的许可，以上链接不代表所有文件均来自上游官方发行版。若社区限制二进制附件或未确认分发许可，请分享精简包。
