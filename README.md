# 路径预取 · Path Prefetch

面向 **tModLoader 1.4.4.9**（`.NET 8`）的**纯客户端（Client-side）只读 Boss 行为预演与机制读条模组**。

不依赖给单个 Boss 写白名单或硬编码固定公式，而是通过零副作用隔离前推演与通用有限状态机（FSM）分析，把原版及任意第三方模组 Boss 的未来轨迹、多段冲刺、弹幕路径、激光扫掠与完整出招节奏按 **1:1 真实碰撞箱尺度**投射到世界空间与血条上方。

> A pure client-side, read-only **tModLoader 1.4.4.9** mod that projects real-time Boss trajectories, exact 1:1 hitbox telegraphs, and a zero-hardcode Boss FSM mechanic cast bar (Phase + Stage + Complete Move + 2-Step Combo Chain) for both vanilla and third-party modded Bosses.

---

> [!IMPORTANT]
> **部分开源与安全声明（Open-Methodology Scope & Anti-Abuse Policy）**
> - 为防止底层无痕模拟与状态机推演代码被滥用、套壳魔改或二次开发为自动化外挂底座，本仓库**仅公开核心算法框架、工程设计思路、脱敏伪代码与官方 Release 二进制包**，不提供完整可编译源码。
> - 本模组严格限定为**纯客户端只读视觉预警（`side = Client`）**：零修改游戏世界与战斗逻辑状态、零替玩家自动操作按键、不新增物品或存档数据，随时可装卸不坏档，联机时服务端无需安装。

---

## 视觉效果一览（v0.7.8）

### 1. 通用 Boss 状态机机制读条与随机盲测实录
一眼读懂 **`[P1/P2/P3]` 阶段 + `蓄力 / 出招 / 转阶段` 中性状态 + 完整招式 + 2 步去重连招链**（覆盖原版、大熊星座及从未特化调教过的随机盲抽模组 Boss）：

![Universal Boss FSM Mechanic Cast Bar & Blind-Test Strip](docs/assets/fsm_movelist_and_blind.png)

### 2. 右键赛博朋克快捷设置浮窗 & 满算档位锁定
左键开关、长按 `0.8s` 拖动锁位、**右键一键弹出赛博快捷设置浮窗**（含 4 卡实时动画预设、三色圆点配色切换、**4 档预测类型筛选、0~120 帧可拖动滑条**、动作进度条位置/开关、常用 LED 开关与全交互点击音效；刷新频率与弹幕追踪池仍永久锁定满算最高档位）：

![Right-Click Cyberpunk Quick-Settings Popup](docs/assets/quick_settings_popup.png)

### 3. ModConfig 四卡预设与三色调色盘实时双向联动
拖动任意三色调色盘自动继承当前主题并切到「自定义」同帧预览生效；切换主题胶囊实时同步下方全部滑条与上方四张预设预览卡：

![ModConfig Live Two-Way Palette Sync](docs/assets/palette_sync.png)

---

## 安装方式（GitHub Release 直装）

