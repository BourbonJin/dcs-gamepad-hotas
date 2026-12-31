# F-16C Block 50 — 手柄 HOTAS 键位方案

- **配置文件**：[`config/f16c-controller.diff.lua`](config/f16c-controller.diff.lua)
- **适用设备**：北通鲲鹏 70（XInput，4 背键 + 2 拓展肩键）或其他兼容背键映射的 XInput 手柄
- **定位**：空对空构型为主，兼顾基础起降、雷达控制与电台操作
- **更新日志**：[`CHANGELOG.md`](CHANGELOG.md)

---

## 一、手柄分层键位图解

### 基础层与轴映射（不按背键）
![F-16C Block 50 手柄基础层与轴映射](assets/4_F16C_手柄基础层与轴映射.png)

### 背键修饰层 HOTAS 映射（空对空专用）
![F-16C Block 50 手柄背键修饰层 HOTAS 映射](assets/5_F16C_手柄背键修饰层HOTAS映射.png)

---

## 二、真机 HOTAS 参考与空对空速查

### 侧杆与油门 HOTAS 示意图
| 侧杆 HOTAS | 油门 HOTAS |
| --- | --- |
| ![F-16C 侧杆 HOTAS 示意图](assets/1_F16C_侧杆HOTAS示意图.png) | ![F-16C 油门 HOTAS 示意图](assets/2_F16C_油门HOTAS示意图.png) |

### 空对空 HOTAS 功能速查（短按 / 长按 / 持续）
![F-16C 空对空 HOTAS 功能速查](assets/3_F16C_空对空HOTAS功能速查.png)

---

## 三、轴参数实测表

| 功能 | 轴映射 | 曲率 (Curvature) | 死区 (Deadzone) | 反转 (Invert) | 说明 |
| --- | --- | --- | --- | --- | --- |
| 俯仰 (Pitch) | `JOY_Y` | `0.20` | `0.01` | 否 | 缓解短摇杆中心过灵敏 |
| 横滚 (Roll) | `JOY_X` | `0.20` | `0.01` | 否 | 缓解短摇杆中心过灵敏 |
| 方向舵 (Rudder) | `JOY_Z` | `0.20` | `0.00` | 是 | LT/RT 合并轴作为脚蹬；移除默认 `JOY_RZ` |
| 推力 (Thrust) | 已移除默认轴 | — | — | — | 改用 `Y/X` 按键平滑增减 |
| 雷达光标 X 轴 | `JOY_RX` | `0.21` | `0.01` | 否 | FCR / HSD 光标水平移动 |
| 雷达光标 Y 轴 | `JOY_RY` | `0.20` | `0.01` | 是 | FCR / HSD 光标垂直移动 |

---

## 四、按键映射速查（与 `.diff.lua` 同步）

### 1. 基础层（无修饰键）

| 手柄按键 | DCS ID | 功能 |
| --- | --- | --- |
| `A` | `JOY_BTN1` | 照相枪/机炮扳机 - 第二级 |
| `B` | `JOY_BTN2` | 减速板开关 - 前/收起 |
| `X` | `JOY_BTN3` | 油门 平滑减小 |
| `Y` | `JOY_BTN4` | 油门 平滑增大 |
| `RB` | `JOY_BTN6` | 武器投放按钮 - 按下 |
| 视图键 (Back) | `JOY_BTN7` | 前轮转向 / 空中加油断开 / 导弹切换按钮 |
| 菜单键 (Start) | `JOY_BTN8` | F1 驾驶舱视角 |
| `M6 (LS)` | `JOY_BTN9` | 格斗/导弹超控开关 - 格斗 (DGFT) |
| `M5 (RS)` | `JOY_BTN10` | 格斗/导弹超控开关 - 导弹超控 (MSL) |
| 十字键 上/下/左/右 | `POV1` | 四向配平（机头向下/向上、左翼/右翼向下） |

### 2. 背键修饰层

#### `M4` (`LCtrl`) — 目标管理 TMS + 雷达辅助
| 组合键 | 功能 |
| --- | --- |
| `LCtrl + 十字键 上/下/左/右` | 目标管理开关 (TMS) 上/下/左/右 |
| `LCtrl + A` (`JOY_BTN1`) | 天线俯仰旋钮 - 逆时针 |
| `LCtrl + B` (`JOY_BTN2`) | 天线俯仰旋钮 - 顺时针 |
| `LCtrl + X` (`JOY_BTN3`) | 慢速缩小 |
| `LCtrl + Y` (`JOY_BTN4`) | 慢速放大 |

#### `M2` (`LAlt`) — 显示管理 DMS + 飞行辅助
| 组合键 | 功能 |
| --- | --- |
| `LAlt + 十字键 上/下/左/右` | 显示管理开关 (DMS) 上/下/左/右 |
| `LAlt + A` (`JOY_BTN1`) | 起落架手柄 - UP/DN |
| `LAlt + B` (`JOY_BTN2`) | 减速板开关 - 后/展开（暂态） |
| `LAlt + X` (`JOY_BTN3`) | 照相枪/机炮扳机 - 第一级 |
| `LAlt + Y` (`JOY_BTN4`) | 机轮刹车 - 开/关 |
| `LAlt + M6 (LS)` (`JOY_BTN9`) | 启用开关 - 按下 |
| `LAlt + M5 (RS)` (`JOY_BTN10`) | 扩展/FOV 按钮 - 按下 |

#### `M3` (`LShift`) — 对抗管理 CMS + 模式回中
| 组合键 | 功能 |
| --- | --- |
| `LShift + Y` (`JOY_BTN4`) | 对抗管理开关 (CMS) - 前 |
| `LShift + A` (`JOY_BTN1`) | 对抗管理开关 (CMS) - 后 |
| `LShift + X` (`JOY_BTN3`) | 对抗管理开关 (CMS) - 左 |
| `LShift + B` (`JOY_BTN2`) | 对抗管理开关 (CMS) - 右 |
| `LShift + LB` (`JOY_BTN5`) | 箔条抛射式对抗分类开关 - ON/OFF |
| `LShift + RB` (`JOY_BTN6`) | 诱饵弹抛射式对抗分类开关 - ON/OFF |
| `LShift + M6 (LS)` (`JOY_BTN9`) | 格斗/导弹超控开关 - 向内循环 |
| `LShift + M5 (RS)` (`JOY_BTN10`) | 格斗/导弹超控开关 - 向外循环 |
| `LShift + 十字键 下` | F10 战区地图视角 |

#### 双修饰键与扩展层（低频/防误触）
| 组合键 | 功能 |
| --- | --- |
| `LAlt + LCtrl + 十字键 上` | 发送开关 - UHF（调出无线电菜单） |
| `LAlt + LCtrl + 十字键 下` | 发送开关 - VHF（调出无线电菜单） |
| `LAlt + LCtrl + 十字键 左` | 油门 - 关车位 |
| `LAlt + LCtrl + 十字键 右` | 油门 - 慢车 |
| `LAlt + LShift + LB` (`JOY_BTN5`) | 发送开关 - UHF (VOIP) |
| `LShift + RAlt + RB` (`JOY_BTN6`) | 发送开关 - VHF (VOIP) |
| `RAlt + 视图键` (`JOY_BTN7`) | 自动驾驶俯仰开关 - 上 |
| `RAlt + 菜单键` (`JOY_BTN8`) | 自动驾驶俯仰开关 - 下 |
