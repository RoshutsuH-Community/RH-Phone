# RH Phone

[简体中文](README.zh-CN.md) · [Discussions](https://github.com/RoshutsuH-Community/RH-Phone/discussions) · [Contribute](CONTRIBUTING.md) · [Docs · CC BY-NC-SA 4.0](LICENSES/CC-BY-NC-SA-4.0.txt)

> **Design phase · Roshutsu & H.** This is the project repository for the future mod. We are publishing the design first. There is no installable plugin or stable API here yet.

**Give your mod an app.** A shop listing can appear on the phone through Core. A setting can appear through Mod Manager. A dedicated remote, camera or quest journal can register its own icon and pages.

[Explore app registration, themes and loadouts](docs/DESIGN.md) · [Suggest an app or interaction](https://github.com/RoshutsuH-Community/RH-Phone/issues/new/choose)

## What would an author receive?

- **An app host** for discovery, icons, navigation, notifications, shared controls and input handover.
- **A desktop players can rearrange** with a dock, pages, hidden apps and saved positions.
- **Whole-device themes** covering the shell, screen geometry, system UI, controls and transitions. Wallpaper is a separate preference.
- **Shared views of gameplay and settings.** Shopping and abilities use Core. Settings use Mod Manager. Each provider retains its own data.

One optional idea lets phone level determine how many learned abilities you can equip for an outing. Each equipped ability holds one slot until removed. Which app would you build first?

## How the three projects fit together

Core and Mod Manager are peer foundations. Authors can use either without the phone. Phone depends on Core, integrates Mod Manager and provides shared app services to other mods.

| Project · 项目 | Role · 分工 |
|---|---|
| [RH Core](https://github.com/RoshutsuH-Community/RH-Core) | Gameplay foundation · 玩法底层，开放注册和执行接口 |
| [RH Mod Manager](https://github.com/RoshutsuH-Community/RH-ModManager) | Settings and input foundation · 配置和按键底层，面向各系列 |
| [RH Phone](https://github.com/RoshutsuH-Community/RH-Phone) | App host built on Core with Mod Manager integration · 依赖核心框架，对接模组管理 |

Questions, counterexamples and design changes are welcome in English or Chinese. [How to contribute](CONTRIBUTING.md).

## Documentation license

The original project notes, design drafts and proposal template are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). You may share, translate and adapt them for noncommercial purposes. Credit the authors, link the source and license, retain notices and indicate changes. Shared adaptations must follow the ShareAlike terms. See the [full license](LICENSES/CC-BY-NC-SA-4.0.txt).

Example credit — [RH-Phone contributors, RoshutsuH-Community](https://github.com/RoshutsuH-Community/RH-Phone), CC BY-NC-SA 4.0, translated with additional examples.

This grant covers the original documentation only. The game, mod software, third-party assets and linked material retain their respective rights.
