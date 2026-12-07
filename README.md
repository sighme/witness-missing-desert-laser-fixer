# The Witness — Missing Desert Laser Save Fixer / 沙漠激光消失存档修复工具

[![Open Online Tool](https://img.shields.io/badge/Open_Online_Tool-在线使用修复工具-0e5e73?style=for-the-badge)](https://sighme.github.io/witness-missing-desert-laser-fixer/)

> **在线直达 / Open in Browser:** https://sighme.github.io/witness-missing-desert-laser-fixer/
>
> **纯本地离线运行 · 绝不上传存档 / 100% Local In-Browser · Never Uploads Your Save**
> 所有二进制解析、修补与校验均在你的浏览器内存中完成；也可直接下载本仓库的 [`index.html`](./index.html)（单文件零依赖），断网双击打开使用。

---

## 中文说明

### 适用 Bug 症状（修复前先核对）
同时满足以下条件即为本工具解决的 PC 版存档 Bug（存档版本 v18）：
1. 沙漠遗迹地下谜题已解开，沙漠激光塔已升起展开；
2. 中央湖 **11 盏灯笼全亮**（全岛总共 11 根激光，不是 12 根）；
3. 沙漠激光塔**没有发出光束**（小镇屋顶反射镜也收不到光，或者调准了镜子依然无光）；
4. 山顶盒子顶面 7 个锁扣已开，但**底面 4 个锁扣永远差 1 个打不开**（计数器卡在 `10/11`）。

> 若沙漠主光束其实能看到、只是小镇屋顶反射镜尚未转向山顶，本工具会自动识别并提示你回游戏转镜子，不会误改存档。

### 使用步骤（务必先备份）
1. **备份原存档**：先完整复制备份 `C:\Users\<你的用户名>\AppData\Roaming\The Witness`（地址栏直接输入 `%APPDATA%\The Witness`）。
2. **修复存档**：打开 [在线修复工具](https://sighme.github.io/witness-missing-desert-laser-fixer/)（或下载 [`index.html`](./index.html) 本地双击打开），拖入你对应时间的 `.witness_campaign` 文件，确认诊断命中 Bug 后点击 **生成并下载修复存档**。
3. **关闭 Steam 云同步并替换**：
   - 完全退出游戏；
   - Steam 库中右键 *The Witness* → 属性 → 通用 → **关闭 Steam 云同步**；
   - 用下载的新文件覆盖 `%APPDATA%\The Witness` 中**同名** `.witness_campaign` 文件（不要改文件名，保留配套同名 `.png`）。
4. **手动读档进游戏**：
   - 启动游戏，点 **读取游戏（Load a Game）** 手动选中对应时间槽位进入（**不要直接点“继续”**，避免加载其他自动存档）；
   - 确认沙漠两段激光打向山顶、山顶盒底 4 个锁扣全部弹开后，在游戏内走几步触发一次新自动存档；
   - 退出游戏，重新开启 Steam 云同步（如提示云端冲突，选择 **上传本地文件**）。

### 技术原理简述
《The Witness》PC v18 `.witness_campaign` 存档为未压缩、无校验和的二进制流。触发该 Bug 时，沙漠激光塔实体 `0x12fc` 内部引用了越界静态段动态 ID（如 `0x22xxx`），导致 3 个动态光束/光球实体丢失、山顶计数器 `Gauge 0x0981` 卡在 `10/11` 且第 11 个盒底锁扣未触发开启边沿。本工具仅做最小精确修补：
- 从 234 个经游戏引擎验证的安全动态实体 ID（`0x1e461 ~ 0x1fbc9`，避开静态世界实体段）中挑选当前存档完全空闲的 4 个 ID（优先 `0x1e9cd ~ 0x1e9d0`）；
- 修正 `Laser 0x12fc` 引用并补入 `broken_laser`、`broken_laser_bounce`、`broken_laser_sphere` 三个自包含实体；
- 向山顶计数器 `Gauge 0x0981` 补登记反射光束并更新数组对应位；
- 自动定位山顶盒子 11 个锁扣（`obj_panels_End_top_LDoor_open`）中未开启的锁扣（通常为 `0x289dd`），补齐其 `Door` 开启态及动画完成态；
- 下载前强制执行从字节 `0 → EOF` 的完整重解析与 SHA-256 校验，任一校验失败均会中止下载。

---

## English Guide

### What Bug Does This Fix?
This single-file offline tool repairs a known PC (save v18) bug in *The Witness* where:
1. The Desert Ruins laser tower is raised and opened;
2. All **11 lanterns** in the central lake are lit (there are 11 lasers total, not 12);
3. **No Desert laser beam is visible** even though the tower is active;
4. On the Mountain summit box, 1 underside latch stays shut because the Mountain counter is stuck at `10/11`.

> If your primary Desert beam is actually intact and you simply haven't rotated the Town rooftop reflector toward the Mountain yet, the tool detects that automatically and tells you to aim the mirror in-game instead of editing your save.

### How to Use Safely
1. **Back up** your entire `%APPDATA%\The Witness` folder first.
2. Open the [Online Tool](https://sighme.github.io/witness-missing-desert-laser-fixer/) (or download [`index.html`](./index.html) and open it locally offline), load your `.witness_campaign` save, inspect the live diagnostic schematic, and click **Repair & download save**.
3. Close *The Witness*, right-click the game in Steam → **Properties → General → disable Steam Cloud**, and replace the matching `.witness_campaign` file in `%APPDATA%\The Witness` (**keep the exact filename** and paired `.png`).
4. Launch the game and click **Load a Game** (select that exact timestamp slot rather than clicking **Continue**).
5. Once you confirm the Desert beams and the underside box latch are unlocked, walk around to trigger a fresh autosave, exit, and re-enable Steam Cloud (choose **Upload local files** if prompted).

### Technical Transparency
All processing runs locally in your browser with zero external requests:
- Allocates 4 unused IDs from a pool of 234 engine-verified dynamic entity IDs (`0x1e461–0x1fbc9`), avoiding static world entity ranges such as `0x22xxx`.
- Fixes dangling beam references on Desert Laser `0x12fc` and inserts the 3 missing self-contained entities (`broken_laser`, `broken_laser_bounce`, `broken_laser_sphere`).
- Registers the bounced beam in Mountain `Gauge 0x0981` and unlocks the missing Mountain box latch (`obj_panels_End_top_LDoor_open`, typically `0x289dd`) in both `Door` state and animation state.
- Runs a mandatory full `0 → EOF` binary re-parse and integrity check before starting the download; all other entities, solved panels, and environmental puzzles remain byte-for-byte unchanged.

## License
[MIT](./LICENSE)
