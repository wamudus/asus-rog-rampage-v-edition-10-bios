# ASUS ROG RAMPAGE V EDITION 10 (X99) — ReBAR BIOS

> **适用主板：ASUS ROG RAMPAGE V EDITION 10**（X99 平台，官方简称 R5E10）
> **仅适用于此型号。** 同代其他 X99 主板（X99-A、X99-DELUXE、X99-PRO、X99-E 等）**不通用**，
> 刷错型号会变砖。刷之前请确认主板丝印/包装上的完整型号就是这个。

> **只想刷机、不想看原理的，直接跳到「快速开始」。成品在这里，不需要自己改任何东西。**

## ⚠️ 操作禁忌（先看这个）

1. **开机、进 BIOS 时只接一块显示器。**
   接着副屏开机 → 花屏，而且拔掉副屏也不会恢复，**断电重启同样没用，只能重新刷 BIOS**。
   正确做法：单屏开机 → 进系统 → 再接副屏。

2. **不要用「清 CMOS」来重置 ReBAR。**
   清 CMOS 只恢复 BIOS 设置默认值，`ReBarState` 变量还在 SPI 变量区里，
   于是开机时驱动照样要 8GB BAR，而 `Above 4G` 已被关掉 → 地址分配失败 → 死锁，只能重刷。
## 快速开始（成品，零改动）

1. 下载 `flashback/R5E10.CAP`（**已经是 Flashback 要求的文件名，不用改**）
2. 拷到一个 **FAT32** U 盘根目录
3. 插主板后置 I/O 上标着 **BIOS** 的 USB 口
4. 关机、保持电源线插着，按住主板上的 **BIOS_FLBK** 按钮约 3 秒，指示灯开始闪 → 松手
5. 等 1~3 分钟，灯灭即完成（首次开机会重训内存/PCIe，黑屏几十秒到一两分钟属正常）
6. 进 BIOS：`Above 4G Decoding = Enabled`、`CSM = Disabled`、`Init Display First = PEG`
7. 进系统，管理员运行 `tools/ReBarState.exe 32`，重启
8. GPU-Z 确认 `Resizable BAR = Enabled`

失败了？`flashback/R5E10-ORIGINAL.CAP` 同样方式刷回去即可。

## ⚠️ 重要：不要用「清 CMOS」来重置 ReBAR

**清 CMOS 不能把 BAR 尺寸改回去，反而会死锁，只能重新刷 BIOS 才能救。**

原因：`ReBarState` 存在 UEFI 变量区（在 SPI 里），清 CMOS 只恢复了 BIOS 设置默认值
（`Above 4G Decoding` 回到 Disabled），变量本身却还在。于是开机时驱动照样去要 8GB BAR，
而 BIOS 已经没有 4GB 以上的地址空间可以分配 → 分配失败 → 卡死。

**正确顺序永远是：先在 BIOS 里开 `Above 4G Decoding`，再运行 `ReBarState`。**
要降低 BAR 尺寸，用 `ReBarState.exe 12`（4GB）重新写变量并重启，不要动 CMOS。

X99 平台官方固件没有 Re-Size BAR 支持，Arc 显卡在这种环境里只能跑 256MB 的 BAR 窗口，
CPU 访问显存要反复 remap，长时间高负载会明显变卡甚至花屏。

## 验证状态

| 项目 | 状态 |
|---|---|
| 1080p 点亮 + ReBAR 生效 | ✅ 已验证。GPU-Z `Resizable BAR = Enabled`，`Bus Interface = PCIe x8 4.0 @ x8 3.0` |
| 持续负载稳定性 | ✅ 3D 压测约 20 分钟，显示驱动超时（TDR）0 次 |
| 显存分配 | ✅ 10GB 纹理可全部分配，驻留 8.7GB，无报错 |
| **4K 分辨率 POST** | ✅ 可用，但**首次必须先接 1080p 显示器**进 BIOS 完成设置初始化，之后 4K 160 可正常 POST |
| 长期（数小时）稳定性 | ⚠️ 未验证 |
| **双屏同时开机** | ❌ **硬边界**。任何分辨率下，开机前接上副屏都会花屏；拔掉副屏也不恢复，**必须重新刷 BIOS** 才能恢复 |

> 单屏 1080p / 4K 均可用（4K 需先用 1080p 完成初始化）；**开机时不能接副屏**，任何分辨率都会花屏。

## 遇到过的症状

1. **长时间运行后明显变卡、偶发花屏**
   怀疑与 256MB BAR 窗口导致的显存反复换页有关（未做严格对照实验）。
2. **双屏冷启动偶发认不到主显示器**，拔掉第二块屏就正常
   推测是 4GB 以下 MMIO 空间不够分。
