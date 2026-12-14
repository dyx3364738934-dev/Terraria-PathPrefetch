# 核心算法框架（Core Architecture）

本文档阐述 **PathPrefetch** 的核心三层解耦架构、数据契约边界与只读安全不变量。所有机制均不依赖任何原版或模组 Boss / 弹幕 ID 白名单。

---

## 1. 总体三层解耦管线

```mermaid
flowchart TD
    A["实世游戏帧 Tick-0<br/>(NPC / Projectile / Player 只读快照)"] --> B["Layer 1: 实活观测与归属层"]
    B --> B1["实时运动学观测<br/>(45t 最低速桶 / 冲量边沿 / 减速尾)"]
    B --> B2["多跳伤害溯源与装配体分组<br/>(realLife / 父子链 / 跨 Boss 防误并)"]
    B --> B3["通用光束实时探测<br/>(Colliding 采样 + HasEverDamaged 单向锁)"]

    B1 & B2 & B3 --> C["Layer 2: 预算门控多轮隔离推演层"]
    C --> C1["Pass 1: 主种子行为前推<br/>(提取未来位移 / 招式 / 弹幕 / 离散状态签名)"]
    C1 --> C2["Pass 2: 独立次种子双种子校验<br/>(判定确定性 + 装饰粒子伪随机快筛)"]
    C2 --> C3["Pass 3: 双轴反事实玩家扰动<br/>(XY 位移 + 反向速度，检验是否状态机必出)"]
    C1 --> C4["固定弹幕一次烘焙 + 追踪弹幕运行时降噪"]

    C1 & C2 & C3 --> D["Layer 3: 通用 Boss FSM 机制读条与渲染层"]
    D --> D1["承诺门控与时间线合成<br/>(开攒即必出 / 不可抢占锁 / 同招光束归并)"]
    D1 --> D2["通用阶段器与 12 槽 FSM 记忆<br/>(P1/P2/P3 + 去重 2 步连招链)"]
    D2 --> D3["世界空间批渲染 + 血条锚定赛博 UI<br/>(1:1 真实碰撞箱 / 9-Slice 统一视觉 / 右键快捷浮窗)"]
```

---

## 2. 三层职责与边界契约

### Layer 1：实活观测层（Tick-0 Ground Truth）
- **实活最高优先权**：正在发生的攻击（实伤光束、实测冲刺、实测下砸）永远优先于历史预测结果，消除“Boss 已刹车但条还在读”的延迟错觉。
- **反蠕虫稳态巡航过滤**：维护 45 帧滑动最低速窗口，区分“一直高速巡航的蠕虫/盘旋怪”与“真正从低速起冲的冲刺攻击”，避免蠕虫类 Boss 误报冲刺。
- **多跳伤害溯源**：追踪 Boss 派生的子 NPC 与挂载弹幕归属；在多 Boss 同场时执行严格跨模组与跨装配体边界隔离，杜绝 A Boss 的弹幕或光束串台到 B Boss。
- **通用光束探测**：通过通用碰撞采样与单向生命周期锁（`HasEverDamaged`）实时区分“未出伤蓄力中”、“实伤生效中”与“收尾淡出期”。

### Layer 2：预算门控多轮隔离推演层
- **双层零副作用只读隔离不变量**：
  - **底层自动静默**：推演作用域内除拦截原版特效、实体生成、音频、光照、震屏、随机数游标及全部原版/模组网络发包与回环路径外，同时以无头服务端语义运行，自动跳过遵循 tModLoader 联机规范的第三方自定义粒子池与客户端视觉副作用（退出作用域的 `finally` 路径无条件无损还原）。
  - **跨模组零 GC 协定**：通过标准 `Mod.Call` 暴露 `IsSimulating` / `IsSimulatingNpc` / `IsSimulatingProjectile` 及静态缓存的 `Func<bool>` 委托，供未判断服务端标志的自定义粒子池在总入口实现零装箱、零 GC 一行防重入。
  - **故障熔断**：任何实体在隔离推演内连续异常 3 次即触发单类隔离降级，保护主循环稳定。
