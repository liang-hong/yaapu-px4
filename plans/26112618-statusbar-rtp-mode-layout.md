# 底部状态栏改版计划

结论：状态栏参数已定（删 GPS 块与 NO GPS 图标、RTP 放大到 MIDSIZE 左置、标签 `MODE:`、两行间距 34px）；`ALT RDY NG00` 只能"保留飞控补丁 + Lua 补卫星数"——官方 PX4 v1.15.4 的 CRSF 帧里没有 readiness 和 fix 类型，回退补丁后 Lua 最多显示 `ALT 06`。

## 一、飞控侧现状（Gitea `ub20tg/PX4_Autopilot1.15.4`，分支 `v1.15.4_micoair`）

| 提交 | 内容 | 与显示的关系 |
|---|---|---|
| `44cbcfb4` | `src/drivers/rc_input/crsf_telemetry.cpp`：flight mode 帧改发 `"<模式> <状态> <fix>"` | 直接产生 `ALT RDY NG` |
| `ddcc07a4` | 同文件 no-fix 由 `NF` 改 `NX` | 避免与 RTK float 混淆 |
| `7f30cdfb` | 该文件内容与 `ddcc07a4` 完全相同（合并后重放） | 同上 |
| `dbe4a982` | 36 个 board 配置文件 | 与显示无关 |

补丁内编码：模式 `MAN/ALT/POS/RTL/MIS/AUT/ACR/TRM/OFB/STB`；状态 `ARM`=已解锁、`RDY`=检查通过且安全开关解除、`NRY`=其余；fix `NG`=无星、`NX`=无定位、`2D/3D/DG/RF/RX/EX`。

## 二、官方 v1.15.4 的 CRSF 帧（能否回退的判断依据）

官方 `crsf_telemetry.cpp` 只发 4 类帧：电池、GPS（经纬度/地速/航向/高度/卫星数）、姿态、飞行模式字符串（全称 Manual/Altitude/Position/Return/Mission/Auto/Acro/Terminate/Offboard/Stabilized）。

| 显示要素 | 官方固件 | 现补丁固件 | Lua 可读 |
|---|---|---|---|
| 飞行模式 | 有，全称 | 有，3 字母 | 有，`getSensorText("FM")` |
| readiness | 无 | 有 | 仅补丁固件 |
| GPS fix 类型 | 无（GPS 帧只带卫星数） | 有 | 仅补丁固件 |
| 卫星数 | 有 | 有 | 有，`telemetry.numSats`（`main.lua:2533`） |

结论：撤回补丁后 `ALT RDY NG00` 无法复现，Lua 侧最多 `ALT 06`；readiness 与 fix 既无传感器也无其他遥测通道可推。要保留这两项只能留补丁（单文件约 80 行）。

## 三、Lua 侧改动（只动 `lib/layoutlib.lua`）

| # | 改动 | 落点 | 做法 |
|---|---|---|---|
| 1 | 删首行重复模式文本 | `110-112` | 整段删除（PX4 下 `main.lua:2611-2614` 令两行同源） |
| 2 | 首行左侧新增 RTP | 原 1 的位置 | `conf.enableCRSF` 为真时 MIDSIZE 绘制；顶栏原有 RTP 不动，全屏共两处 RTP |
| 3 | 删 GPS 块 | `118-153` | HDOP、卫星数、状态字、`nogpsicon`/`nolockicon` 全删；经纬度 `114-117` 保留 |
| 4 | 模式行标签 | `160` | `MODE: %s` |
| 5 | 行距 | `160` | y 由 `252-yDelta` 改 `math.min(230-yDelta+34, LCD_H-20)`：msgRows=4 时两行 top-to-top 34px（上版 58px 太散、原版 22px 太挤），短底栏自动回落到 `LCD_H-20` 防溢出 |
| 6 | 模式行末尾加 2 位卫星数 | `155-160` | 格式 `<模式> <状态> <fix><卫星数>`：无星 `00`、100 以上统一 `A0`；官方固件单段文本走缩写表 |

```lua
-- #2：main.lua 里的 getSensorNumber 是 local，layoutlib 只能用全局 getValue
local function num(name)
  return tonumber(getValue(name)) or 0
end
lcd.drawText(1, 230-yDelta,
  string.format("RTP: %d/%d/%d", num("RQly"), num("TQly"), num("TPWR")),
  MIDSIZE+CUSTOM_COLOR)
```

```lua
-- #6："ALT RDY NG" → "ALT RDY NG02"；官方固件单段时 → "ALT 06"
local n = math.floor((telemetry.numSats or 0) + 0.5)
local sats = n >= 100 and "A0" or string.format("%02d", n)
local a, b, c = string.match(px4Mode, "^(%S+)%s+(%S+)%s+(%S+)$")
local strMode
if a then
  strMode = string.format("%s %s %s%s", a, b, c, sats)
else
  strMode = string.format("%s %s", px4Abbrev[px4Mode] or px4Mode, sats)
end
lcd.drawText(1, modeRowY, string.format("MODE: %s", strMode), MIDSIZE+CUSTOM_COLOR)
```

`px4Abbrev` = `{Manual="MAN", Altitude="ALT", Position="POS", Return="RTL", Mission="MIS", Auto="AUT", Acro="ACR", Stabilized="STB", Offboard="OFB", Terminate="TRM"}`；`no telemetry`/`N/A` 不在表内，原样显示。

宽度核对：`MODE: ALT RDY NG00` 约 18 字符 ≈ 145px（MIDSIZE），未触右侧计时器。

## 四、已确认

| 项 | 结论 |
|---|---|
| 飞控补丁 | 保留（回退则只能 `ALT 06`） |
| 无 GPS 时卫星数 | `00` |
| 卫星数 ≥100 | 统一 `A0`，无 A1 等更大值 |
| 字段顺序 | 模式、状态、fix、卫星数，如 `ALT RDY NG00`；fix 与卫星数之间无空格 |
| GPS 块 | HDOP/卫星数/状态字/图标全删，经纬度保留 |
| 标签 | `MODE:` |
| 行距 | 两行 top-to-top 34px（`math.min(230-yDelta+34, LCD_H-20)`） |
| RTP 字号 | MIDSIZE，与模式行同高 |
| RTP 位置 | 两处：顶栏原有 SMLSIZE 版本保持不动；状态栏首行左侧新增 MIDSIZE 版本（位置即被删的重复模式文本处） |

## 五、实施与验证

- 只改 `lib/layoutlib.lua`，`main.lua` 顶栏与飞控仓库都不动
- 无需重编 `.luac`：`main.lua:643` 的 `utils.doLibrary` 固定 `loadScript(...".lua")`
- 本机无 `lua`/`luac`（仓库 `.luac` 为 Lua 5.2 字节码 `1B 4C 75 61 52`），只能静态检查 + 实机验证
- 实机清单：RTP 与计时器不重叠；`MODE: ALT RDY NG00` 不越界；无定位/有定位切换时卫星数跟随；msgRows=1/2/4 布局正常
- 通过后单条提交，附中文说明
