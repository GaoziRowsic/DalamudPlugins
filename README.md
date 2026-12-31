# DalamudPlugins

## 新月岛罐子助手

作者：Gaozi。当前版本：v1.0.0.7。适用于国服 Dalamud API 15。

支持南北岛固定循环或轮换、罐子刷新计时、自主寻宝与续罐、自动复活、导航及岛内四种钱币自动兑换等功能。

## v1.0.0.7 主要更新

- Bocchi 众包、Eureka Linker、DR 魔法罐计时同级判定，单个有效来源即可使用。新增计时总览、冲突处理和退岛前复核。
- 如需 DR 计时，请同时开启副本 ID 显示和「自动通知新月岛区域事件」中的魔法罐计时。

## v1.0.0.6 主要更新

- 修复自主寻宝误选普通宝箱的问题，增加专属箱重扫、奖励核验及财宝消失后的续罐等待。

## v1.0.0.5 主要更新

- 收紧原生水晶交互距离并按实际水晶对象坐标判断，在魔路菜单打开失败后尝试进一步靠近并重试。南北岛实机效果待验证，6 个复核边界问题留待观察。

## v1.0.0.4 主要更新

- 南北岛水晶改用原生魔路，岛内和幻境村启动不再要求 Lifestream。新增窗口归属保护，修复退岛、风脉导航、接近宝箱和南岛续罐收尾共五项问题。

## v1.0.0.3 主要更新

- 基于 v1.0.0.1，兼容 DR 新旧模块标识并改进北岛续罐的忍者套装恢复。

## v1.0.0.2 主要更新

- 兼容新版 Daily Routines（2.3.3.1+）唯一模块标识符，保留旧名称回退与精准放行机制。
- 修复北岛续罐死亡复活后的职业套装恢复与三元同步稳定检查，加入统一 15 秒等待上限与独立一次故障退岛，在幻境村最多请求切装 5 次，用完后等待手动切回原职业，并保留 `[GEAR]` 诊断日志。
- 修复北岛续罐发现宝箱且 `1531` 消失后的遇怪自动脱战与主动撤离，记录首次有效交互前 `1531` 基线并恢复全部四场景严格开箱证据核验，并将已确认开箱结果跨长战斗保留（遵守 600 秒整轮时限）。

## 安装

1. 在游戏中输入 `/xlsettings`，进入第三方插件库设置。
2. 添加以下地址并保存：

   `https://raw.githubusercontent.com/GaoziRowsic/DalamudPlugins/main/plugins.json`

3. 输入 `/xlplugins`，搜索「新月岛罐子助手」并安装或更新。
4. 输入 `/potbridge` 打开插件，检查所需依赖并配置后启动。

## 依赖

需要 Daily Routines、Bocchi 和 vnavmesh。从其他地点自动前往幻境村需要 Lifestream。可选 Navex 用于自主寻宝。Eureka Linker 提供补充计时。按所选战斗联动功能启用对应的战斗插件。

## 下载与源码

- 发布包：[GitHub Releases](https://github.com/GaoziRowsic/DalamudPlugins/releases)
- 开源源码：[GaoziRowsic/CrescentPotBridge](https://github.com/GaoziRowsic/CrescentPotBridge)（GPL-3.0）

插件包附带 OmenTools 与 GuerrillaNtp 的许可及来源说明。