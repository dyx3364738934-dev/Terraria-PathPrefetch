# 脱敏核心算法伪代码骨架（Sanitized Algorithmic Pseudocode）

> 本文件仅展示 PathPrefetch 核心算法框架的抽象控制流与判定不变量，**不是可编译源码**，不包含任何底层钩子注入、内部状态快照实现或私有引擎细节。

---

## 1. 主循环编排（每逻辑帧零 GC 预算调度）

```text
function UpdateFrame(worldState, localPlayer, config, frameBudgetMs):
    if not config.Enabled or not RuntimeOverlayEnabled:
        ClearTransientBuffers()
        return

    timer = StartStopwatch()

    // 1) 构建结构化装配体（严格防跨 Boss 误合并）
    assemblies = GroupStructurallyLinkedBossAssemblies(worldState.NPCs)

    // 2) 每帧无条件执行 Tick-0 实活观测 + 近场搭便车推演（不受降频影响）
    for each assembly in assemblies:
        ObserveLiveKinematics(assembly)          // 45t 最低速桶 / 冲量边沿 / 减速尾 / 转向翻转过滤
        ObserveLiveBeams(assembly)               // Colliding 探测 + HasEverDamaged 单向锁
        if timer.ElapsedMs < frameBudgetMs * 0.65:
            beats = RunNearFieldShadowRollout(assembly, horizon = 55)
            MergePiggybackBeats(assembly, beats) // 仅精修近场，绝不截断远期已验证波次

    // 3) 每帧全图至多执行 1 次长视野 FSM 波次侦察（紧急中断优先，其余轮询）
    if timer.ElapsedMs < frameBudgetMs * 0.88:
        targetAssembly = PickOneAssemblyForLongScout(assemblies)
        if targetAssembly != null:
            RunMultiPassCommittedScout(targetAssembly, remainingBudget)

    // 4) 合成每个装配体的机制读条快照 + 共享血条配对合并（如双子）
    for each assembly in assemblies:
        UpdatePhaseTracker(assembly)
        snapshots.Add(SynthesizeActionBarSnapshot(assembly))
    MergeSharedBossBarSnapshots(snapshots)       // 保持已开攒主条的粘性，禁止双子互抢
```

---

## 2. 多轮确定性与反事实玩家扰动（Pass 1 / 2 / 3 + 装饰随机快筛）

```text
function RunMultiPassCommittedScout(assembly, budgetMs):
    // Pass 1: 主种子前推（记录每个节拍产生瞬间的离散状态指纹 OwnerStateSig）
    beats1, randTouched = RolloutInIsolatedSandbox(assembly, seed = seed1, horizon = H)

    // Pass 2: 若触发过 RNG，使用独立次种子验证意图确定性
    if randTouched:
        beats2 = RolloutInIsolatedSandbox(assembly, seed = seed2, horizon = H)
        exactTimingMatch = MatchDualSeedBeats(beats1, beats2)
        // 未在双种子中重现的分支直接标 IntentDeterministic = false
    else:
        exactTimingMatch = true
        MarkAllIntentDeterministic(beats1)

    // Pass 3: 双轴反事实玩家扰动（独立第 3 种子 + XY 位移偏移 + 反向/阻尼速度）
    // 检验：即使玩家反向躲避，这些招式是否依然在同一帧触发？
    if HasNearUnverifiedWindupCandidate(beats1) and HasBudget():
        perturbedPlayer = ApplyTwoAxisCounterfactualShift(localPlayer, assembly.Anchor)
        beats3 = RolloutInIsolatedSandbox(assembly, seed = seed3, player = perturbedPlayer, horizon = nearH)
        allTight = ComputePerturbationDrift(beats1, beats3)

        // 装饰随机快筛：Pass 1/2 时序完全一致 (dt == 0) 且 Pass 3 稳健 (drift <= 2t)
        // -> 说明 Main.rand 仅用于粒子/特效，跳过冗余多轮抽样以保全长视野预算
        if randTouched and not (exactTimingMatch and allTight):
            RunCompactExtraSeedFilter(assembly, beats1, remainingBudget)

    // 同招连续光束自动归并（避免将单个多轮光束技能误拆为 1/2）
    CoalesceContinuousBeams(beats1)
    return beats1
```

---

## 3. “开攒即必出招”承诺防火墙与不可抢占锁定

