# Dell Vostro 3470 Hackintosh（OpenCore）

Dell Vostro 3470（i3-8100 / UHD 630 核显）安装 **macOS Sequoia 15.8.4** 的 OpenCore EFI。
**Intel UHD 630 核显硬件加速 + HDMI 输出已调通**，填好三码即可直接用。

## 测试通过的硬件环境

| 项目 | 详情 |
| --- | --- |
| 机型 | Dell Vostro 3470 |
| BIOS | 2.33.0（UEFI，Secure Boot 关闭，SATA AHCI） |
| CPU | Intel Core i3-8100 (4 核 4 线程 @ 3.60 GHz) |
| 核显 | Intel UHD Graphics 630（device-id `0x3E91`） |
| 内存 | 8 GB |
| 硬盘 | Samsung SSD 850 EVO 250 GB（SATA，TRIM 已开） |
| 有线网卡 | Realtek RTL8111H |
| 声卡 | Realtek ALC867（**未驱动**，用 USB 声卡） |
| 无线 | Qualcomm QCA9565（**无解**） |
| 显示 | HDMI 1.4 → DVI 转接，KONKA 1920×1080 @ 60 Hz |
| 系统 | macOS Sequoia 15.8.4（24H326 / Darwin 24.6.0） |
| 引导 | OpenCore 1.0.8（DEBUG 版 DBG-108-2026-09-27，日志/屏幕输出已在配置里关闭） |
| SMBIOS | iMac19,1 |

## 工作状态

| 功能 | 状态 |
| --- | --- |
| UHD 630 硬件加速 | ✅ 显存 1536 MB，Metal 3 |
| HDMI 输出 | ✅ 1920×1080 @ 60 Hz |
| 有线网卡 | ✅ RealtekRTL8111 |
| USB | ✅ |
| CPU 电源管理 | ✅ X86PlatformPlugin（SSDT-PLUG） |
| 内置声卡 ALC867 | ❌（试过 `layout-id 11` / `alcid=11` 无效） |
| 无线 / 蓝牙 | ❌ QCA9565 没有 macOS 驱动 |

## 目录结构

```
EFI/
├── BOOT/
│   └── BOOTx64.efi
└── OC/
    ├── ACPI/        SSDT-AWAC / SSDT-EC-USBX / SSDT-PLUG / SSDT-PMC
    ├── Drivers/     OpenRuntime.efi / OpenHfsPlus.efi
    ├── Kexts/       Lilu 1.7.2、VirtualSMC 1.3.8、SMCProcessor 1.3.8、SMCSuperIO 1.3.8、
    │                WhateverGreen 1.7.1、AppleALC 1.9.8、RealtekRTL8111 3.0.4
    ├── Tools/       OpenShell.efi / ResetSystem.efi
    ├── OpenCore.efi
    └── config.plist
```

## 关键配置

### 核显 DeviceProperties（`PciRoot(0x0)/Pci(0x2,0x0)`）

| 键 | 值 | 说明 |
| --- | --- | --- |
| `AAPL,ig-platform-id` | `00009B3E` | 0x3E9B0000（3 端口） |
| `device-id` | `9B3E0000` | 仿冒 0x3E9B |
| `framebuffer-patch-enable` | `01000000` | 开启帧缓冲补丁 |
| `framebuffer-stolenmem` | `00003001` | 19 MB |
| `framebuffer-fbmem` | `00009000` | 9 MB |
| `enable-hdmi20` | `01000000` | 开启 HDMI 2.0 属性 |
| `framebuffer-con0-enable` | `01000000` | 启用 con0 补丁 |
| `framebuffer-con0-alldata` | `0101090000080000C7030000` | **index 01 / busID 01 / pipe 09 / HDMI** |
| `framebuffer-con1-enable` | `01000000` | 启用 con1 补丁 |
| `framebuffer-con1-alldata` | `02000A0000040000C7030000` | busID 00，禁用 |
| `framebuffer-con2-enable` | `01000000` | 启用 con2 补丁 |
| `framebuffer-con2-alldata` | `0300080000040000C7030000` | busID 00，禁用 |

### 其它

- `boot-args` = `igfxonln=1 alcid=11`
- `Misc → Debug`：`Target=0`、`DisplayLevel=0`（静默启动，不写日志）
- `Misc → Boot`：`ShowPicker=False`、`Timeout=0`（跳过启动菜单，直接进系统）
- `SecureBootModel=Default`，`csr-active-config=00000000`（SIP 开启）
- `PlatformInfo → Generic`：iMac19,1，**三码已替换成占位符，使用前必须自己生成**（见下）

## 调试记录：HDMI「无信号」是怎么修好的

> 如果你在某台 Vostro 3470 上遇到同样的问题，希望这段记录能帮到你。

**现象**：去掉 `-igfxvesa` 后，`-v` 文字滚完，显示器约 15 秒后「无信号」。

**排查**：从 macOS 统一日志里取到了失败那次启动的内核日志（`log show --start ... --predicate 'process == "kernel"'`），关键几句：

