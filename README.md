# DCS Gamepad HOTAS

一套面向 **DCS World** 的手柄（Gamepad）HOTAS 键位映射与图解归档仓库。

通过将手柄背键 / 拓展肩键映射为修饰键（Modifier），在保留双手持握体验的前提下，将有限的手柄按键扩展为接近真机侧杆 + 油门的多层 HOTAS 操作体系，并为每个机型提供 **`.diff.lua` 配置文件**、**可视化键位图解**、**轴参数** 与 **版本更新记录**。

> **当前默认测试硬件**：北通鲲鹏 70（XInput 模式，4 背键 + 2 拓展肩键）  
> 其他带背键的 XInput 手柄（如 Xbox Elite、飞智、雷蛇等）只需在驱动中将背键映射为相同修饰键即可复用。

---

## 机型索引

| 机型 | 状态 | 最新版本 | 配置与图解 |
| --- | --- | --- | --- |
| **F-16C Block 50** | 正式版（含完整图解） | `v1.1.0` | [查看目录](aircraft/f-16c/README.md) · [下载 Release](https://github.com/BourbonJin/dcs-gamepad-hotas/releases/tag/v1.1.0) |
| **F/A-18C Lot 20** | 正式版（含完整图解） | `v1.1.0` | [查看目录](aircraft/fa-18c/README.md) · [下载 Release](https://github.com/BourbonJin/dcs-gamepad-hotas/releases/tag/v1.1.0) |
| **F-15C (FC3)** | 正式版（含完整图解） | `v1.1.0` | [查看目录](aircraft/f-15c/README.md) · [下载 Release](https://github.com/BourbonJin/dcs-gamepad-hotas/releases/tag/v1.1.0) |
| **JF-17 Thunder** | 规划中 | — | — |

---

## 背键修饰键约定（通用层设计）

本系列尽量在所有机型间保持统一的肌肉记忆：

| 手柄背键 | 映射键盘修饰键 | 通用职责 |
| --- | --- | --- |
| `M1` | `LWin` | 预留 / 机型特有快捷层（如 F/A-18C 武器快选） |
| `M2` | `LAlt` | 显示管理（DMS / Sensor Control）+ 飞行辅助（起落架、刹车、减速板展开） |
| `M3` | `LShift` | 对抗措施（CMS / Flare & Chaff）+ 模式循环 |
| `M4` | `LCtrl` | 目标管理（TMS / TDC）+ 雷达俯仰 + 视角缩放 |

---

## 快速导入指南

1. 前往 [Releases](https://github.com/BourbonJin/dcs-gamepad-hotas/releases) 下载对应机型的压缩包，或在仓库对应 `aircraft/<机型>/config/` 中下载 `.diff.lua`。
2. 在手柄驱动软件中，将背键按上表映射为 `LWin` / `LAlt` / `LShift` / `LCtrl`（确保 DCS 处于前台时按键透传生效）。
3. 启动 DCS World → **设置（Options）** → **控制（Controls）** → 选择对应机型。
4. 点击手柄设备列任意单元格，选择 **加载配置（Load Profile）**，选中下载的 `.diff.lua`。
5. 在 **轴命令（Axis Commands）** 中确认 `俯仰 / 横滚 / 方向舵 / 雷达光标` 是否正常响应；如使用的手柄 GUID 或轴名不同，按图解中的曲率、死区与反转参数核对即可。

> **提示**：`.diff.lua` 为 DCS 的增量配置文件（仅记录相对于默认绑定的差异），如发现默认视角 POV 与配平冲突，建议确认默认 `视角慢速` 绑定已被移除。

---

## 仓库结构

```text
dcs-gamepad-hotas/
├── README.md                          # 系列总览与导入指南
├── CHANGELOG.md                       # 系列版本更新日志
├── LICENSE                            # MIT 开源许可
├── aircraft/
│   ├── f-16c/                         # F-16C Block 50（正式版 v1.1.0）
│   │   ├── README.md                  # 图解、轴参数与完整键位表
│   │   ├── CHANGELOG.md               # 机型专属更新日志
│   │   ├── config/f16c-controller.diff.lua
│   │   └── assets/                    # 侧杆/油门/空战速查/手柄分层图解
│   ├── fa-18c/                        # F/A-18C Lot 20（正式版 v1.1.0）
│   │   ├── README.md
│   │   ├── CHANGELOG.md
│   │   ├── config/fa18c-controller.diff.lua
│   │   └── assets/                    # 驾驶杆/油门/TDC/白底极简手柄图解
│   └── f-15c/                         # F-15C FC3（正式版 v1.1.0）
│       ├── README.md
│       ├── CHANGELOG.md
│       ├── config/f15c-controller.diff.lua
│       └── assets/                    # 驾驶舱/VSD 雷达/白底极简手柄图解
└── templates/
    └── aircraft-README-template.md    # 新增机型文档模板
```

---

## 版本规范

- 系列仓库采用语义化版本标签（`vX.Y.Z`）：
  - **Major**：跨机型通用架构或背键修饰键布局重大调整
  - **Minor**：新增正式机型（含 `.diff.lua` + 完整图解）或重大键位重构
  - **Patch**：单机型细节微调、轴曲率优化或文档勘误
- 每次正式发布均附带对应机型的独立打包 `.zip` Release 资产。

---

## License

[MIT](LICENSE)
