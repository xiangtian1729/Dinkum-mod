# Dinkum 联机模组整合包

和朋友一起建岛、抓伙伴、打首领。整合包提供 12 个组件，支持游戏内一键更新。

[下载安装](#download)　·　[模组清单](#模组清单)　·　[联机说明](#更新与联机)

![怪物图鉴，按体型对比神秘人、霸王龙、变异霸王龙和喷火飞龙](docs/images/bestiary.png)

## 和朋友一起玩什么？

- **一起建岛**　手持工具按 **P**，点两个对角格，预览后批量施工。也可以把规划发给队友。
- **一起发展小岛**　访客也能靠交易帮商人入驻，交光盘给富兰克林解锁全岛科技。
- **一起狩猎**　流星雨预报当天去公告板接悬赏，日落后找神秘人。打赢能拿到暗影宝珠，召他回来帮忙。
- **日常更省事**　冲刺、二段跳、快捷收纳都能配置，商店货架和订购目录也有更多选择。

| 首领战 · 离线演示 | 龙裔工坊 · 配方图 |
| :--- | :--- |
| ![喷火飞龙与变异霸王龙的火焰和陨石招式](docs/images/battle.jpg) | ![三种首领掉落材料与工作台合成路线](docs/images/forge.jpg) |
| 躲开飞龙的火焰和变异霸王龙的陨石。战斗中可以看到首领血条和出招进度。 | 收集首领掉落物，在工作台打造龙牙长矛、陨星岩杖和火焰喷射器。 |

| 大师球 | 猎人装备 | 巫师法杖 |
| :---: | :---: | :---: |
| <img src="docs/images/ball.png" width="80" alt="高级大师球"> | <img src="docs/images/hunter.png" width="96" alt="猎人套装、宝石项链和靴子"> | <img src="docs/images/staff.png" width="88" alt="巫师法杖"> |
| 手持球按 **V** 捕捉野生动物，再按 **V** 放出伙伴并肩作战。 | 穿猎装提高闪避，戴上宝石项链抵御灼烧、中毒或眩晕。 | 按住攻击键连续放电，一道闪电最多击中三个敌人。 |

<a name="download"></a>

## 下载 Island Mods 1.3.3

适用 Steam 版 Dinkum · Windows 64 位 · BepInEx 6.0.0-pre.1（Unity Mono x64）

**只需选一个包。** 已安装管理器的玩家可以先在主菜单检查更新。若旧版连不上 GitHub，请退出游戏后用精简包手动升级。

| 你的游戏环境 | 下载 | 包含内容 |
| --- | --- | --- |
| 从未装过模组 | [启动包 · 617 KiB](https://github.com/xiangtian1729/Dinkum-mod/releases/download/v2026.12.28-2/IslandMods-1.3.3-Starter.zip) | BepInEx、管理器和启动组件。进游戏后下载其余 10 个模组。 |
| 已有兼容的 BepInEx 6 | [精简包 · 38 KiB](https://github.com/xiangtian1729/Dinkum-mod/releases/download/v2026.12.28-2/IslandMods-1.3.3-ManagerOnly.zip) | 只含管理器和启动组件，保留原加载器。 |
| 已有兼容的 BepInEx 6，想一次装齐 | [12 组件整包 · 46.4 MiB](https://github.com/xiangtian1729/Dinkum-mod/releases/download/v2026.12.28-2/Dinkum-Modpack-v2026.12.28-2.zip) | 含全部 12 个组件，不含 BepInEx，适合游戏内下载困难的玩家。 |

[本版发布说明](https://github.com/xiangtian1729/Dinkum-mod/releases/tag/v2026.12.28-2) · [全部版本](https://github.com/xiangtian1729/Dinkum-mod/releases) · [模组清单](#模组清单)

## 首次安装

1. 备份存档并退出游戏。在 Steam 库右键 Dinkum → **管理 → 浏览本地文件**。
2. 解压到能看到 `Dinkum.exe` 的目录。启动包要解压全部文件，精简包和整包只需合并 `BepInEx` 文件夹。
3. 先别读档。在主菜单打开 **选项 → 设置 → 游戏玩法 → 检查并更新模组**。等更新重启后，再和房主核对版本。

<details>
<summary>存档位置和安装目录示例</summary>

按 `Win + R`，输入 `%USERPROFILE%\AppData\LocalLow\James Bendon\Dinkum`，将对应的 `Slot0`、`Slot1` 等文件夹复制到其他位置。启动包里的 `winhttp.dll` 应和 `Dinkum.exe` 同级。

```text
Dinkum/
├── Dinkum.exe
└── BepInEx/
    ├── patchers/
    │   └── IslandModsBoot.dll
    └── plugins/
        ├── IslandMods.dll
        └── … 其余 10 个插件
```

</details>

## 模组清单

<details>
<summary>展开查看全部组件、版本与玩法</summary>

以下版本随 `v2026.12.28-2` 整包提供。

| 模组 | 版本 | 玩法与用途 |
| --- | --- | --- |
| Bond Balls · 大师球 | 1.1.0 | 在工作台制作三种大师球，捕捉野生动物并召出伙伴协助战斗。 |
| Hunter Kit · 猎人装备 | 1.0.1 | 制作猎人服装和饰品，为猎人头盔换上短檐猎帽外观。 |
| Extra Monsters · 额外怪物 | 3.6.2 | 流星雨预报当天去公告板接悬赏，日落后挑战神秘人，获得暗影宝珠召唤援军。 |
| Wizard Staff · 巫师法杖 | 1.1.0 | 用岩石法杖、珍珠和雷电囊制作，施放可连续命中三个敌人的连锁闪电。 |
| Ember Deep · 灰烬深庭 | 1.2.2 | 单人模式下，带 4 枚绿宝石碎片和 1 张矿井通行证，在当天首次下矿前选择第四层。取得四级载具许可证后，可向富兰克林委托炉心机甲，装上双锤交替挥击。 |
| Island Planner · 岛屿规划 | 1.5.0 | 主岛户外按 **P**，选两个对角格预览范围，再确认批量施工。 |
| Shared Island Progress · 岛屿进度共享 | 1.1.0 | 让访客参与部分岛屿进度和任务，例如富兰克林的「A Rare Ore」。 |
| MPFix · 联机兼容补丁 | 1.1.0 | 处理多人模式下商店、物品说明和连续投料的兼容问题。 |
| The Only QOL Mod Needed | 1.2.59 | 提供冲刺、二段跳、快捷收纳等可配置功能。 |
| Expanded Shops · 商店扩展 | 1.0.41 | 扩充商店货架和目录选品。 |
| Island Mods · 模组管理器 | 1.3.3 | 在游戏设置中切换模组、通过镜像更新，保留停用物品的编号。 |
| Island Mods Boot · 启动组件 | 1.1.0 | 游戏启动时校验并应用暂存更新，再处理模组开关。 |

</details>

## 更新与联机

- **更新已有安装**　回到主菜单，打开 **设置 → 游戏玩法 → 检查并更新模组**。管理器只下载有变化的文件，保留停用状态。下载完成后默认倒计时两秒重启，再点一次可以取消倒计时。
- **镜像与直连**　默认仓库下会自动尝试三条镜像线路，失败后回退至 GitHub。若官方清单和 API 均不可用，管理器只能按内置清单补齐缺失文件，无法确认最新版本。若只想直连，在 `BepInEx/config/local.dinkum.islandmods.cfg` 的 `[Update]` 下设置 `Mirrors = direct`。
- **在岛上更新**　请先睡觉存档再重启。强制重启会丢失未保存的进度。开关旁的星号表示下次启动生效。
- **好友联机**　建议房主和访客使用同一游戏版本、同一整包。OnlyQol、Expanded Shops、大师球、猎人装备、额外怪物、巫师法杖和灰烬深庭需要全员保持版本和启用状态一致。进度共享建议仅在可信好友房使用。
- **灰烬深庭**　第四层和机甲特技限单人，联机时机甲仅支持地面驾驶。请先更新整包再读档，避免用旧版管理器覆盖含新物品或机甲的存档。
- **手动换版**　退出游戏并备份原文件，检查同名 `.dll` 和 `.dll.modoff`，只保留符合开关状态的一份。停用物品模组前请卸下装备、收回伙伴。遇到「模组未启用」占位物品时，先恢复对应模组，避免出售或丢弃。

<details>
<summary>排查加载问题与校验下载</summary>

- **找不到设置入口**　确认安装的是 Unity Mono x64 前置，检查上面的目录层级，再打开 `BepInEx/LogOutput.log` 搜索 `Island Mods`。
- **提示 gameMvid 不匹配**　当前游戏程序集与发布包不兼容。请核对游戏版本或等待适配，避免强行覆盖 DLL。
- **下载校验**　[本版 pack.json](https://github.com/xiangtian1729/Dinkum-mod/releases/download/v2026.12.28-2/pack.json) 列出了每个 DLL 的路径、大小和 SHA256。[最新更新清单](https://github.com/xiangtian1729/Dinkum-mod/releases/latest/download/pack.json) 供游戏内更新使用，无需手动安装。
- **启动包 SHA256**　`F7373E5FC3A8530D3A396B8D328097A8C4F37D6D07DD8077FD49A20C193DCD23`
- **精简包 SHA256**　`3CCB330E2B0E220A89C1F276181D4755843A4E2E08C7494A794B98E7D267D34B`
- **整包 SHA256**　`2641302C5F68C870AFEB3ED2F2595ADE5DE39D0487F7BB87101EFDB79CE381AA`

</details>
