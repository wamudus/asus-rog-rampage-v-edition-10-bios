# R5E10 (X99) + Intel Arc B570 — ReBAR BIOS

ASUS ROG RAMPAGE V EDITION 10 的改版 BIOS（开启 Resizable BAR），以及原版备份。

## 背景

| 项 | 值 |
|---|---|
| 主板 | ASUS ROG RAMPAGE V EDITION 10 (X99) |
| BIOS | 2101（2019-07-17，官方最后一版） |
| CPU | Xeon E5-2697 v4 (Broadwell-EP) |
| GPU | Intel Arc B570 10GB (Gunnir)，VBIOS 23.0.1051 |
| 内存 | 64GB DDR4-2400 |
| 系统 | Windows 10 19045，UEFI + GPT |

X99 官方固件没有 Re-Size BAR 支持，Arc B570 在这种环境下只能跑 256MB 的 BAR 窗口，
显存靠反复 remap 访问，长时间高负载会明显变卡/花屏。

## 文件

| 文件 | 说明 |
|---|---|
| `firmware/R5E10-2101-REBAR.cap` | **在用版本**。可走 USB BIOS Flashback（胶囊头是华硕原版） |
| `firmware/R5E10-2101-stock.cap` | 官方原版 2101，回滚用 |
| `tools/ReBarState.exe` | 设置 BAR 尺寸的 Windows 工具（ReBarUEFI 0.3） |
| `SHA256SUMS.txt` | 校验值 |

## 这个改版 BIOS 到底改了什么

在原版 2101 基础上：

1. **UEFIPatch 补丁 ×2**（这是能过 POST 的关键）
   - `PciBus` — Don't downgrade 64-bit BARs to 32-bit
   - `NvramSmi` — NVRAM whitelist unlock（Socket 2011-v3 / X99），否则 ReBarState 写入报 `GetLastError: 5`
2. **插入 ReBarDxe**（ReBarUEFI 0.3 的 DXE 驱动）
   - 位置：DXE 主卷 `5C60F367-A505-419A-859E-2A4FF6CA6FE5`（文件偏移 `0x260800`，10MB）
   - 文件：`7717EEA8-F5A4-4543-9DA4-13742084D31E`，type 0x07，state 0xF8，size 0xA12
   - 原版上游 .ffs，**没有** DXE_DEPEX 段

> 注意：只插模块、不打补丁 → 卡自检码 60，进不了 BIOS。补丁是先决条件。

## 刷写

**USB BIOS Flashback**（唯一可行方式，EZ Flash 会因签名拒绝）：

1. `R5E10-2101-REBAR.cap` 改名为 `R5E10.CAP`，放 FAT32 U 盘根目录
2. 插主板后置 I/O 标 **BIOS** 的 USB 口
3. 关机、保持通电，按住 **BIOS_FLBK** 约 3 秒，灯闪后松手
4. 闪 1~3 分钟，灯灭完成

## 刷完必须做的三件事

1. BIOS 里 `Above 4G Decoding = Enabled`（**必做**，否则 4K 显示器 POST 过不去）
2. `CSM = Disabled`、`Init Display First = PEG/PCIE`
3. 管理员运行 `ReBarState.exe 32`（32 = unlimited，让 GPU 上到最大 8GB），重启

> `ReBarState` 参数是 log2(MB)：`13` = 8GB、`12` = 4GB、`32` = 不限。
> 设一次即可，刷 BIOS / 清 CMOS 后要重设。

## 已知现象

- **4K 显示器 POST 卡住**：因为 `Above 4G Decoding` 默认关闭，8GB BAR 挤在 4GB 以下，
  33MB 的 4K 帧缓冲分不到地址；1080p 的 8MB 帧缓冲能塞下所以没事。开启后解决。
- **双屏冷启动偶尔枚举不到主显示器**：同一个地址空间问题的轻微表现，开 Above 4G 后缓解。
- BAR 只有 8GB（10GB 显存的上限是 2 的幂），剩 2GB 映射时需要换窗口，但不影响容量分配。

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
