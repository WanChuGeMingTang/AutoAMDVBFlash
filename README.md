# AutoAMDVBFlash

**中文** | [English](README.en.md)

> 本脚本由「玩出个名堂——更具温度的怀旧数码玩乐指南」制作

一个跑在 Windows 下的 AMD 显卡 VBIOS 备份 / 强刷工具：双击备份，拖拽 `.rom` 强刷，自动识别你放在目录里的任意版本 `amdvbflash`。

![主界面：识别到 5 个刷写程序版本并自动选了 879_Moded_v1，备份完成](docs/main-window.png)

*主界面：列出目录里所有 `amdvbflash` 版本、自动选中一个，完成备份并保存到 `vbios_backups\`*

## 它解决什么问题

- **不再绑死刷写程序**：目录里任何 `amdvbflash*.exe` 都能用，按文件名版本号自动挑最大的
- **目录可以随便改名/移动**：含空格、括号、中文路径都测过；提权不再依赖 `.lnk`
- **拖拽路径不受限**：`.rom` 从任意文件夹拖进来都行，中文名、空格、`&` 都没问题
- **跨型号/降级可强刷**：刷写程序以 PartNumber 或版本不符拒绝时，脚本会列出它的原话，要求输入 `Y` 后用 `-fv -fp` 强制刷写；跨品牌（SSID 不符）不再绕过，确认后仍会被拒绝
- **同镜像可重刷**：`Same IFWI image already flashed` 时询问是否用 `-fa` 重刷，用来写第二个 SPIROM 分区
- **中英双版本**：`AutoAMDVBFlash.bat`（中文，GBK）与 `AutoAMDVBFlash-EN.bat`（英文，纯 ASCII，任意代码页可用）

## V1.03 新特性

- **多显卡 / 核显环境**：按 `amdvbflash -i` 列表选择目标显卡，不再写死 0 号卡
- **救砖续刷**：备份失败但已拖入 ROM 时，警告后继续刷写，不再中途退出
- **运行日志**：`logs\` 记录 ROM 传入、适配器选择与刷写器输出
- **一键反馈**：`反馈错误.bat` / `Report-Error.bat` 打包日志，方便反馈问题

## 目录结构

```
AutoAMDVBFlash\
├─ AutoAMDVBFlash.bat        主脚本（中文）
├─ AutoAMDVBFlash-EN.bat     主脚本（英文，纯 ASCII）
├─ 选择刷写器.bat             选版本（中文提示）
├─ Choose-Flasher.bat        选版本（英文提示）
├─ 反馈错误.bat               打包日志用于反馈（中文提示）
├─ Report-Error.bat          打包日志用于反馈（英文提示）
├─ Software\                 放 amdvbflash*.exe        ← 需自备
├─ driver\                   AmdTools 驱动及加载脚本    ← 需自备
├─ vbios_backups\            备份产物（运行后生成）
└─ logs\                     运行日志（运行后生成）
```

> **本仓库只包含脚本**。`amdvbflash*.exe` 是 AMD 的闭源工具，`driver\` 里是 AMD 签名的驱动，
> 均不便随仓库分发，请自备：从 AMD 官方包、作者便携包或你自己的旧目录里取，
> 放到 `Software\` 与 `driver\` 即可。

## 刷写前必读（RX 7000 / 9000）

**两个 SPIROM 分区，各刷一遍才算完成。** RX 7000 / 9000 系显卡有两颗 SPIROM 分区。刷完一遍看到 `Please REBOOT the System` 是**正常**的——**重启后再刷一遍，两个 SPIROM 分区各刷一次才算完成**。只刷一遍等于只写了一颗，另一颗还是旧的。

刷两遍（中间重启一次）是常规操作，不是出错。

**异常情况**：如果刷写程序反复报版本不符、分区不匹配，或刷完不生效，可能需要改用 **V5.0.905 及之后版本**的 `amdvbflash` 程序，**刷写两遍（中间重启一次）**，以重写两个 SPIROM 分区。用 `选择刷写器.bat` 把版本固定到 905 或更新。

**环境建议**（脚本本身支持中文路径和带空格的文件名，但 AMD 刷写程序对这些更挑剔，按下面做最稳）：

- 程序尽可能放在**非系统盘根目录**，例如 `D:\AutoAMDVBFlash\`
- 目录名**尽量不要出现中文**——包括「傻瓜包」解压出来的中文目录，也要重命名成英文/数字
- `.rom` **文件名内尽量不要有空格**
- 显卡尽量插在主板 **PCI-e 第一槽**，否则可能识别不到

## 快速开始

1. 把 `amdvbflash*.exe` 放进 `Software\`（任意 5.x 版本，多个也行）
2. 把 `driver\`（`amdtools.inf`、`AmdTools64.sys`、`Amdtools.cat`、`devcon64.exe`、`admin_*.bat`）放好
3. 双击 `AutoAMDVBFlash.bat` → 备份 VBIOS 到 `vbios_backups\`
4. 想刷固件：把 `.rom` 拖到 `AutoAMDVBFlash.bat` 图标上

![把 .rom 拖到脚本图标上](docs/drag-drop.png)

*备份就双击脚本；刷写就把 `.rom` 从任意文件夹拖到脚本图标上（出现「打开」提示时松手）*

## 使用说明

### 备份

双击脚本，或在已有管理员权限的窗口里运行。备份文件名形如
`Navi23_<时间>_bus03_pn<BIOS P/N>.S02.rom`，同时保留 `flasher_out.log`（刷写程序原始输出）。

### 强刷

把 `.rom` 拖到脚本上，脚本会先备份、再刷写。遇到校验拒绝时：

![强刷界面](docs/flash-blocked.png)

![输入 Y 确认](docs/confirm-y.png)

输入 `Y` 才会强制刷写；输入其它内容直接放弃，显卡不动。

![取消](docs/aborted.png)

### 选版本

双击 `选择刷写器.bat`（中文）或 `Choose-Flasher.bat`（英文），会列出三个目录里所有 `amdvbflash*.exe`，
输入序号即写入 `flasher.txt` 固定下来；输入 `0` 恢复自动（版本号最大者胜出）。

![选版本界面：左为英文 Choose-Flasher.bat，右为中文 选择刷写器.bat](docs/version-picker.png)

### 搜索顺序

①脚本目录 → ②`.\Software` → ③`..\Software`，第一个有刷写程序的目录生效。

## 常见问题

| 现象 | 含义 / 处理 |
|---|---|
| `0xA00003FF PartNumber mismatch` | 跨型号混刷，脚本会要求 `Y` 后用 `-fp` 强刷 |
| `0xA00003FE SSID mismatch` | 跨品牌混刷；脚本不传 `-fs`，确认后仍会被拒绝，只能换成本品牌对应的 ROM |
| `0xA00003FC Same IFWI image already flashed` | 镜像与卡上一致；`Y` 则用 `-fa` 重刷（写第二分区） |
| `The AMD Special Tools Driver ... not installed` | `driver\` 缺失或加载失败，脚本会自动加载，失败时看窗口提示 |
| 刷完提示 `Please REBOOT` | 正常。**重启后再刷一遍**，两个 SPIROM 分区各刷一次才算完成 |

**要不要进安全模式**：正常刷写不必。官方从 5.0.572 起就支持在装了 AMD 驱动的情况下刷写。
但**变砖后**建议进安全模式再刷回，见下节「变砖救砖」。

## 变砖救砖

刷完后显卡点不亮、设备管理器显示错误，或脚本提示 `no AMD GPU/APU detected`（刷写程序一张卡都列不出来）时：

1. 重启进**安全模式**（显示器接核显或另一块亮机卡），再运行本脚本刷回固件。变砖后正常模式下 AMD 驱动会干扰识别，安全模式里刷写程序才能直接访问 SPIROM。
2. 救砖时**优先使用** `amdvbflash_5.0.879_mod_v2.1` 或 `amdvbflash_5.0.905_mod_v2`（用 `选择刷写器.bat` / `Choose-Flasher.bat` 固定版本）。
3. 刷回后重启，确认点亮，再按常规**刷第二遍**（两个 SPIROM 分区各一次）。

## 免责声明

刷写显卡 BIOS 有**变砖风险**，尤其是跨品牌/跨型号混刷。作者不对任何损坏负责。
动手前请确认你有核显或第二块显卡可以救砖，并保留原厂 VBIOS 备份。
脚本里所有强制刷写都需要手动输入 `Y` 确认，默认不强制。

## 许可

MIT，见 [LICENSE](LICENSE)。

---

English documentation: **[README.en.md](README.en.md)**

