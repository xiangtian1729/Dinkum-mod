# Dinkum 联机模组整合包

和朋友一起规划岛屿、捕捉野生动物当伙伴，或在流星雨之夜接下神秘人的悬赏。整合包提供 11 个组件，装好后可以在游戏设置里开关模组、检查更新。

**[⬇ 一键下载模组整包 · v2026.12.25-1 · 33.5 MiB](https://github.com/xiangtian1729/Dinkum-mod/releases/download/v2026.12.25-1/Dinkum-Modpack-v2026.12.25-1.zip)**　·　[全部版本](https://github.com/xiangtian1729/Dinkum-mod/releases)　·　[模组清单](#模组清单)

适用 Steam 版 Dinkum · Windows 64 位 · BepInEx 6.0.0-pre.1（Unity Mono x64）

> **第一次安装？** 整包已按游戏目录排好，包含 10 个插件和 1 个启动组件。还没装 BepInEx 的玩家，请先下载 [BepInEx 官方前置包](https://github.com/BepInEx/BepInEx/releases/download/v6.0.0-pre.1/BepInEx_UnityMono_x64_6.0.0-pre.1.zip)。GitHub 自动生成的 **Source code** 压缩包里没有模组。

## 首次安装

1. **备份存档。** 先睡觉保存进度，完全退出游戏。按 `Win + R`，输入 `%USERPROFILE%\AppData\LocalLow\James Bendon\Dinkum`，把对应的 `Slot0`、`Slot1` 等存档文件夹复制到其他位置。
2. **找到游戏目录。** 在 Steam 库中右键 Dinkum → 管理 → 浏览本地文件。看到 `Dinkum.exe` 就找对了。
3. **安装前置。** 已安装上述版本可跳过。将前置包里的文件解压到游戏目录，启动游戏至主菜单后退出。
4. **安装整包。** 解压顶部下载的 ZIP，把其中的 `BepInEx` 文件夹拖到游戏目录，选择合并。已有旧版或停用模组的玩家请先看[更新说明](#更新与联机)。
5. **确认加载。** 从 Steam 启动游戏，打开 **选项 → 设置 → 游戏玩法**。在「24 小时制」下方看到「检查并更新模组」和模组列表，就可以开始了。

安装后对照下面的路径检查层级，避免多套一层 `BepInEx`。

```text
Dinkum/
├── Dinkum.exe
└── BepInEx/
    ├── patchers/
    │   └── IslandModsBoot.dll
    └── plugins/
        ├── IslandMods.dll
        └── … 其余 9 个插件
```

## 模组清单

以下版本随 `v2026.12.25-1` 整包提供。

| 模组 | 版本 | 玩法与用途 |
| --- | --- | --- |
| Bond Balls · 大师球 | 1.1.0 | 在工作台制作三种大师球，捕捉野生动物并召出伙伴协助战斗。 |
| Hunter Kit · 猎人装备 | 1.0.1 | 制作猎人服装和饰品，为猎人头盔换上短檐猎帽外观。 |
| Extra Monsters · 额外怪物 | 3.5.3 | 流星雨预报当天去公告板接悬赏，日落后挑战神秘人，获得暗影宝珠召唤援军。 |
| Wizard Staff · 巫师法杖 | 1.0.0 | 用岩石法杖、珍珠和雷电囊制作，施放可连续命中三个敌人的连锁闪电。 |
| Island Planner · 岛屿规划 | 1.5.0 | 主岛户外按 **P**，选两个对角格预览范围，再确认批量施工。 |
| Shared Island Progress · 岛屿进度共享 | 1.1.0 | 让访客参与部分岛屿进度和任务，例如富兰克林的「A Rare Ore」。 |
| MPFix · 联机兼容补丁 | 1.1.0 | 处理多人模式下商店、物品说明和连续投料的兼容问题。 |
| The Only QOL Mod Needed | 1.2.59 | 提供冲刺、二段跳、快捷收纳等可配置功能。 |
| Expanded Shops · 商店扩展 | 1.0.41 | 扩充商店货架和目录选品。 |
| Island Mods · 模组管理器 | 1.3.0 | 在游戏设置中切换模组、检查更新，保留停用物品的编号。 |
| Island Mods Boot · 启动组件 | 1.1.0 | 游戏启动时校验并应用暂存更新，再处理模组开关。 |

## 更新与联机

- **更新已有安装**　回到主菜单，打开 **设置 → 游戏玩法 → 检查并更新模组**。管理器只下载有变化的文件，保留停用状态。下载完成后默认倒计时两秒重启，再点一次可以取消倒计时。
- **在岛上更新**　请先睡觉存档再重启。强制重启会丢失未保存的进度。开关旁的星号表示下次启动生效。
- **好友联机**　建议房主和访客使用同一游戏版本、同一整包。OnlyQol、Expanded Shops、大师球、猎人装备、额外怪物和巫师法杖需要全员保持版本和启用状态一致。进度共享建议仅在可信好友房使用。
- **手动换版**　退出游戏并备份原文件，检查同名 `.dll` 和 `.dll.modoff`，只保留符合开关状态的一份。停用物品模组前请卸下装备、收回伙伴。遇到「模组未启用」占位物品时，先恢复对应模组，避免出售或丢弃。

<details>
<summary>排查加载问题与校验下载</summary>

- **找不到设置入口**　确认安装的是 Unity Mono x64 前置，检查上面的目录层级，再打开 `BepInEx/LogOutput.log` 搜索 `Island Mods`。
- **提示 gameMvid 不匹配**　当前游戏程序集与发布包不兼容。请核对游戏版本或等待适配，避免强行覆盖 DLL。
- **下载校验**　[本版 pack.json](https://github.com/xiangtian1729/Dinkum-mod/releases/download/v2026.12.25-1/pack.json) 列出了每个 DLL 的路径、大小和 SHA256。[最新更新清单](https://github.com/xiangtian1729/Dinkum-mod/releases/latest/download/pack.json) 供游戏内更新使用，无需手动安装。
- **整包 SHA256**　`ED4D966BCBB739C0A45A93E307C2B64FE3B390AFA5B91350D6F166E1F84B551A`

</details>
