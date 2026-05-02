# PINK MANRRY

> 一款清新像素风格的2D横版收集闯关游戏

## 游戏简介

《PINK MANRRY》是一款为Windows平台开发的2D横版闯关游戏。玩家扮演粉色像素小人，在横版关卡中奔跑、跳跃，避开尖刺陷阱，利用移动平台，收集樱桃并抵达终点。

游戏旨在通过清新自然的像素画风、简单友好的操作与轻松的收集玩法，为玩家提供一段放松身心的休闲体验。

## 游戏截图

<img width="1393" height="776" alt="unity_start" src="https://github.com/user-attachments/assets/a4519dfe-71ae-4f00-84af-65be733eaec4" />



## 操作说明

| 操作 | 按键 |
|------|------|
| 左右移动 | A / D |
| 跳跃 | 空格键 |

## 游戏功能

- 角色移动与跳跃（支持跳跃缓冲与可变高度）
- 障碍物交互（尖刺陷阱、移动平台、圆锯）
- 樱桃收集系统（触发得分、音效、对象销毁）
- 关卡目标驱动（收集所有樱桃并抵达终点）
- 平滑的角色与平台交互
- 可调跳跃手感

## 运行环境

| 项目 | 要求 |
|------|------|
| 操作系统 | Windows 7 及以上 |
| 硬件 | 支持 Windows 的计算机（推荐独立显卡） |
| 运行环境 | Unity 运行时组件（通常随游戏自带） |

## 主要脚本说明

| 脚本 | 功能 |
|------|------|
| PlayerMovement.cs | 玩家移动控制 |
| PlayerLife.cs | 玩家生命管理 |
| Item_collector.cs | 物品收集逻辑 |
| AllControl.cs | 物品收集总控 |
| Finish.cs | 检查点结算逻辑 |
| StickyPlatform.cs | 平台粘附逻辑 |
| WaypointFollower.cs | 路径点跟随逻辑 |
| Camera.cs | 摄像机控制 |
| Rotate.cs | 对象旋转控制 |
| StartMenu.cs | 开始页面 |
| EndMenu.cs | 结束页面 |

## 下载与运行

1. 使用 Unity Hub 打开本项目文件夹
2. 在 Unity 编辑器中打开 `Assets/Scenes/Start.unity` 场景
3. 点击运行按钮开始游戏

## 开发技术

- 游戏引擎：Unity
- 开发语言：C#
- 平台：Windows

## 开发者

- GitHub：[Sybary-lee](https://github.com/Sybary-lee)

**祝你玩得愉快！🍒**
