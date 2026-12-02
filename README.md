# AutoAMDVBFlash

**中文** | [English](README.en.md)

> 本脚本由「玩出个名堂——更具温度的怀旧数码玩乐指南」制作

一个跑在 Windows 下的 AMD 显卡 VBIOS 备份 / 强刷工具：双击备份，拖拽 `.rom` 强刷，自动识别你放在目录里的任意版本 `amdvbflash`。

![主界面：识别到 5 个刷写程序版本并自动选了 879_Moded_v1，备份完成](docs/main-window.png)

*主界面：列出目录里所有 `amdvbflash` 版本、自动选中一个，完成备份并保存到 `vbios_backups\`*

## 它解决什么问题

原版便携刷写包把刷写程序写死成某个固定版本、目录一改名就失效。这个脚本把这些限制去掉了：

- **不再绑死刷写程序**：目录里任何 `amdvbflash*.exe` 都能用，按文件名版本号自动挑最大的
- **目录可以随便改名/移动**：含空格、括号、中文路径都测过；提权不再依赖 `.lnk`
- **拖拽路径不受限**：`.rom` 从任意文件夹拖进来都行，中文名、空格、`&` 都没问题
- **跨型号/降级可强刷**：刷写程序以 PartNumber 或版本不符拒绝时，脚本会列出它的原话，要求输入 `Y` 后用 `-fv -fp` 强制刷写；跨品牌（SSID 不符）不再绕过，确认后仍会被拒绝
- **同镜像可重刷**：`Same IFWI image already flashed` 时询问是否用 `-fa` 重刷，用来写第二个 SPIROM 分区
- **中英双版本**：`AutoAMDVBFlash.bat`（中文，GBK）与 `AutoAMDVBFlash-EN.bat`（英文，纯 ASCII，任意代码页可用）

## 目录结构

```
AutoAMDVBFlash\
├─ AutoAMDVBFlash.bat        主脚本（中文）
├─ AutoAMDVBFlash-EN.bat     主脚本（英文，纯 ASCII）
├─ 选择刷写器.bat             选版本（中文提示）
├─ Choose-Flasher.bat        选版本（英文提示）
├─ Software\                 放 amdvbflash*.exe        ← 需自备
├─ driver\                   AmdTools 驱动及加载脚本    ← 需自备
└─ vbios_backups\            备份产物（运行后生成）
```

> **本仓库只包含脚本**。`amdvbflash*.exe` 是 AMD 的闭源工具，`driver\` 里是 AMD 签名的驱动，
> 均不便随仓库分发，请自备：从 AMD 官方包、作者便携包或你自己的旧目录里取，
> 放到 `Software\` 与 `driver\` 即可。
