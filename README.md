# Minecraft 基岩版附加包简体中文汉化

**Localization_zh_CN v2.3.13** · 收录 **33** 个模组 · 累计 **52,819** 条词条

这里收录了物品和生物名称、任务提示、角色对白、字幕与游戏指南。译文沿用 Minecraft 简体中文版的常用术语，也会根据角色口吻和游戏场景调整表达。

[**下载汉化包 v2.3.13（.mcpack）**](https://github.com/DPswxz/MC-Bedrock-Addons-zh_CN/releases/download/v2.3.13/Localization_zh_CN_v2.3.13.mcpack) · [全部版本](https://github.com/DPswxz/MC-Bedrock-Addons-zh_CN/releases) · [翻译说明](#翻译说明) · [支持模组](#支持模组)

## 翻译说明

本项目收录的模组均由我本人在 Minecraft 官方市场购买。汉化包只提供中文译文，请自行安装并启用对应的原模组。

### 适用版本

**本项目仅保证译文在官方市场发布的最新版模组中生效。** 第三方修改版或旧版可能使用不同的翻译键，导致部分译文无法显示。官方更新后，新增内容也可能暂时保留英文。

### 为什么有些内容仍是英文？

汉化包通过模组语言文件（`.lang`）中的翻译键替换文字。部分模组没有提供语言文件，或只为部分内容提供了翻译键。如果自定义指南书、任务对白或菜单中的文字直接写在加密脚本里，没有对应的翻译键，资源包就无法替换这些文字。

以 **《作物与农场》（Crops & Farms）** 为例，当前版本提供了 131 条可翻译的文本，包括物品名称、物品分类和交互提示。指南书的书名可以显示为“作物与农场指南”，但正文没有对应的翻译键，因此打开书后仍会看到英文。即使汉化包已正确启用，也会出现这种情况。

### 申请新模组汉化与参与贡献

- **想让更多模组支持中文？** 欢迎[提交汉化需求](https://github.com/DPswxz/MC-Bedrock-Addons-zh_CN/issues/new)，附上模组名称、版本和官方市场链接。
- **已经做好翻译或想改进现有译文？** 欢迎提交合并请求（Pull Request），一起完善汉化。请保留原有翻译键、格式代码和占位符，只提交相关译文，不要上传完整模组文件。

## 安装与使用

1. 下载上方的 `Localization_zh_CN_v2.3.13.mcpack`，用 Minecraft 基岩版打开，等待导入完成。
2. 打开世界设置，在“资源包”中激活 `Localization_zh_CN`，将它移到对应模组的资源包上方。
3. 确认已启用原模组，将游戏语言设为简体中文，再进入世界。

如需查看或修改译文，可打开[合并译文](build_pack/texts/zh_CN.lang)或[按模组查找](translated/)。

## 修正精翻版

以下两个模组的官方原包已提供简体中文。表中单独列出修订和补译数量，这些词条已计入下方的支持清单。

| 模组                | 修订已有译文 | 补译缺失词条 |
| :------------------ | -----------: | -----------: |
| [永恒洞穴][m4]      |        2,582 |            — |
| [更好的基岩版][m10] |          916 |           77 |

## 支持模组

按收录词条数从多到少排列。点击中文名称可查看对应的 `.lang` 文件。

| 序号  | 模组名称            | 原名与版本                     | 作者                                 |     词条数 |
| :---: | :------------------ | :----------------------------- | :----------------------------------- | ---------: |
|   1   | [村民新闻][m1]      | Villager News 1.1              | Oreville Studios & Element Animation |     14,753 |
|   2   | [更多方块][m2]      | Plenty Of Blocks v2.1.0        | Owls Cubed                           |      7,890 |
|   3   | [家具 2.0][m3]      | Furniture v2                   | Red Eagle Studios                    |      3,463 |
|   4   | [永恒洞穴][m4]      | Eternal Caves                  | Panascais                            |      3,451 |
|   5   | [野生动物工艺][m5]  | WildlifeCraft 1.2              | CompyCraft                           |      2,254 |
|   6   | [家具][m6]          | FURNITURE                      | XP GAMES                             |      2,101 |
|   7   | [列车][m7]          | Trains Add-On 1.1.11           | Podcrash                             |      1,955 |
|   8   | [写实工艺][m8]      | RealismCraft 2.2               | Spark Universe                       |      1,579 |
|   9   | [装饰工艺][m9]      | Decocraft                      | Razzleberries                        |      1,459 |
|  10   | [更好的基岩版][m10] | Better on Bedrock v1.2.2       | FoxyStar Studios                     |      1,216 |
|  11   | [文明][m11]         | Civilizations                  | Mythicus Studios                     |      1,169 |
|  12   | [华丽家具][m12]     | Fabulous Furniture             | A30x1                                |      1,082 |
|  13   | [武器与工具][m13]   | Weapons + Tools                | Mythicus Studios                     |      1,058 |
|  14   | [农业][m14]         | Farming                        | Podcrash                             |      1,039 |
|  15   | [动态光源][m15]     | DYNAMIC LIGHT                  | XP GAMES                             |        976 |
|  16   | [实用工具集][m16]   | Essentials                     | Unlinked                             |        954 |
|  17   | [高级机械][m17]     | Advanced Machines 4.1          | Wonder Studios                       |        951 |
|  18   | [村庄与城市][m18]   | Village Cities                 | Float Studios                        |        754 |
|  19   | [更好的结构][m19]   | Better Structures 2.1          | BLOCKLAB Studios                     |        667 |
|  20   | [龙][m20]           | DRAGONS Add-On 1.0.28          | Shapescape                           |        634 |
|  21   | [简易红石][m21]     | Easy Redstone                  | Overtales Studio                     |        530 |
|  22   | [毛茸茸变身][m22]   | Fur Craft 3.0                  | Float Studios                        |        525 |
|  23   | [经典载具][m23]     | Vanilla Vehicles               | Blockworks                           |        401 |
|  24   | [别致家具][m24]     | Another Furniture              | Starfish Studios                     |        387 |
|  25   | [庆典美食][m25]     | Celebration Food               | Overtales Studio                     |        321 |
|  26   | [房屋建造][m26]     | House Builder                  | Overtales Studio                     |        315 |
|  27   | [工具与玩具][m27]   | Tools & Toys                   | Soul Studios                         |        260 |
|  28   | [AI 玩家][m28]      | AI Players 1.1.1-rc.0          | Gamemode One                         |        228 |
|  29   | [作物与农场][m29]   | Crops & Farms                  | Some Game Studios                    |        131 |
|  30   | [呱呱][m30]         | Ribbits 1.0.4                  | Refresh Studios                      |        114 |
|  31   | [家具建造器][m31]   | Furniture Builder 3.0 / 1.0.21 | Lofi Girl                            |         90 |
|  32   | [更多村庄][m32]     | More Villages                  | Dodo Studios                         |         88 |
|  33   | [便携基地][m33]     | Portable Bases                 | Mana Labs                            |         24 |
|       | **合计**            | **33 个模组**                  |                                      | **52,819** |

### 收录说明

- 清单以实际玩法文本为主。主要涉及设置、视听选项、更新日志或零星名称的项目未计入统计，因此译文目录中的文件数多于清单中的模组数。
- 本次核对了 23 个市场原包，另有 10 个尚未核实。仅将已确认原包自带简体中文且译文经过修订的模组标为**修正精翻版**。
- 各模组独立计数，共用的翻译键会重复计入。清单内的 33 个模组合并去重后共有 **52,816** 个翻译键。
- **装饰工艺**目前仅覆盖部分内容。**更多方块**对应 v2.1.0，未收录 v2.1.1 新增的两条更新日志。

## 反馈与纠错

发现错译或漏译时，请[提交反馈](https://github.com/DPswxz/MC-Bedrock-Addons-zh_CN/issues/new)，附上模组名称、版本和游戏截图。如果知道对应的翻译键，也请一并写上。

[m1]: translated/villager_news.zh_CN.lang
[m2]: translated/plenty_of_blocks.zh_CN.lang
[m3]: translated/furniture_v2.zh_CN.lang
[m4]: translated/eternal_caves.zh_CN.lang
[m5]: translated/wildlifecraft.zh_CN.lang
[m6]: translated/furniture_addon.zh_CN.lang
[m7]: translated/trains.zh_CN.lang
[m8]: translated/realismcraft.zh_CN.lang
[m9]: translated/decocraft.zh_CN.lang
[m10]: translated/better_on_bedrock.zh_CN.lang
[m11]: translated/civilizations.zh_CN.lang
[m12]: translated/fabulous_furniture.zh_CN.lang
[m13]: translated/weapons_and_tools.zh_CN.lang
[m14]: translated/farming.zh_CN.lang
[m15]: translated/dynamic_light.zh_CN.lang
[m16]: translated/essentials.zh_CN.lang
[m17]: translated/advanced_machines.zh_CN.lang
[m18]: translated/village_cities.zh_CN.lang
[m19]: translated/better_structures.zh_CN.lang
[m20]: translated/dragons.zh_CN.lang
[m21]: translated/easy_redstone.zh_CN.lang
[m22]: translated/fur_craft.zh_CN.lang
[m23]: translated/vanilla_vehicles.zh_CN.lang
[m24]: translated/another_furniture.zh_CN.lang
[m25]: translated/celebration_food.zh_CN.lang
[m26]: translated/house_builder.zh_CN.lang
[m27]: translated/tools_and_toys.zh_CN.lang
[m28]: translated/ai_players.zh_CN.lang
[m29]: translated/crops_and_farms.zh_CN.lang
[m30]: translated/ribbits.zh_CN.lang
[m31]: translated/furniture_builder.zh_CN.lang
[m32]: translated/more_villages.zh_CN.lang
[m33]: translated/portable_bases.zh_CN.lang
