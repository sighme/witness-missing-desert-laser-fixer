# The Witness — Missing Desert Laser Save Fixer / 沙漠激光消失存档修复工具

[![Open Online Tool](https://img.shields.io/badge/Open_Online_Tool-在线使用修复工具-0e5e73?style=for-the-badge)](https://sighme.github.io/witness-missing-desert-laser-fixer/)

> **在线直达 / Open in Browser:** https://sighme.github.io/witness-missing-desert-laser-fixer/
>
> **纯本地离线运行 · 绝不上传存档 / 100% Local In-Browser · Never Uploads Your Save**
> 所有二进制解析、修补与校验均在你的浏览器内存中完成；也可直接下载本仓库的 [`index.html`](./index.html)（单文件零依赖），双击打开使用。

---

## 中文说明

### 适用 Bug 症状（支持 1～11 根任意进度）
无论沙漠是你开启的**第 1 根**还是**第 11 根**激光，只要满足以下条件即为本工具解决的 PC 版存档 Bug（存档版本 v18）：
1. 沙漠遗迹地下谜题已解开，沙漠激光塔已升起展开；
2. 沙漠激光塔**完全没有发出光束**（或小镇屋顶反光板已对准山顶，但山顶计数器少算了沙漠这一根、对应锁扣没有打开）。

### 两种存档状态的智能处理（绝不代转镜子）
- **情况 A · 小镇屋顶反光板已对准山顶**：自动修补沙漠双段光束与折射光球、向山顶计数器 `Gauge 0x0981` 补登记，并按官方 `progress_panel_door1..11` 精确顺序补开对应的那 1 个山顶锁扣（支持 1～11 根全进度）。
- **情况 B · 小镇屋顶反光板尚未对准山顶**：**不代转镜子、不动山顶计数器与任何锁扣**，仅补齐沙漠激光的 3 个安全 ID 实体（反射光束初始收在板面不穿帮）。**读档后沙漠光束会先打到小镇屋顶反光板并停在板面；去操作一下反光板旋转面板，后半段反射光束就会自动出现，转准山顶即可原生触发计数与开锁。**

> 若你的沙漠激光实体其实完好、只是尚未在小镇屋顶把反光板转准山顶，工具会自动识别并提示你直接去游戏内操作反光板，不会误改存档。

### 使用步骤（务必先备份）
1. **备份原存档**：先完整复制备份 `C:\Users\<你的用户名>\AppData\Roaming\The Witness`（地址栏直接输入 `%APPDATA%\The Witness`）。
2. **修复存档**：打开 [在线修复工具](https://sighme.github.io/witness-missing-desert-laser-fixer/)（或下载 [`index.html`](./index.html) 本地双击打开），拖入你对应时间的 `.witness_campaign` 文件，确认诊断命中 Bug 后点击 **生成并下载修复存档**。
3. **关闭 Steam 云同步并替换**：
   - 完全退出游戏；
   - Steam 库中右键 *The Witness* → 属性 → 通用 → **关闭 Steam 云同步**；
   - 用下载的新文件覆盖 `%APPDATA%\The Witness` 中**同名** `.witness_campaign` 文件（不要改文件名，保留配套同名 `.png`）。
4. **手动读档进游戏**：
   - 启动游戏，点 **读取游戏（Load a Game）** 手动选中对应时间槽位进入（**不要直接点“继续”**，避免加载其他自动存档）；
   - 若修复前尚未对准小镇反光板，请去小镇屋顶**操作一下反光板旋转面板**，后半段反射光束会自动出现，转准山顶即原生弹开对应锁扣；
   - 确认激光与锁扣正常后，在游戏内走几步触发一次新自动存档，退出游戏再重开 Steam 云同步（如提示云端冲突，选择 **上传本地文件**）。

### 技术原理简述
《The Witness》PC v18 `.witness_campaign` 存档为未压缩、无校验和的二进制流。触发该 Bug 时，沙漠激光塔 `0x12fc` 内部引用了越界静态段动态 ID（如 `0x22xxx`），导致 3 个动态光束/光球实体丢失。本工具仅做最小精确修补：
- 从 234 个经验证与官方静态世界数据 `save.entities` 零冲突的安全动态实体 ID（`0x1e461 ~ 0x1fbc9`）中挑选当前存档完全空闲的 4 个 ID（优先 `0x1e9cd ~ 0x1e9d0`）；
- 修正 `Laser 0x12fc` 引用并补入 `broken_laser`、`broken_laser_bounce`、`broken_laser_sphere` 三个自包含实体；
- 当小镇反光板 `0x09fa3` 已对准山顶时，更新 `Gauge 0x0981`，并按官方 `progress_panel_door1..11` 精确映射补开对应槽位锁扣的 `Door` 与 `obj_panels_End_top_LDoor_open` 动画完成态（早期 1～2 根激光存档尾部缺失动画记录时自动补齐）；
- 当小镇反光板尚未对准山顶时，不动 `0x09fa3`、不动山顶计数器与锁扣，将 `broken_laser_bounce` 初始终点收在镜面，玩家在游戏内一操作反光板面板即由引擎实时重算接管；
- 下载前强制执行从字节 `0 → EOF` 的完整重解析与 SHA-256 校验，任一校验失败均中止下载。

---

## English Guide

### What Bug Does This Fix? (Works at Any Progress: 1–11 Lasers)
This single-file offline tool repairs a known PC (save v18) bug in *The Witness* at **any progression point (whether Desert is your 1st or 11th laser)** when:
1. The Desert Ruins laser tower is raised and open;
2. **No Desert laser beam is visible** (or the Town rooftop reflector is already aimed at the Mountain, yet the Mountain counter skipped Desert and left its corresponding latch closed).

### Smart Two-Path Repair (Never Spoils the Town Reflector Puzzle)
- **Town reflector already aimed at the Mountain**: restores the 3 Desert entities with safe dynamic IDs, registers the bounced beam in `Gauge 0x0981`, and unlocks the exact missing latch using the official `progress_panel_door1..11` order from `save.entities`.
- **Town reflector NOT aimed at the Mountain yet**: **never rotates the reflector and never touches the Mountain Gauge or latches**—restores only the 3 safe-ID Desert entities (with the bounce beam anchored cleanly at the reflector surface). **After loading, the Desert beam stops at the Town rooftop reflector until you interact with its control panel—rotate it once for the bounced beam to appear, then aim it at the Mountain to unlock the latch natively.**

> If all 3 Desert entities are already intact and you simply haven't aimed the Town reflector yet, the tool detects that and tells you to operate the reflector in-game without modifying your save.

### How to Use Safely
1. **Back up** your entire `%APPDATA%\The Witness` folder first.
2. Open the [Online Tool](https://sighme.github.io/witness-missing-desert-laser-fixer/) (or download [`index.html`](./index.html) and open it locally offline), load your `.witness_campaign` save, and click **Repair & download save**.
3. Close *The Witness*, right-click the game in Steam → **Properties → General → disable Steam Cloud**, and replace the matching `.witness_campaign` file in `%APPDATA%\The Witness` (**keep the exact filename** and paired `.png`).
4. Launch the game and click **Load a Game** (select that exact timestamp slot rather than clicking **Continue**).
5. If your Town reflector wasn't aimed yet, go to the Town rooftop and **interact with the reflector control panel once** so the bounced beam appears, then aim it at the Mountain. Once confirmed, walk around to trigger a fresh autosave, exit, and re-enable Steam Cloud (choose **Upload local files** if prompted).

### Technical Transparency
All processing runs locally in your browser with zero external requests:
- Allocates 4 unused IDs from 234 dynamic entity IDs (`0x1e461–0x1fbc9`) verified to have zero collisions with official `save.entities`.
- Fixes dangling references on Desert Laser `0x12fc` and inserts the 3 missing self-contained entities (`broken_laser`, `broken_laser_bounce`, `broken_laser_sphere`).
- Uses the exact official `progress_panel_door1..11` entity mapping (`save.entities`) when unlocking a Mountain latch, supporting both in-place animation patching and appending missing animation entries for early-game saves.
- Runs a mandatory full `0 → EOF` binary re-parse and integrity check before starting the download; all other entities, solved panels, and environmental puzzles remain byte-for-byte unchanged.

## License
[MIT](./LICENSE)