1. 前往本仓库右侧 [**Releases**](https://github.com/dyx3364738934-dev/Terraria-PathPrefetch/releases) 页面，下载最新版 **`PathPrefetch.tmod`**（当前推荐：`v0.7.8`）。
2. 将 `PathPrefetch.tmod` 放入本机 tModLoader 模组目录：
   - **Windows**：`文档\My Games\Terraria\tModLoader\Mods\`
   - **Linux**：`~/.local/share/Terraria/tModLoader/Mods/`
   - **macOS**：`~/Library/Application Support/Terraria/tModLoader/Mods/`
3. 启动 tModLoader，在 **模组管理（Manage Mods）** 中启用 **路径预取 · Path Prefetch** 并重新加载。

> [!NOTE]
> **Windows 手动下载安全提示（`was downloaded from the internet...`）说明**
> 从 GitHub Releases 浏览器直接下载的 `.tmod` 文件会被 Windows 自动打上互联网来源标记（MOTW / `Zone.Identifier`）。首次启动 tModLoader 时，如果出现蓝底提示 *"was downloaded from the internet... This mod can be trusted from the mods menu"* 并暂时禁用本模组，**属于 tModLoader 对非创意工坊直下文件的正常安全校验，并非报错或病毒**。
> 任选以下一种方式即可启用：
> 1. **游戏内信任（最简单）**：进入 tModLoader **模组管理（Manage Mods）**，找到 `PathPrefetch`，点击信任按钮（**Trust**）后启用并重新加载。
> 2. **系统解除锁定**：在资源管理器中右键 `PathPrefetch.tmod` -> **属性（Properties）** -> 勾选底部 **解除锁定（Unblock）** -> 点击确定，再启动游戏。

---

## 核心特性（v0.7.8）

- **100% 零 Boss / 弹幕 ID 硬编码泛化架构**：不维护任何原版或模组 Boss 白名单；通过通用隔离推演、双种子确定性校验、双轴反事实玩家扰动、通用光束碰撞几何探测与离散状态签名自动适配原版与第三方大型模组（灾厄 Calamity、瑟银 Thorium、归途 Continent of Journey 等）。
- **可调预测视野（0~120 帧，默认最大）与 4 档预测类型过滤（v0.7.8 新增）**：
  - **预测帧数 (`0~120` 帧 / `0~2.0s`，默认满视野 `120` 帧)**：支持在 `ModConfig` 或右键赛博快捷设置浮窗中直接拖动滑条或步进微调；`0` 帧时零开销关闭全部未来路径前瞻，`1~120` 帧严格按设定帧数截断 Boss、衍生体、实时弹幕、未来弹幕与预警区。
  - **4 档预测类型**：`全部`（默认）、`仅Boss`（仅预测 Boss 与部位，跳过全部弹幕与光束）、`仅弹幕`（仅预测弹幕与扫射激光，隐藏 Boss 本体轨）、`仅高伤`（自动按泰拉瑞亚普通 `2x` / 专家 `4x` / 大师 `6x` 弹幕实伤倍率与玩家最大生命百分比 `HighDamageThresholdPercent` 跨全流程自适应过滤低伤杂弹）。
- **双层泛化自定义特效静默与网络零泄漏（v0.7.7 新增）**：
  - 推演窗口内除拦截原版 `Dust` / `Gore` / `ParticleOrchestrator` / 光照 / 音效 / 震屏外，自动以无头服务端语义静默所有遵守 tModLoader 联机规范的第三方自定义粒子池、滤镜与震屏，并同步封锁全部原版与模组网络发包/回环路径；**不写任何单个模组粒子白名单**，同时保证异常安全无条件还原客户端状态。
  - 为绕过服务端判断的自建粒子池与自定义特效提供标准零 GC `Mod.Call` 委托接口，一行代码即可在总入口防提前触发。
- **通用 Boss 状态机机制读条**：
  - 原生贴合 Boss 血条上方（支持切换玩家脚下或关闭），采用 1:1 程序化 9-Slice 赛博朋克切角视觉体系。
  - 左侧展示算法识别的阶段徽标（`P1 / P2 / P3+`）与中性状态标签（`蓄力 / 出招 / 转阶段`，无瞎猜动词）。
  - 同一招式内重叠/紧接的多轮光束自动归并为 1 整段完整技能；已锁定状态的 1.5s–2.5s 长起手式从首帧完整蓄力；支持实时前推 + 12 槽零 GC FSM 转移记忆输出 2 步去重连招链。
- **“开攒即必出招”承诺门控**：
  - 彻底废除半截闪烁条、近似漂移条、纯瞬移假前摇条与乱跳分母。
  - 在覆盖 **42 路实测场景**（32 路原版与多模组混战 + 大熊星座 P1/P2 + 从 57 Boss 候选池随机盲抽 8 个未见模组 Boss）的对抗回放中，实现非法中途哑火 `0/42`、中途插队 `0/42`、波次分母跳变 `0/42`、实招兑现率 `119/119 (100.0%)`、状态零篡改一致性 `43/43`。
- **满算性能永久锁定与低开销**：
  - 移除繁琐的性能/密度多档变量，永久锁定满算最高档位（每帧刷新、`96` 弹幕追踪池）。
  - 在双模组极限混战（`Thorium + Continent of Journey` 300 帧压测）下，单帧均值仅 **`3.91ms`**（P95 **`4.22ms`**，`0/300` 帧超 `16.6ms`，零托管堆 GC）。
- **无快捷键赛博交互**：
  - 悬浮总开关按钮：左键开关叠加层、长按 `0.8s` 拖动并松手锁位、**右键弹出赛博快捷设置浮窗**（全控件配清脆点击音效、修改即时生效并持久化、四角屏幕自动避边）。
  - 完整 ModConfig 设置页支持 4 张实时动画预设卡与三色调色盘实时双向联动。

---

## 核心算法与方法论文档

本仓库重点公开架构设计与通用方法论，供模组开发者与游戏 AI / 机制可视化研究者交流参考：

| 文档 | 内容摘要 |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | 三层解耦总体架构、数据流图、只读隔离边界与渲染管线设计 |
| [docs/METHODOLOGY.md](docs/METHODOLOGY.md) | 零硬编码泛化、承诺门控、装饰随机快筛、光束单向锁、性能优化与随机盲测方法论 |
| [docs/PSEUDOCODE_FRAMEWORK.md](docs/PSEUDOCODE_FRAMEWORK.md) | 脱敏核心管线、反事实微扰校验、FSM 状态转移记忆与光束生命周期伪代码骨架 |

---

## 联机与第三方模组兼容性

- **多人联机**：纯客户端生效，服务端无需安装。确定性弹幕、激光与同步 `ai[0..3]` 招式表现稳定；对强依赖服务端私有 `localAI[]` 或未同步随机数的招式会自动降噪隐藏，绝不画误导条。
- **第三方大型模组**：零 `ILHook`、零存档侵入；推演作用域内自动屏蔽遵循联机规范的第三方自定义粒子与网络发包；若个别模组 Boss 在 `AI()` 内访问未保护的私有静态全局状态触发异常，单类实体连续报错 3 次后会自动安全隔离，保障主循环稳定。

---

## 模组开发者接入：`Mod.Call` 推演状态查询（v0.7.7 新增）

如果你的模组使用**绕过原版 `Dust` 且未判断 `Main.dedServ` / `NetmodeID.Server` 的自定义粒子池、自定义拖尾或屏幕特效**，可以在粒子/特效总入口接入 `PathPrefetch` 的 `Mod.Call` 状态查询，彻底避免影子预演提前生成视觉特效：

| `Mod.Call` 命令（大小写不敏感） | 返回类型 | 说明 |
|---|---|---|
| `"IsSimulating"` | `bool` | 当前主线程是否正处于任意影子预演中（NPC/Boss、弹幕或激光探测） |
| `"IsSimulatingNpc"` | `bool` | 当前是否正在提前推演 NPC / Boss |
| `"IsSimulatingProjectile"` | `bool` | 当前是否正在提前推演弹幕 / 光束 |
| `"GetIsSimulatingDelegate"` | `Func<bool>` | **推荐**：返回静态缓存的零 GC 查询委托（别名 `"GetSimulatingDelegate"`） |
| `"GetIsSimulatingNpcDelegate"` | `Func<bool>` | 返回静态缓存的 NPC 推演查询委托（零装箱、零堆分配） |
| `"GetIsSimulatingProjectileDelegate"` | `Func<bool>` | 返回静态缓存的弹幕推演查询委托（零装箱、零堆分配） |

### 推荐接入示例（5 行，零强依赖、零 GC 开销）

在 `ModSystem` 中缓存一次委托，切勿在高频粒子生成函数里每帧反复 `mod.Call(...)` 造成装箱：

```csharp
public sealed class MyParticleSystem : ModSystem
{
    private static Func<bool> _isPathPrefetchSimulating;

    public override void PostSetupContent()
    {
        if (ModLoader.TryGetMod("PathPrefetch", out Mod pp)
            && pp.Call("GetIsSimulatingDelegate") is Func<bool> getter)
            _isPathPrefetchSimulating = getter;
    }

    public override void Unload() => _isPathPrefetchSimulating = null; // 热重载时务必置空释放引用

    public static void SpawnCustomParticle(/* ... */)
    {
        if (_isPathPrefetchSimulating?.Invoke() == true)
            return;

        // 正常入池逻辑...
    }
}
```

---

## 开源范围与许可协议（License）

本项目采用**文档方法论共享 + 二进制与私有源码保留权利**的双层许可（详见 [LICENSE](LICENSE)）：

- **`README.md` 与 `docs/`（算法框架、架构图、方法论文档与脱敏伪代码）**：遵循 **CC BY-NC-SA 4.0**（署名-非商业性使用-相同方式共享），欢迎学习交流与非商引用。
- **编译产物 `PathPrefetch.tmod`、私有完整源码与美术资源**：**All Rights Reserved（保留所有权利）**。允许个人免费下载游玩，禁止未经授权的商业分发、拆包套壳或用于制作任何自动化脚本/外挂工具。