3. **4K 显示器在改版 BIOS 下 POST 卡住**，1080p 正常
   当时 `Above 4G Decoding` 未开启，8GB BAR 挤在 4GB 以下，33MB 的 4K 帧缓冲分不到地址。开启后解决。
5. **双屏同时开机花屏（未解决，且与分辨率无关）**
   只要开机时副屏接着，无论主屏是 1080p 还是 4K，都会花屏；拔掉副屏后花屏不恢复，**断电重启也没用，必须重新刷 BIOS**。
   推测与 8GB BAR + 双帧缓冲的 MMIO 分配有关，尚未验证。
   使用建议：**开机和进 BIOS 初始化时只接一块屏**，进系统后再接副屏。
4. **只插 ReBarDxe、不打补丁 → 卡自检码 60**，进不了 BIOS。

## 文件

| 文件 | 说明 |
|---|---|
| `firmware/R5E10-2101-REBAR.cap` | **在用版本**。可走 USB BIOS Flashback（胶囊头是华硕原版） |
| `firmware/R5E10-2101-stock.cap` | 官方原版 2101，回滚用 |
| `tools/ReBarState.exe` | 设置 BAR 尺寸的 Windows 工具（ReBarUEFI 0.3） |
| `SHA256SUMS.txt` | 校验值 |

## 这个改版 BIOS 改了什么

在原版 2101 基础上：

1. **UEFIPatch 补丁 ×2**（这是能过 POST 的关键，缺了会卡自检码 60）
   - `PciBus` — Don't downgrade 64-bit BARs to 32-bit
   - `NvramSmi` — NVRAM whitelist unlock（Socket 2011-v3 / X99），否则 ReBarState 写入报 `GetLastError: 5`
2. **插入 ReBarDxe**（ReBarUEFI 0.3 的 DXE 驱动）
   - 位置：DXE 主卷 `5C60F367-A505-419A-859E-2A4FF6CA6FE5`（文件偏移 `0x260800`，10MB）
   - 文件：`7717EEA8-F5A4-4543-9DA4-13742084D31E`，type 0x07，state 0xF8，size 0xA12
   - 上游原版 .ffs，**没有** DXE_DEPEX 段（实测不影响启动）

## 刷写

**USB BIOS Flashback**（EZ Flash 会因签名校验拒绝）：

1. `R5E10-2101-REBAR.cap` 改名为 `R5E10.CAP`，放 FAT32 U 盘根目录
2. 插主板后置 I/O 标 **BIOS** 的 USB 口
3. 关机、保持通电，按住 **BIOS_FLBK** 约 3 秒，灯闪后松手
4. 闪 1~3 分钟，灯灭完成
5. 首次开机可能内存/PCIe 重训，黑屏几十秒到一两分钟，属正常

## 刷新 BIOS 后的清单（每次都要做）

刷 BIOS、清 CMOS、加载默认设置之后，这几项**全部会恢复成默认值**，需要重设：

1. `Above 4G Decoding = Enabled` —— **最重要**，不设会导致高分辨率显示器 POST 卡住，甚至死锁
2. `CSM = Disabled`、`Init Display First = PEG/PCIE`
3. 进系统，管理员运行 `ReBarState.exe 32`（32 = unlimited，让 GPU 上到最大 8GB），重启

> `ReBarState` 参数是 log2(MB)：`13` = 8GB、`12` = 4GB、`32` = 不限。
> 设一次即可；刷 BIOS / 清 CMOS 后需要重设。

## 已知限制

- BAR 最大只能到 8GB（10GB 显存按 2 的幂只能取到 8GB），剩余 2GB 在 CPU 访问时需要换窗口，
  但不影响显存容量分配。
- ReBAR 不会消除显存溢出：10GB 占满时照样会往系统内存溢，只是代价比 256MB 时代小一个量级。

## 回滚

`firmware/R5E10-2101-stock.cap` 改名 `R5E10.CAP`，同样走 Flashback。
这条路径不依赖系统能否启动。

## 校验

```
R5E10-2101-REBAR.cap  02AB31C9338C6F91EF19DDC31AE9045E8C2073BC8BCE44C2D7A8D83BA5A4DDD4
R5E10-2101-stock.cap  74BC2EB36AE2BF78A74D0A7A9A1E2DA0B8CFDC57E85CAF692DC609FB0AD628A3
```

## 参考

- ReBarUEFI: https://github.com/xCuri0/ReBarUEFI
- win-raid 讨论: https://winraid.level1techs.com/t/release-resizable-bar-bios-efi-module/100235
- UEFIPatch: https://github.com/LongSoft/UEFITool/releases/tag/0.28.0

## 免责

改固件有风险，刷写前请自行确认能接受变砖的可能（本板支持 USB BIOS Flashback 回滚）。
仓库中的固件修改自 ASUS 官方发布物，版权归 ASUS 所有，仅供个人设备恢复使用。