```
[IGFB][LOG][DISPLAY] PlatformID found: 3e9b0000
[IGFB][LOG][DISPLAY] Found bootpipe - fb0 using Port B (BootPipe=0)
...
[IGFB][ERROR] FB0: WriteAUX Timeout for addr 600 ...
[IGFB][LOG][DISPLAY] [DPCD_Info] Getting DPCD Info Port = 0x64100, AuxPort=0x64110
[IGFB][LOG][DISPLAY] [EDID] FB0, bus=5, blockNumber=1
[IGFB][LOG][DISPLAY] [EDID] fb0 : DP-EDID set offset failed: 0xe00002d6
[IGFB][LOG][DISPLAY] [EDID] return 0xe00002ed
[IGFB][LOG][DISPLAY] [Connection_probe] newOnline: 0, fOnline: 1
[IGFB][LOG][DISPLAY] Disable display called for fb = 0
```

也就是说：驱动加载正常、启动屏也正确认成了 fb0（Port B），但它**读不到显示器的 EDID**（AUX 超时），于是判定显示器离线，把输出关掉了。

**原因**：连接器表里 HDMI 口的 **busID（DDC/I²C 通道号）不对**。最初照抄的是 3E9B0007 桌面平台的三口表（busID 05 / 04 / 06），但在这台机器上 HDMI 口对应的 DDC 总线是 **busID 01**。

**修复**：只保留一个连接器，`con0-alldata` 改为 `0101090000080000C7030000`（index 01、**busID 01**、pipe 09、type HDMI），con1 / con2 的 busID 改为 `00` 禁用。

改完之后同样从内核日志能看到：

```
[EDID] FB0, bus=1, blockNumber=1
[EDID] return 0
[Getonline_info] HDMI connect found
[Getonline_info] fIsHDMI=1, fEnableAudio=1, newOnline=1, fOnline=1
[Connection_probe] newOnline: 1, fOnline: 1
```

之后就是 1536 MB VRAM + Metal 3 + 1920×1080@60 的正常桌面了。

**参考**：
- Dortania — [Fixing BusID issues](https://dortania.github.io/OpenCore-Post-Install/gpu-patching/intel-patching/busid.html)
- acidanthera/bugtracker#420 — CFL 核显时 HDMI 端口用 busID 01 的经验

## 使用方法

1. **生成自己的三码**：用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 选 `iMac19,1`，把得到的
   `SystemSerialNumber`、`MLB`、`SystemUUID` 填进 `EFI/OC/config.plist` 的 `PlatformInfo → Generic`；
   `ROM` 填你的有线网卡 MAC 地址（6 字节，例如 `AABBCCDDEEFF`）。
   （仓库里的 `REPLACE_WITH_YOUR_SERIAL` 等只是占位符，不要直接登录 Apple ID。）
2. 把 `EFI` 文件夹拷进磁盘的 EFI 分区（FAT32，分区表 GUID）。
3. BIOS：UEFI 启动、SATA = AHCI、Secure Boot = 关。
4. 首次进 OpenCore 前建议 Reset NVRAM 一次。
5. 如果换了显示器 / 转接头后 HDMI 又无信号：可能是 DDC 通道不同，按 Dortania 的 busID 枚举法，把
   `framebuffer-con0-alldata` 的第 2 个字节依次改成 `01`～`06` 逐个试，其它字节不变。

## 已知问题 / 说明

- **内置声卡 ALC867**：不在 AppleALC 支持的 codec 列表里，试过 `layout-id 11` + `alcid=11` 无效，目前靠 USB 声卡。
- **无线 / 蓝牙**：QCA9565 无解；想要 Wi-Fi/隔空投送需换 macOS 兼容网卡。
- **HDMI 音频**：没出现输出设备。
- OpenCore 用的是 DEBUG 编译（配置里已把 Target/DisplayLevel 置 0）；想更干净可以换成同版本 1.0.8 RELEASE 的
  `BOOTx64.efi` / `OpenCore.efi` / `OpenRuntime.efi`，config 不用改。
- 如果显卡调试失败（黑屏/无信号），`boot-args` 加 `-igfxvesa` 可以以兼容模式进系统。

## Credits

- [Acidanthera](https://github.com/acidanthera)：OpenCorePkg、Lilu、VirtualSMC、WhateverGreen、AppleALC
- [Mieze](https://github.com/Mieze/RTL8111_driver_for_OS_X)：RealtekRTL8111
- [Dortania](https://dortania.github.io)：OpenCore Install Guide、Intel GPU patching 指南
- [daliansky](https://blog.daliansky.net)：Coffee Lake 帧缓冲资料

## License

本仓库的配置文件与文档采用 MIT License（见 [LICENSE](LICENSE)）。
`EFI/OC/Kexts`、`EFI/OC/Drivers`、`BOOTx64.efi` 等第三方组件版权归各自作者，遵循其原始许可。

> 仅供个人学习研究使用。黑苹果属于非官方用法，可能存在违反 Apple 软件许可条款的风险，仅供参考，风险自负。