## [Version 0.0.8] - 2025-04-?

**批量处理模式 / Batch Processing Mode:**

**批量处理前 / Before Batch Processing:**
- 机器并行度 / Machine parallelism: 4
- 待处理配方数 / 64 recipes to process
- 每秒并行处理配方数 / 4 recipes processed in parallel per second
- 需要处理周期数 / Requires 16 processing cycles (64 ÷ 4 = 16)
- 总处理时间 / Total processing time: 16 seconds, with results output once per second (16 outputs)

**批量处理后 / After Batch Processing:**
- 机器并行度保持不变 / Machine parallelism remains 4
- 系统识别64个相同配方待处理 / System recognizes 64 identical recipes to process
- 计算批量处理比率 / Calculates batch processing ratio: 64 ÷ 4 = 16 (each parallel operation batches 16 recipes)
- 机器执行1个处理周期 / Machine performs 1 processing cycle, with each parallel operation handling 16 recipes (4 parallel × 16 batches = 64 recipes)
- 总处理时间保持16秒 / Total processing time remains 16 seconds (as processing time is unchanged), but only 1 output containing all 64 results

**批量处理的核心优势 / Core Advantages of Batch Processing:**
1. 减少处理周期数 / Reduces processing cycles (from 16 to 1)
2. 最小化开销成本 / Minimizes overhead costs (e.g., recipe checks, item transfers)
3. 显著降低服务器tick负载 / Significantly lowers server tick load
4. 允许玩家一次性获得所有产品 / Allows players to obtain all products at once, eliminating the need for frequent machine checks
5. 剩余电力时可额外超频 / Additional overclocking if power is remaining

这相当于将16个小处理任务整合为1个大任务，在保持相同总处理时间的同时提高效率。
对化学处理来说是一个重大利好，解决了1-tick问题！！！

### 新增 / Added
- **魔力钢工具 / Magic Steel Tools**  
  新增魔力钢工具，包括活石研钵和活木软锤。  
  Added Magic Steel tools, including Livingstone Mortar and Livingwood Soft Hammer.
- **技能系统 / Skill System**  
  引入技能系统，使玩家获得超人能力以适应因GT污染而出现的超强怪物环境。  
  Introduced skill system, enabling superhuman abilities to adapt to environments with overpowered monsters due to GT pollution.
- **监工可乐 / Supervisor Cola**  
  新增监工可乐，饮用后可获得机械之神的礼物，根据可乐类型加速机器上的跳跃。  
  Added Supervisor Cola, a drink that grants a gift from the Machinery God, accelerating jumps on machines based on cola type.
- **PCB工厂结构 / PCB Factory Structures**  
  游戏中新增PCB工厂结构，计划进一步完善。  
  Added PCB factory structures to the game, with further refinements scheduled.
- **危险物质 / Hazardous Substances**  
  启用危险物质，并配套发布抗辐射器官和升级。  
  Enabled hazardous substances with corresponding radiation-resistant organs and upgrades.
- **批量处理模式 / Batch Processing Mode**  
  为机器实现批量处理模式，减少处理周期和服务器负载，同时保持处理时间不变。  
  Implemented batch processing mode for machines, reducing processing cycles and server tick load while maintaining processing time.
- **配方优先级功能 / Recipe Priority Function**  
  增强系统支持配方优先级，改进锅炉在水和气体配方之间的切换。  
  Enhanced system to support recipe priority, improving boiler recipe switching for water and gas.
- **板条箱排序支持 / Crate Sorting Support**  
  为GregTech板条箱新增一键排序功能。  
  Added one-key sorting functionality for GregTech crates.
- **进度条调整 / Progress Bar Adjustments**  
  改进进度条视觉效果和功能，避免与其他UI元素重叠。  
  Improved progress bar visuals and functionality to avoid overlap with other UI elements.
- **赛博强化 / Cybernetic Enhancements**  
  引入GT风格的赛博强化器官，提升游戏体验。  
  Introduced Organ, GT-style cybernetic enhancements for gameplay.
- **太空相关内容 / Space-Related Content**  
  扩展了火箭和太空探索相关内容。  
  Expanded content for rockets and space exploration.

### 修复 / Fixed
- **进度条重叠 / Progress Bar Overlap**  
  修复进度条与信息显示的重叠问题。  
  Resolved overlap between progress bar and information display.
- **板条箱排序 / Crate Sorting**  
  修复因GTM更新导致的板条箱排序问题，已为下次发布重做。  
  Fixed broken crate sorting caused by GTM update, reworked for next release.
- **技能系统事件顺序 / Skill System Event Order**  
  修复技能系统的事件处理顺序问题。  
  Corrected event processing order issues in the skill system.
- **并发修改崩溃 / Concurrent Modification Crash**  
  修复因并发修改导致的崩溃问题。  
  Fixed crash caused by concurrent modifications.
- **蒸汽裂解器进程 / Steam Cracker Progression**  
  解决蒸汽裂解器在进程中的问题。  
  Addressed issues with the Steam Cracker in progression.
- **专家模式水煤气配方 / Water-Gas Recipe in Expert Mode**  
  修复专家模式下无法制作水煤气的问题。  
  Fixed inability to craft water-gas in Expert Mode.
- **组装机真空需求 / Assembler Vacuum Requirement**  
  解决组装机在输入材料前需要真空环境的问题。  
  Resolved assembler requiring vacuum environment before material input.
- **库存排序按钮 / Inventory Sort Button**  
  恢复GregTech板条箱上缺失的"库存排序"按钮。  
  Restored missing "inventory sort" button on GregTech crates.
- **热铁锭合成 / Hot Iron Ingot Synthesis**  
  明确热铁锭的合成步骤（工艺步骤1/2），警告玩家需要多次合成。  
  Clarified synthesis step for Hot Iron Ingot (Craft step 1/2), warning players of multiple synthesis requirements.
- **多种错误 / Various Bugs**  
  修复多个未具体说明的错误，提升稳定性。  
  Fixed multiple unspecified bugs to improve stability.

### 更改 / Changed
- **GTM机器功耗 / GTM Machine Power Consumption**  
  优化GTM机器功耗计算，速度提高约20倍。  
  Optimized GTM machine power consumption calculations, now ~20x faster.
- **巨型结构优化 / Mega Structures Optimization**  
  提升巨型结构的性能和功能，包括PCB工厂的整合。  
  Enhanced performance and functionality of mega structures, including PCB factory integration.
- **批量处理效率 / Batch Processing Efficiency**  
  将多个小型处理任务整合为单一大型任务，减少开销并提高化学处理性能。  
  Consolidated multiple small processing tasks into single large tasks, reducing overhead and improving chemical processing performance.
- **超频支持 / Overclocking Support**  
  新增超频功能，支持在剩余电力充足时使用。  
  Added overclocking functionality when excess power is available.
- **游戏稳定性 / Game Stability**  
  通过多种优化提升整体游戏性能和稳定性。  
  Improved overall game performance and stability with various optimizations.

### 已知问题 / Known Issues
- **一键排序限制 / One-Key Sorting Limitations**  
  GregTech板条箱的一键排序可能无法完全适应所有场景（将在未来更新中解决）。  
  One-key sorting for GregTech crates may not fully adapt to all scenarios (to be addressed in future updates).
- **发布计划 / Release Schedule**  
  多项修复和新功能计划发布，最有可能于明天发布，但可能会有延迟。  
  Multiple fixes and features planned for release, with the highest likelihood for tomorrow, though delays are possible.