- **搭便车零额外算力提取**：将近场轨迹推演与原子节拍提取合并在同一趟步进循环中完成；远期连招与长起手式由每帧至多 1 次的 Round-Robin 长视野侦察在统一帧预算内按需补全。
- **三阶段验证漏斗**：
  1. **Pass 1（主演）**：按当前状态推进未来多帧，捕捉体术冲刺、下砸、瞬移、弹幕流、光束与召唤，并在状态切换边界记录离散状态签名 `OwnerStateSig`。
  2. **Pass 2（双种子）**：使用独立随机种子复跑，筛掉随机选招分支；若 Pass 1 与 Pass 2 全时间线 `dt == 0` 完全重合，则判定 `Main.rand` 仅用于纯视觉粒子/特效，跳过冗余多轮抽样以保全视野深度。
  3. **Pass 3（反事实玩家扰动）**：在独立随机种子下，对代理玩家施加双轴位移偏移与反向速度扰动，仅放行“即使玩家反向走位依然按同一帧数必定触发”的已提交（Committed）招式。

### Layer 3：通用 Boss FSM 机制读条与程序化赛博 UI
- **数据流单向解耦**：逻辑层每帧仅向渲染层输出零 GC 值类型快照（包含内联成员槽位、阶段号、主招式、验证后的恒定分母进度、波次计数、2 步去重连招与至多 1 个次要部位/双子槽位）。
- **只读血条几何锚定**：通过纯记录型钩子捕获原版/模组血条的实际绘制中心与非对称顶边（钩子内零绘制），再由统一 UI 层一次性完成贴合渲染，天然兼容自定义血条样式、多血条堆叠与高刷/暂停帧。
- **全界面 9-Slice 程序化视觉统一**：悬浮按钮、右键快捷设置浮窗、主/副机制读条、无条状态胶囊与 ModConfig 实时 4 卡预览共享同一套无拉伸 45° 切角、1:1 CRT 扫描线与发光 LED 渲染原语，零外部贴图依赖。

---

## 3. 核心数据契约模型（抽象视角）

```text
AtomicActionBeat (零 GC 值类型节拍)
├── 归属与类型 : OwnerNpcIndex, OwnerNpcType, BeatKind, EntityType
├── 离散状态   : OwnerStateSig (屏蔽计时器与转向标志后的离散状态指纹)
├── 时间边界   : WindupStartOffset, ActiveStartOffset, ActiveEndOffset
├── 诚实度标记 : IsActiveNow, IsActiveEndVerified, IntentDeterministic, PerturbationTickDrift
└── 空间几何   : Origin, Direction, BeamLength, BeamWidth

BossActionBarSnapshot (零 GC 值类型渲染快照)
├── 装配体标识 : RootBossIndex, InlineMembers[12], BossPhase (P1/P2/P3+)
├── 主招式状态 : Stage (Windup / Active / PhaseShift), ActionName, ShowProgressBar
├── 锁定进度   : PhaseElapsedTicks, PhaseTotalTicks, RemainingTicks (严格满足 El + Rem == Tot)
├── 波次与连招 : WaveIndex / WaveTotal (锁定或开放式 #k), NextMoveName, SecondNextMoveName
└── 次要副槽   : SecondaryPartTag, SecondaryActionName, SecondaryStage, SecondaryProgress
```

---

## 4. 安全与只读约束

1. **绝不修改游戏玩法状态**：所有推演、探测与 UI 均在只读/快照还原语义下执行，无头位级一致性审计要求推演开启与关闭时所有实世实体坐标、速度、AI 数组、生命值与随机状态 100% 一致。
2. **绝不接管玩家输入**：除鼠标悬停在悬浮按钮或已打开的快捷设置浮窗上时执行标准 UI 隔离外，不拦截或合成任何玩家移动/攻击输入。
3. **无外部依赖与无硬编码**：核心预测、光束探测、阶段识别与命名解析完全基于 tModLoader 公开行为与本地化接口，不绑定任何特定第三方模组程序集。
