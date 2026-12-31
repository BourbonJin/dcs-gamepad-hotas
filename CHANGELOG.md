# Changelog

本仓库遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 与 [语义化版本](https://semver.org/lang/zh-CN/)。

## [v1.1.0] - 2026-12-31

### Added
- **F/A-18C Lot 20 正式版**：补齐 `README.md`、`CHANGELOG.md` 与 5 张配图（官方手册 3 张 + 白底极简无框手柄映射图解 2 张）。
- **F-15C (FC3) 正式版**：补齐 `README.md`、`CHANGELOG.md` 与 5 张配图（官方手册驾驶舱/VSD RWS/TWS 3 张 + 白底极简无框手柄映射图解 2 张）。
- 发布 `v1.1.0` 全机型打包资产（含各机型独立 zip 与全集合 zip）。

### Changed
- 统一将仓库内全部机型（`F-16C`、`F/A-18C`、`F-15C`）`.diff.lua` 中所有轴命令的曲率 (`curvature`) 调整为 `0.2`。

## [v1.0.0] - 2026-12-31

### Added
- 初始化 `dcs-gamepad-hotas` 系列仓库结构，支持按机型目录持续归档与版本追踪。
- **F-16C Block 50（第一期正式版）**：
  - 归档 `aircraft/f-16c/config/f16c-controller.diff.lua`。
  - 归档 5 张中文可视化图解（侧杆 HOTAS、油门 HOTAS、空对空功能速查、手柄基础层与轴映射、背键修饰层映射）。
  - 编写完整 `aircraft/f-16c/README.md` 与 `aircraft/f-16c/CHANGELOG.md`。
  - 发布 `dcs-gamepad-hotas-f16c-v1.0.0.zip` 打包资产。
- 预归档 `F/A-18C` 与 `F-15C (FC3)` 的 `.diff.lua` 草稿配置，等待后续补齐图解与正式说明。
- 新增 `templates/aircraft-README-template.md` 供后续机型（如 JF-17）复用。
