<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="rv-checkpoint-plus" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/rv-checkpoint-plus/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/rv-checkpoint-plus?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-RV%20There%20Yet%3F-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/rvthereyet/mods/79"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · **简体中文**

Steam 近期差评里最常见的抱怨：只能在固定的检查点存档。一次跳错、一个 bug 或一头熊，整队人就得回去重来，
而且读档会把之后做的修理全部丢掉。

RV Checkpoint+ 增加了：

| 按键 | 作用 |
|---|---|
| **F5** | **快速存档。** 立即保存房车：损坏、修理、车上的物品、背包以及停放位置。 |
| **F9** | **快速读档。** 回到你最近的快速存档，而不是检查点。 |
| **Shift+F9** | **备份。** 模组会保留游戏自身存档的最近 3 份副本（每次快速存档和检查点各一份）。Shift+F9 列出它们（再按显示更早的），F9 恢复所选的一份。存档损坏也不会毁掉整趟旅程。 |
| **F8** | **检查点菜单。** 回到任意更早的检查点，比如去拿漏掉的物品。再按 F8 继续往前，F9 前往，等待则取消。房车会保留当前的修理状态。 |
| **F7** | **救援房车。** 翻车、卡住或掉出世界？第一次按会把它抬出来。几秒内再按一次，会把它正着放回最后一个安全位置。 |
| **F6** | **脱困。** 把你放到房车门边。**Shift+F6** 把所有玩家都带到房车旁。 |
| （自动） | **修理会被保存**：房车修好几秒后自动保存，读档不会再撤销修理。 |

更多细节：
- **游戏结束会保留你的快速存档。** 房车被毁时游戏会重开，模组会把房车和玩家放回快速存档的位置，而不是检查点。
- **半路退出。** 按 F5，退出，之后用“读取游戏”即可从快速存档继续。
- **旧的快速存档会过期。** 到达新的检查点会替换旧的快速存档。新游戏沿用旧名字时会忽略旧文件。
- **不会出坏档。** 房车在空中或侧翻时模组不会存档。
- **安全读档。** 房车会被端正地放在车轮上，玩家会出现在房车周围（在地面上，绝不会悬空），读取快速存档期间没有人会受伤。

## 安装
本模组需要 **UE4SS** 才能运行。没有它什么都不会发生，Vortex 也不会替你安装 UE4SS。

**最简单：** 下载 `RVCheckpointPlus-<版本>-with-UE4SS.zip`，解压到游戏文件夹（`...\steamapps\common\RV There Yet?`，
也就是有 `Ride.exe` 的那个文件夹）。里面已经把 UE4SS 和模组放在正确位置。启动游戏，按 F5 时屏幕上会出现提示。

**手动 / 你已经装了 UE4SS：**
1. 从较新的 [RE-UE4SS 实验版](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental-latest) 中把 `dwmapi.dll` 和
   `ue4ss` 文件夹复制到 `RV There Yet?\Ride\Binaries\Win64\Ride-Win64-Shipping.exe` 旁边。旧版 UE4SS 可能无法在游戏 v1.4 上启动。
2. 把 `RVCheckpointPlus` 文件夹复制到 `...\Win64\ue4ss\Mods\`。里面已经有 `enabled.txt`。
3. 启动游戏。

设置在 `RVCheckpointPlus\Scripts\config.lua` 中：按键、修理后自动存档、定时自动存档以及屏幕提示的显示时长。

## 多人游戏
- 只有**房主**需要安装模组。本游戏中存档和检查点属于房主。没有模组的玩家也能加入。
- 房车通过游戏自带的网络传送移动，所以每个人那里的房车都会同样移动。
- 玩家通过游戏自带的 `TeleportPlayerTo` 移动。
- 已在合作中测试（房主 + 一位好友，两个游戏副本）。好友也可以安装模组：他的 F6 可用，房主专用按键只会提示他。

## 卸载
删除 `ue4ss\Mods\RVCheckpointPlus`。快速存档保存在它的 `saves` 文件夹里。你的普通存档除了游戏自身的存档功能外，永远不会被修改。

## 兼容性
- 已在游戏版本 **v1.4.1.22327**（UE 5.6）和 UE4SS v3.0.1-1218、Mabutts Valley 地图上测试。
- 不替换任何游戏文件，也不使用 pak 模组。如果游戏更新后失效，请先更新 UE4SS。

## 更新记录
见[英文页面](README.md#changes)。

## 致谢
- 模组由 Claude（Anthropic 的 AI）为 [ImmortalSouull](https://www.nexusmods.com/profile/ImmortalSouull) 制作，由其在游戏中测试并发布。
- UE4SS 由 UE4SS-RE 团队开发。
- RV There Yet? 由 Nuggets Entertainment 开发。

## 许可
© 2026 ImmortalSouull。保留所有权利——本模组**不是开源的**。它只发布在 GitHub 和 [Nexus Mods](https://www.nexusmods.com/rvthereyet/mods/79)。你可以游玩、在视频和直播中展示（注明模组名、作者 ImmortalSouull 以及下载页面并附链接），也可以加入 Nexus Collections。重新上传、修改版本、翻译和复用代码需要我的许可——Discord：**immortal_souul**。完整条款：[LICENSE](LICENSE)；第三方部分：[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。
