# Humble Key Manager

> **请升级到 v0.4.1。** v0.4.0 读取新版 Humble 游戏库时可能返回 HTTP 403，v0.4.1 已修复。v0.3.1 及更早版本已不兼容新版官网。升级时保留本地数据目录。

## Changelog

### 未发布

- 修复增量扫描和完整刷新因分页重复而中止的问题。Humble 有时会在不同页返回同一个库存 ID，v0.4.1 只要发现两份数据有差异就会停止整次扫描，连其他游戏也无法更新。
- 现在会自动合并完全重复或仅展示信息不同的记录。如果 Key、领取状态等库存信息有冲突，程序会跳过该条目、保留它的旧记录，继续更新其他游戏，并在扫描结束后提示冲突数量。
- 脱敏日志新增首次出现和重复出现的页码、游戏或礼包名称，以及有变化的字段名。遇到问题时请附上「导出脱敏日志」生成的文件，方便排查。日志只记录变化的字段名，不记录 Key 内容。

### 0.4.1

- 修复新版 Humble 游戏库读取时出现的 HTTP 403。完整刷新沿官网分页读取全部库存。
- 增量扫描累计遇到 5 条不同的已有记录后，处理完当前页即停止，并保存本次扫到的新条目和状态变化。

### 0.4.0

- 适配 Humble 新登录页面和新版游戏库，登录后继续保存本地会话。
- 扫描改用新版库的分页查询；官网迁移期间保留旧库存，已有 Key、标签和激活记录继续可用。
- 适配新版独立 Steam Key 刮取；新版分组也可以在界面选择游戏和平台，校验剩余额度、预览确认后领取。
- 分组领取前和逐项执行前都会核对官网，额度或选择状态变化时停止；需关联账号或直接兑换到平台账号的选项暂请在官网完成。

- 精简 Steam 状态下拉菜单：常用筛选直接显示，具体激活来源和异常状态放进「其他」二级菜单。

### 0.3.1

- 批量激活、刮取结束后弹窗提示，区分完成、失败和提前停止。
- 激活预览默认跳过 Steam 库已拥有的游戏，也可以勾选一并尝试。返回「重复产品代码」会标记已激活，只返回「已拥有」则保留 Key 使用状态未知。
- 系统激活成功和手动标记共用「已激活」标签，可以统一查看或排除；Steam 库拥有状态单独显示。
- 升级后可按本地历史记录补齐激活标签，先预览，再确认更新库存状态。

### 0.3.0

- **重点：Steam 国区史低查询**，填自己的 ITAD API Key 就能用；勾选游戏时也能看到史低合计。
- 刮取报错会记下包名、游戏名和处理阶段，方便知道卡在哪。并行刮取的日志也不会串到别的游戏。
- 修复部分 Key 返回格式导致的报错；无法识别的订单会跳过，保留之前的库存记录。
- 缺货记录不再因为官网没返回 Key 条目就从列表里消失，补货拿到 Key 后恢复正常显示。
- 切换 tab 或分类会清空勾选，避免把上一类的游戏一起操作；调整状态、地区和标签筛选时保留勾选。
- 加了脱敏日志导出，如果使用中遇到问题请附上日志文件
- README 换成了按使用场景介绍，并更新了演示截图。

---

攒了好多年的 Humble Bundle，买的时候很积极，兑换的时候一直犯懒。
等想起来，已经分不清哪些没领、哪些自己有了、哪些甚至过期了。
所以做了这个本地可视化工具，想把积压的 Key 一次整理明白。

目前只支持 Humble Bundle，暂不支持别的站的慈善包。

