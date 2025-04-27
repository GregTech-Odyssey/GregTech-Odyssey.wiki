## [Version 0.0.8] - 2025-04-?

**Batch Processing Mode:**

**Before Batch Processing:**
- Machine parallelism: 4
- 64 recipes to process
- 4 recipes processed in parallel per second
- Requires 16 processing cycles (64 ÷ 4 = 16)
- Total processing time: 16 seconds, with results output once per second (16 outputs)

**After Batch Processing:**
- Machine parallelism remains 4
- System recognizes 64 identical recipes to process
- Calculates batch processing ratio: 64 ÷ 4 = 16 (each parallel operation batches 16 recipes)
- Machine performs 1 processing cycle, with each parallel operation handling 16 recipes (4 parallel × 16 batches = 64 recipes)
- Total processing time remains 16 seconds (as processing time is unchanged), but only 1 output containing all 64 results

**Core Advantages of Batch Processing:**
1. Reduces processing cycles (from 16 to 1)
2. Minimizes overhead costs (e.g., recipe checks, item transfers)
3. Significantly lowers server tick load
4. Allows players to obtain all products at once, eliminating the need for frequent machine checks
5.Additional overclocking if power is remaining

This is akin to consolidating 16 small processing tasks into 1 large task, improving efficiency while maintaining the same total processing time.
A major boon for chemical processing, addressing the 1-tick issue！！！

### Added / 新增
- **Magic Steel Tools** / **魔力钢工具**  
  Added Magic Steel tools, including Livingstone Mortar and Livingwood Soft Hammer.  
  新增魔力钢工具，包括活石研钵和活木软锤。
- **Skill System** / **技能系统**  
  Introduced skill system, enabling superhuman abilities to adapt to environments with overpowered monsters due to GT pollution.  
  引入技能系统，使玩家获得超人能力以适应因GT污染而出现的超强怪物环境。
- **Supervisor Cola** / **监工可乐**  
  Added Supervisor Cola, a drink that grants a gift from the Machinery God, accelerating jumps on machines based on cola type.  
  新增监工可乐，饮用后可获得机械之神的礼物，根据可乐类型加速机器上的跳跃。
- **PCB Factory Structures** / **PCB工厂结构**  
  Added PCB factory structures to the game, with further refinements scheduled.  
  游戏中新增PCB工厂结构，计划进一步完善。
- **Hazardous Substances** / **危险物质**  
  Enabled hazardous substances with corresponding radiation-resistant organs and upgrades.  
  启用危险物质，并配套发布抗辐射器官和升级。
- **Batch Processing Mode** / **批量处理模式**  
  Implemented batch processing mode for machines, reducing processing cycles and server tick load while maintaining processing time.  
  为机器实现批量处理模式，减少处理周期和服务器负载，同时保持处理时间不变。
- **Recipe Priority Function** / **配方优先级功能**  
  Enhanced system to support recipe priority, improving boiler recipe switching for water and gas.  
  增强系统支持配方优先级，改进锅炉在水和气体配方之间的切换。
- **Crate Sorting Support** / **板条箱排序支持**  
  Added one-key sorting functionality for GregTech crates.  
  为GregTech板条箱新增一键排序功能。
- **Progress Bar Adjustments** / **进度条调整**  
  Improved progress bar visuals and functionality to avoid overlap with other UI elements.  
  改进进度条视觉效果和功能，避免与其他UI元素重叠。
- **Cybernetic Enhancements** / **赛博强化**  
  Introduced Organ, GT-style cybernetic enhancements for gameplay.  
  引入GT风格的赛博强化器官，提升游戏体验。
- **Space-Related Content** / **太空相关内容**  
  Expanded content for rockets and space exploration.  
  扩展了火箭和太空探索相关内容。

### Fixed / 修复
- **Progress Bar Overlap** / **进度条重叠**  
  Resolved overlap between progress bar and information display.  
  修复进度条与信息显示的重叠问题。
- **Crate Sorting** / **板条箱排序**  
  Fixed broken crate sorting caused by GTM update, reworked for next release.  
  修复因GTM更新导致的板条箱排序问题，已为下次发布重做。
- **Skill System Event Order** / **技能系统事件顺序**  
  Corrected event processing order issues in the skill system.  
  修复技能系统的事件处理顺序问题。
- **Concurrent Modification Crash** / **并发修改崩溃**  
  Fixed crash caused by concurrent modifications.  
  修复因并发修改导致的崩溃问题。
- **Steam Cracker Progression** / **蒸汽裂解器进程**  
  Addressed issues with the Steam Cracker in progression.  
  解决蒸汽裂解器在进程中的问题。
- **Water-Gas Recipe in Expert Mode** / **专家模式水煤气配方**  
  Fixed inability to craft water-gas in Expert Mode.  
  修复专家模式下无法制作水煤气的问题。
- **Assembler Vacuum Requirement** / **组装机真空需求**  
  Resolved assembler requiring vacuum environment before material input.  
  解决组装机在输入材料前需要真空环境的问题。
- **Inventory Sort Button** / **库存排序按钮**  
  Restored missing "inventory sort" button on GregTech crates.  
  恢复GregTech板条箱上缺失的“库存排序”按钮。
- **Hot Iron Ingot Synthesis** / **热铁锭合成**  
  Clarified synthesis step for Hot Iron Ingot (Craft step 1/2), warning players of multiple synthesis requirements.  
  明确热铁锭的合成步骤（工艺步骤1/2），警告玩家需要多次合成。
- **Various Bugs** / **多种错误**  
  Fixed multiple unspecified bugs to improve stability.  
  修复多个未具体说明的错误，提升稳定性。

### Changed / 更改
- **GTM Machine Power Consumption** / **GTM机器功耗**  
  Optimized GTM machine power consumption calculations, now ~20x faster.  
  优化GTM机器功耗计算，速度提高约20倍。
- **Mega Structures Optimization** / **巨型结构优化**  
  Enhanced performance and functionality of mega structures, including PCB factory integration.  
  提升巨型结构的性能和功能，包括PCB工厂的整合。
- **Batch Processing Efficiency** / **批量处理效率**  
  Consolidated multiple small processing tasks into single large tasks, reducing overhead and improving chemical processing performance.  
  将多个小型处理任务整合为单一大型任务，减少开销并提高化学处理性能。
- **Overclocking Support** / **超频支持**  
  Added overclocking functionality when excess power is available.  
  新增超频功能，支持在剩余电力充足时使用。
- **Game Stability** / **游戏稳定性**  
  Improved overall game performance and stability with various optimizations.  
  通过多种优化提升整体游戏性能和稳定性。

### Known Issues / 已知问题
- **One-Key Sorting Limitations** / **一键排序限制**  
  One-key sorting for GregTech crates may not fully adapt to all scenarios (to be addressed in future updates).  
  GregTech板条箱的一键排序可能无法完全适应所有场景（将在未来更新中解决）。
- **Release Schedule** / **发布计划**  
  Multiple fixes and features planned for release, with the highest likelihood for tomorrow, though delays are possible.  
  多项修复和新功能计划发布，最有可能于明天发布，但可能会有延迟。