```text
function PassesWindupCommitmentFirewall(beat, liveActor, isAlreadyLocked):
    // 1) 纯位移（如瞬移）绝不开启攻击蓄力进度条
    if beat.Kind == BodyTeleport:
        return false

    // 2) 持续型攻击必须具备达标持续时长，过滤 0t 瞬态速度尖峰
    if IsSustainedKind(beat.Kind) and (beat.ActiveEnd - beat.ActiveStart) < MIN_BAR_TICKS:
        return false

    // 3) 已开攒中的节拍走延续保护，防止半路因微小抖动或新杂弹插队被掐断
    if isAlreadyLocked:
        return abs(beat.ActiveStart - lockedEndTick) <= MAX_LOCKED_DRIFT

    // 4) 全新开攒硬门槛：必须经过 Pass 3 反事实校验，绝不对未测项放行
    if beat.PerturbationTickDrift < 0 or beat.BackwardsJumpStreak > 0:
        return false

    rem = beat.ActiveStart - currentTick
    if rem <= StandardRevealWindow(beat.Kind):
        return beat.PerturbationTickDrift <= 4 and beat.InterScoutDrift <= 4

    // 5) 长前摇扩展窗（如 1.5s–2.5s 蓄力大招）：
    //    仅当 Boss 已身处非零离散蓄力态（OwnerStateSig 与活体一致）且反事实强稳健时放行
    if rem <= ExtendedRevealWindow(beat.Kind):
        return HasNonZeroDiscreteAiState(liveActor)
           and beat.OwnerStateSig == ComputeDiscreteAiStateSig(liveActor)
           and beat.PerturbationTickDrift <= 2
           and beat.InterScoutDrift <= 2

    return false
```

---

## 4. 光束生命周期单向锁（区分“蓄力 / 出伤 / 收尾淡出”）

```text
function ProbeLiveBeamState(proj, probeCache):
    // 弹幕槽位复用或类型变更时重置单向锁
    if not probeCache.Valid or probeCache.Type != proj.Type or proj.TimeLeft > probeCache.LastTimeLeft + 4:
        probeCache.Reset(proj)

    isDamagingNow = EvaluateCanDamage(proj)

    if isDamagingNow:
        probeCache.HasEverDamaged = true
        // 蓄力 -> 出伤翻转当帧立即失效旧缓存，精确重测剩余实伤时长
        if not probeCache.CachedLifecycleWasDamaging:
            probeCache.InvalidateLifecycleCache()
        remActive = MeasureRemainingDamagingTicks(proj)
        return (Stage = Active, Remaining = remActive)

    // 已经出过伤的光束再次 CanDamage == false 属于淡出收尾，绝不再误判为新蓄力！
    if probeCache.HasEverDamaged:
        return NotTrackable

    remArming = MeasureTicksUntilFirstDamage(proj)
    if remArming <= 0:
        return NotTrackable   // 永不出伤的纯装饰光束不建条
    return (Stage = Windup, Remaining = remArming)
```

---

## 5. 通用阶段器与 12 槽零 GC FSM 转移记忆

```text
function UpdatePhaseTracker(state, rootNpc, allInvulnerable, currentTick):
    hpRatio = rootNpc.Life / max(1, rootNpc.LifeMax)
    if not allInvulnerable and hpRatio < 0.99:
        state.EverFought = true

    // 防同血线双计门禁：两次阶段跃迁间必须同时满足冷却与显著掉血
    canAdvance = state.EverFought
             and state.CurrentPhase < MAX_PHASE
             and currentTick >= state.LastPhaseShiftTick + 90
             and hpRatio <= state.LastPhaseShiftHpRatio - 0.12

    if not canAdvance:
        return

    // 路径 A: 战中真实无敌转阶段（忽略开场出场动画）
    if allInvulnerable and hpRatio < 0.92 and state.InvulnShiftTicks >= 18:
        AdvancePhase(state, currentTick, hpRatio)
        return

    // 路径 B: 非无敌低血线进入全新离散状态域（无敌期间禁用，避免与路径 A 双计）
    if not AnyPrimaryInvulnerable() and EnteredUnseenStateSigAtLowHp(state, rootNpc, hpRatio):
        AdvancePhase(state, currentTick, hpRatio)

function ResolveTwoStepComboChain(state, currentMove, beatQueue):
    // 1) 优先从前向确定性队列按显示名去重提取 NextMove 与 SecondNextMove
    next1 = FindFirstDistinctMoveByName(beatQueue, after = currentMove.WaveEnd, exclude = currentMove.Name)
    next2 = FindFirstDistinctMoveByName(beatQueue, after = next1.WaveEnd, exclude = next1.Name)

    // 2) 若第 2 招超出前向视野，从当前阶段的 12 槽 FSM 转移记忆表补全（绝不覆盖前向真值）
    if next1 == null:
        next1 = LookupFsmMemory(state.CurrentPhase, from = currentMove.Name)
    if next1 != null and next2 == null:
        next2 = LookupFsmMemory(state.CurrentPhase, from = next1.Name)
    return (next1, next2)
```
