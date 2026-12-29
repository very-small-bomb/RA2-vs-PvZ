<p align="center"><img src="assets/versus.png" width="100%" alt="红色警戒 2 对阵植物大战僵尸"></p>

<h1 align="center">红警大战僵尸</h1>

<p align="center"><strong>用《红色警戒 2》的部队，守住《植物大战僵尸》的后院。</strong></p>
<p align="center">Windows 电脑版　·　免费同人游戏　·　4 个章节，20 关</p>
<p align="center"><a href="https://github.com/9chiking9-ship-it/RA2-vs-PvZ/releases/latest"><strong>下载游戏 v0.10.28</strong></a>　·　<a href="https://www.bilibili.com/video/BV1siSuzVEEL/">B 站介绍视频</a>　·　<a href="docs/download.md">安装与存档</a>　·　<a href="CHANGELOG.md">更新日志</a></p>

在草坪上建基地、采矿、造坦克。部队可以自由移动，跨行攻击僵尸。除了常规防守，还有传送带、碾压、铁塔和海战。

## v0.10.28 更新公告 · 奖励箱、矿车与飞碟

- 通关「碾压」可获得奖励箱卡，已通关的旧存档不用重打。带上这张卡，地图上每 2 分钟会随机出现一个奖励箱。
- 武装矿车可以边采矿边开火，不再自动追着僵尸跑。
- 修复了 3-4 和「海战」中飞碟突然消失、在地图外攻击建筑的问题。

[完整更新日志](CHANGELOG.md) · [常见问题](docs/faq.md) · [启动排查](docs/known-issues.md) · [反馈问题](docs/feedback.md)

## 技术路线

《植物大战僵尸》和《红色警戒 2：尤里的复仇》两个引擎同时运行。植僵负责草坪、出怪和僵尸行为，红警负责建造、采矿、部队寻路和武器结算。连接两个引擎的 C++ 程序复用并改造了 [SkyCraft](https://github.com/chasmlol/SkyCraft) 的部分通信代码，通过共享内存同步画面、操作、位置和伤害。

<details>
<summary>游戏实机动图</summary>

<table>
<tr>
<td width="50%"><img src="assets/prism.gif" width="100%" alt="多座光棱塔开火，击穿铁门僵尸的盾牌"><br><strong>光棱塔集火</strong></td>
<td width="50%"><img src="assets/iron-curtain.gif" width="100%" alt="犀牛坦克被铁幕覆盖，挡住巨人僵尸的重击"><br><strong>铁幕挡锤</strong></td>
</tr>
<tr>
<td width="50%"><img src="assets/terror-drone.gif" width="100%" alt="恐怖机器人钻入冰车，冰车变蓝并减速"><br><strong>恐怖机器人钻冰车</strong></td>
<td width="50%"><img src="assets/tank-head.gif" width="100%" alt="头顶坦克的僵尸向前推进，炮塔朝我方开火"><br><strong>坦克头僵尸</strong></td>
</tr>
<tr>
<td width="50%"><img src="assets/eiffel.gif" width="100%" alt="磁暴步兵为埃菲尔铁塔充电，电弧扫过草坪"><br><strong>铁塔保卫战</strong></td>
<td width="50%"><img src="assets/naval.gif" width="100%" alt="海上导弹交火，舰船和泳圈僵尸逼近防线"><br><strong>海战</strong></td>
</tr>
</table>

</details>

同人制作：[犯罪手法是小型炸弹](https://space.bilibili.com/3632307223136934)（B 站 UID 3632307223136934）。本作免费、非商业，与原作官方无关。仓库用于发布游戏、记录更新和收集反馈，不含游戏开发源码。

<details>
<summary>鸣谢</summary>

感谢两款原作的开发者，以及 SkyCraft、CnCNet、Ares、Phobos、Syringe、MinHook、cnc-ddraw 和 MapTool 项目的贡献者。相关许可见游戏包内的 `游戏\第三方许可.txt`。

**汉化鸣谢**

- 《植物大战僵尸》汉化第二版的汉化组：中文文本、菜单美术与字库。
- 《红色警戒 2》和《尤里的复仇》的汉化组及中文本地化贡献者：中文文本与字体资源。

</details>
