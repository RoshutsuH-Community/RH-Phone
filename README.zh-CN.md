# 游戏手机

[English](README.md) · [参与共建](CONTRIBUTING.md)

> **《Roshutsu & H》社区设计讨论。** 这里目前只有设计稿，尚未发布可安装的插件或正式接口。

**让其他作者能给自己的 Mod 做一个 App。** 商品通过核心框架进入手机商店，设置通过模组管理打开。需要专属遥控器、相机或任务日志时，作者再登记图标和页面。

[阅读应用、皮肤与能力搭配方案](docs/DESIGN.zh-CN.md) · [提议一个 App 或操作方式](https://github.com/RoshutsuH-Community/RH-Phone/issues/new/choose)

## 接入后能省掉哪些工作？

- 应用发现、图标、页面导航、通知、公共控件和输入交还由手机提供。
- 玩家可以拖动图标、跨页整理、调整底栏、隐藏应用并保留排列。
- 皮肤可以改变机身、屏幕形状、系统界面、应用控件和切换动画。壁纸单独选。
- 购物和能力页面读取核心框架，设置页面对接模组管理。各自的数据仍由原提供方维护。

还有一个可选玩法。手机等级决定这次出门能带几项已学会的能力，每佩戴一项占一格，卸下才腾出位置。你最想装什么应用？

## 三个项目怎样配合

核心框架和模组管理是两个并列的底层 Mod。作者可以直接接入其中任一个，无需安装手机。手机依赖核心框架，对接模组管理，并向其他 Mod 提供共用的应用界面。

| Project · 项目 | Role · 分工 |
|---|---|
| [RH Core](https://github.com/RoshutsuH-Community/RH-Core) | Gameplay foundation · 玩法底层，开放注册和执行接口 |
| [RH Mod Manager](https://github.com/RoshutsuH-Community/RH-ModManager) | Settings and input foundation · 配置和按键底层，面向各系列 |
| [RH Phone](https://github.com/RoshutsuH-Community/RH-Phone) | App host built on Core with Mod Manager integration · 依赖核心框架，对接模组管理 |

欢迎用中文或英文提出问题、反例和改进建议。[查看参与方法](CONTRIBUTING.md)。
