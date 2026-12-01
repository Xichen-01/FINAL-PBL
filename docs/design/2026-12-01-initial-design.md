# Echoes of the Lost — 初始游戏设计

- 日期：2026-12-01
- 状态：历史草案（整理自初始设计交流，并非逐字聊天记录）
- 类型：2D Top-down Grid Puzzle
- 目标：适合小组协作、可运行、可解释的 C++ 课程游戏。

## 1. 核心循环

玩家从起点出发，在有限步数内尝试解谜。每次方向输入推进一个回合，所有 Echo 同步执行自己的下一条历史指令。踩陷阱、用尽步数或主动死亡后生成新 Echo，玩家复活。玩家利用 Echo 触发机关，抵达出口后通关。

## 2. 初始规则

以下为上一版设计所采用或建议的规则；不代表小组已经逐条确认。

| 项目 | 初始方案 |
| --- | --- |
| 地图 | 10×10 网格示例，50 px 每格 |
| 移动 | WASD / 方向键 |
| 生命步数 | 每次方向尝试消耗一步，包括撞墙 |
| 主动死亡 | R |
| 暂停 | ESC |
| Echo 上限 | 3 个；第四个生成时 FIFO 移除最早的 Echo |
| 行动记录 | 保存方向输入，包括被阻挡的尝试 |
| Echo 重播 | 每回合读取下一条指令，尝试移动；撞墙也推进记录 |
| 重播结束 | 停留于最终位置 |
| 重生 | 玩家及新 Echo 回到起点；旧 Echo 位置与进度不重置 |
| 重叠 | Player 与 Echo、Echo 与 Echo 均可重叠 |
| 陷阱 | 玩家触发死亡；Echo 不死亡 |
| 门 | 关闭时禁止进入；开放时可通行 |
| 压力板 | 玩家与 Echo 均可触发；持续占据时激活 |
| 出口 | 只有玩家可以完成关卡 |
| 下一关 | 清空 Echo |
| 关卡重置 | 清空历史与机关状态，区别于普通死亡 |

初始方案称之为 Time Loop + Echo Cloning，后续审查指出持续存在的旧 Echo 并非严格的时间回溯。

## 3. 回合与死亡流程

采用两阶段移动，所有角色依据回合开始时的地图和门状态计算目标位置，再统一提交。随后推进 Echo 重播索引，记录玩家输入，扣除步数，刷新机关。

最终判定顺序建议为：陷阱死亡 → 出口胜利 → 步数耗尽死亡。最后一步合法抵达出口应判为胜利。

死亡处理：
1. 复制玩家行动历史。
2. 如已有三个 Echo，删除最早的一个。
3. 创建从起点开始重播的新 Echo。
4. 恢复玩家位置和最大步数，清空本次历史。
5. 保持旧 Echo 位置和重播进度。
6. 重新计算压力板和门的状态。

主动死亡时空记录是否生成 Echo，原方案未定稿。

## 4. 机关

- Floor / Wall：普通可走格和阻挡格。
- Pressure Plate：占据时持续触发，可组合多个压力板。
- Door：由指定压力板条件控制；所有角色移动完成后更新。
- Trap：玩家进入则死亡。
- Exit：满足通关条件的玩家进入时触发关卡完成。

门状态在回合末统一更新，本回合刚开启的门最早下一回合可进入。

## 5. 初始关卡计划

| 关卡 | 名称 | 建议最大步数 | 目标 |
| --- | --- | ---: | --- |
| 1 | First Memory | 12 | 移动与重生教学，1 Echo |
| 2 | The First Echo | 15 | 单压力板，1 Echo |
| 3 | Parallel Memories | 18 | 双压力板，2 Echo |
| 4 | The Cost of Memory | 20 | 陷阱与 3 Echo |
| 5 | The Last Echo | 25 | 综合机关与 3 Echo |

以上仅为主题和参数占位，不是已设计、已验证的地图。

## 6. 初始 C++ 架构

| 模块 | 职责 |
| --- | --- |
| Game | 主循环、游戏状态、同步回合、死亡、胜利 |
| Player | 位置、起点、步数、方向历史 |
| Echo | 位置、历史记录、播放索引、完成状态 |
| Map | 二维格子、边界、碰撞和地图绘制 |
| Tile | 格子类型 |
| Mechanism | 压力板、门、陷阱 |
| Level | 地图初始化、步数预算、通关条件 |

建议源码结构：include/、src/、assets/。小型项目不必强制拆成大量文件。

基础数据：Position { int x, y; }、Direction { UP, DOWN, LEFT, RIGHT }、TileType、GameState、vector<Direction>、vector<Echo>。

核心算法伪代码（不是可编译实现）：

    processTurn(input):
        snapshot = currentDoorStates()
        playerNext = calculateMove(player.position, input, snapshot)
        for echo in echoes:
            echoNext = calculateMove(echo.position, echo.nextInput, snapshot)
            // 已结束者留在原地
        commitAllPositions()
        advanceEchoIndices()
        player.history.push_back(input)
        player.stepsLeft--
        updateMechanisms()
        if playerOnTrap(): handleDeath(); return
        if exitReached(): completeLevel(); return
        if stepsLeft == 0: handleDeath(); return

    handleDeath():
        history = player.history
        if echoes.size == 3: removeOldest()
        echoes.push_back(Echo(start, history))
        player.reset()
        updateMechanisms()

原示意代码存在图形库 API 混用、构造函数与接口缺失等问题，详见独立评审。不直接作为可运行源代码。

## 7. 游戏状态与绘制

MENU → PLAYING ↔ PAUSED；PLAYING → DEAD → PLAYING；PLAYING → LEVEL_COMPLETE → 下一关或最终完成。

图形层候选：graphics.h（具体 EasyX / WinBGIm 需确认）。地图、角色与 HUD 分开绘制。先用基础几何图形实现；玩家黄色，Echo 蓝/紫/绿，墙体深色，门与压力板状态清晰可见。HUD 显示关卡、剩余步数、Echo 数量与操作提示。动画不应改变逻辑回合。

## 8. 小组分工与开发顺序

四人建议：玩家/Echo；地图/机关；图形/UI；整合/关卡/测试。三人可将核心回合交给玩家模块负责人，关卡交给地图负责人，所有成员共同整合测试。先统一头文件与接口。

开发顺序：基础网格移动 → Echo 重播 → 死亡与机关 → 多关卡和界面 → 测试优化。

## 9. 初始原型目标

一张小地图、一个玩家、最多三个 Echo、压力板、门、出口、步数与重生；完整验证「行动 → 死亡 → 重播 → 协作 → 通关」闭环。

先保证同步逻辑正确，再扩大关卡与视觉表现。
