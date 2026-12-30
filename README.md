# 红警大战僵尸

<p align="center">
  <img src="assets/logo.png" width="420" alt="红警大战僵尸">
</p>

在《植物大战僵尸》的草坪上建造基地，指挥《红色警戒 2》的部队抵御僵尸。

[下载游戏（Windows）](https://github.com/very-small-bomb/RA2-vs-PvZ/releases/latest) · [安装教程](docs/download.md) · [老存档继承](docs/download.md#保留进度) · [B 站介绍视频](https://www.bilibili.com/video/BV1siSuzVEEL/) · [更新日志](CHANGELOG.md)

[常见问题](docs/faq.md) · [启动排查](docs/known-issues.md) · [反馈问题](docs/feedback.md)

## 技术路线

《植物大战僵尸》负责草坪和僵尸，《红色警戒 2：尤里的复仇》负责建造、采矿和部队作战。两个引擎同时运行，通过共享内存同步画面、操作和伤害。C++ 桥接程序沿用了 [SkyCraft](https://github.com/chasmlol/SkyCraft) 的部分通信代码并作了修改。

作者：[犯罪手法是小型炸弹](https://space.bilibili.com/3632307223136934)（B 站 UID 3632307223136934）

<details>
<summary>鸣谢</summary>

感谢两款原作的开发者，以及 SkyCraft、CnCNet、Ares、Phobos、Syringe、MinHook、cnc-ddraw 和 MapTool 项目的贡献者。相关许可见游戏包内的 `游戏\第三方许可.txt`。

**汉化鸣谢**

- 《植物大战僵尸》汉化第二版的汉化组：中文文本、菜单美术与字库。
- 《红色警戒 2》和《尤里的复仇》的汉化组及中文本地化贡献者：中文文本与字体资源。

</details>
