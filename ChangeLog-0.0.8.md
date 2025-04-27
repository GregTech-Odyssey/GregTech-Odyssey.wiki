# [Version 0.0.8] - 2025-04-?

## 批量处理模式 / Batch Processing Mode

### **处理前状态 / Before Processing:**
- 机器并行度 / Machine Parallelism: 4
- 待处理配方数量 / Pending Recipes: 64
- 每秒并行处理量 / Parallel Processing Rate: 4 recipes/second
- 所需处理周期 / Required Processing Cycles: 16 (64 ÷ 4 = 16)
- 总处理时间 / Total Processing Time: 16 seconds
- 输出频率 / Output Frequency: 1 output per second (共16次输出 / 16 outputs total)

### **处理后状态 / After Processing:**
- 机器并行度 / Machine Parallelism: 4 (保持不变 / unchanged)
- 系统识别 / System Recognition: 64个相同配方 / 64 identical recipes
- 批量处理比率 / Batch Processing Ratio: 16 (64 ÷ 4 = 16)
  - 每个并行操作处理16个配方 / Each parallel operation handles 16 recipes
- 处理周期 / Processing Cycles: 1
  - 4个并行操作 × 16个批次 = 64个配方 / 4 parallel × 16 batches = 64 recipes
- 总处理时间 / Total Processing Time: 16秒 / 16 seconds
- 输出方式 / Output Method: 单次输出所有64个结果 / Single output containing all 64 results

### **核心优势 / Core Advantages:**
1. 处理周期优化 / Processing Cycle Optimization
   - 从16个周期减少到1个周期 / Reduced from 16 to 1 cycle
   - 后期可加速20倍 / 20x speedup in later stages
2. 成本效益 / Cost Efficiency
   - 最小化配方检查和物品转移等开销 / Minimized overhead costs (recipe checks, item transfers)
3. 服务器性能 / Server Performance
   - 显著降低服务器tick负载 / Significantly reduced server tick load
4. 用户体验 / User Experience
   - 一次性获得所有产品，无需频繁检查机器 / One-time product collection, eliminating frequent machine checks
5. 超频潜力 / Overclocking Potential
   - 在剩余电力充足时可进行额外超频 / Additional overclocking capability when excess power is available

## 新增 / Added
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
  启用危险物质，计划后续发布抗辐射器官和升级。  
  Enabled hazardous substances, with radiation-resistant organs and upgrades planned for future release.
- **批量处理模式 / Batch Processing Mode**  
  为机器实现批量处理模式，减少处理周期和服务器负载，同时保持处理时间不变。  
  Implemented batch processing mode for machines, reducing processing cycles and server tick load while maintaining processing time.
- **配方优先级功能 / Recipe Priority Function**  
  增强系统支持配方优先级，改进锅炉在水和气体配方之间的切换。  
  Enhanced system to support recipe priority, improving boiler recipe switching for water and gas.
- **板条箱排序支持 / Crate Sorting Support**  
  修复了因GTM更新而导致的GregTech板条箱失效问题。  
  Fixed GregTech crates functionality issues caused by GTM update.
- **进度条调整 / Progress Bar Adjustments**  
  改进进度条视觉效果和功能，避免与其他UI元素重叠。  
  Improved progress bar visuals and functionality to avoid overlap with other UI elements.
- **赛博强化 / Cybernetic Enhancements**  
  引入GT风格的赛博强化器官，提升游戏体验。  
  Introduced Organ, GT-style cybernetic enhancements for gameplay.
- **太空相关内容 / Space-Related Content**  
  扩展了火箭和太空探索相关内容。  
  Expanded content for rockets and space exploration.

## 修复 / Fixed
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
- **一键排序 / GregTech crates One-Key Sorting**  
  GregTech板条箱的一键排序已被修复）。  
  One-key sorting for GregTech crates are fixed.

## 更改 / Changed
- **性能优化 / Performance Optimization**  
  优化了机器功耗计算系统，使处理速度提升约20倍。  
  Optimized machine power consumption calculation system, achieving approximately 20x speed improvement.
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

## 已知问题 / Known Issues

- **发布计划 / Release Schedule**  
  多项修复和新功能计划发布，最有可能于明天发布，但可能会有延迟。  
  Multiple fixes and features planned for release, with the highest likelihood for tomorrow, though delays are possible.