[下载 Windows 运行包](https://github.com/haobo724/humble-key-manager/releases/latest) · [使用指南](https://github.com/haobo724/humble-key-manager/wiki/Usage) · [从源码运行](https://github.com/haobo724/humble-key-manager/wiki/Development)

![账户整理、兑换期限和中国激活限制](assets/screenshots/overview.jpg)

*截图使用演示账户和数据；游戏、价格及领取情况仅用于展示，不含真实 Key 或 API 凭证。*

## 自动刮取，不错过每一个 Key

- 扫描整个账户，分开看已刮取、未刮取和月包待领取的游戏，按需要批量刮取。
- 看进度和结果总结，中途停止也会保留已取得的 Key。
- 筛出已过期、快到期和未标注期限的项目，按期限排序，先救最着急的。
- 暂时缺货的 Key 单独放一类，批量操作会跳过，补货后再试。

## 把漏领的历史月包翻出来

新版分组可以在界面里选游戏、选平台，显示剩余额度，预览确认后再领取。
旧版有限额的 Choice 也按额度选择；领取前和逐项执行前会再次核对，额度有变化就停止。
需要关联平台账号的项目，界面会提示去官网处理。
不用为了找几款漏领的游戏，一个月一个月翻官网。

![无限额月份与旧版 Choice 逐月勾选](assets/screenshots/months.jpg)

## 先看自己有没有，再决定激活哪些

- 登录 Steam、同步游戏库，按 AppID 对照哪些已经有了；匹配不到的显示「无法核对」。
- 读取 Humble 订单的地区限制，筛选中国可激活、不可激活、未标注锁区和未知。
- 勾选 Steam Key，预览目标账号和清单，确认后批量激活。默认跳过库里已拥有的游戏，可在预览中勾选一并尝试。

**库里有这个游戏，不代表手里这枚 Key 已经被激活。** 地区判断也只依据这份订单的信息，没有信息就保持未知。
批量激活我自己还没试过，不过 Codex 给的单元测试是过了。![表情](https://keylol.com/static/image/smiley/steamcn_1/kbc74.gif)

## 想出 Key，先整理一份清单

- 配置自己的 ITAD API Key，查询 **Steam 国区人民币史低**，连同日期保存在本地。
- 勾选几款游戏，直接看史低合计；没有价格的项目注明数量，不计入总价。
- 将当前筛选结果导出 CSV，方便给别人挑。隐藏 Key 时，CSV 也不带 Key 内容。

史低是参考价格，不是二手 Key 成交价。没有国区记录的游戏不会拿其他地区价格补上。

![API 配置、Steam 国区史低和所选游戏合计](assets/screenshots/prices.jpg)

## 卖了、送了、留给朋友的，自己记一笔

单条或多条记录都能打标签：已卖出、已赠送、已激活，或者自己起个名字。
之后按标签筛选；出售、赠送和已激活的记录会排除批量激活。
手动标记、系统激活成功和 Steam 明确返回 Key 已使用，都可用「已激活」标签统一筛选；它不代表当前 Steam 库已拥有游戏。标签按 HB 账户保存，重扫后还在。

![预设标签、自定义备注与排除批量激活](assets/screenshots/tags.jpg)

## 双击运行，下次接着整理

去 [Release](https://github.com/haobo724/humble-key-manager/releases/latest) 下载 Windows 运行包：

| 版本 | 大小 | 适合谁 |
| --- | --- | --- |
| Edge 轻量版（`-edge.zip`） | 约 48 MB | 已安装 Microsoft Edge，推荐这个 |
| 完整版（`windows-x64.zip`） | 约 360 MB | 需要附带 Chromium 浏览器 |

完整解压，保留 `_internal` 文件夹，双击 `HumbleKeyManager.exe`，浏览器就会打开界面。
无需安装 Python 或 uv；运行期间保留控制台窗口，关闭它即可退出。

扫描记录、已刮取的 Key、标签和操作结果都保存在本地，下次打开直接读取。
源码版默认保存在项目的 `.humble-bundle-keys/web`；Windows 运行包保存在 `%LOCALAPPDATA%\HumbleKeyManager\data`。
重新扫描更新官网状态，会话过期时再登录；升级运行包时保留原数据目录即可。
ITAD API 凭证也只保存在本地，不会上传 GitHub。

## 详细说明

具体步骤和开发说明放在 [Wiki](https://github.com/haobo724/humble-key-manager/wiki)：

- [扫描、月包、筛选和 Steam 激活](https://github.com/haobo724/humble-key-manager/wiki/Usage)
- [数据保存、备份和迁移](https://github.com/haobo724/humble-key-manager/wiki/Data-and-Privacy)
- [从源码运行与打包](https://github.com/haobo724/humble-key-manager/wiki/Development)

## 来源

基于 [gfargo/humble-bundle-keys](https://github.com/gfargo/humble-bundle-keys) 二次开发，
原作者 **Griffen Fargo**，保留 [MIT 许可证](LICENSE)。
上游基准提交：`4a6d1c4c3c74c63a22129213653f392f948b39e4`。
本项目独立发布，与 Humble Bundle、Valve / Steam、Epic Games 无官方合作关系。
地区字段的识别参考 [umaim/Humble-Key-Restriction](https://github.com/umaim/Humble-Key-Restriction)，
原作者 Cloud，MIT 许可；地区数据直接来自 Humble 订单，不上传 Key 给第三方。
