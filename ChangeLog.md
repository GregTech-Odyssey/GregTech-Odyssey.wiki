## [Version 0.0.7] - 2025-04-25

### Added
- **添加配方优先级功能** / Added recipe priority function  
- **添加真空泵和加热器的配方监听器** / Added recipe listeners for vacuum pump and heater  
- **植物魔法配方构建器 (#1)** / Botanical magic recipe builder (#1)  
- **机器机制进度条 (#4)** / Machine mechanism progress bar (#4)  
- **新增魔力模拟室** / Added mana simulation chamber  
- **新增多种模组依赖支持与兼容性增强** / Added support for multiple mod dependencies and enhanced compatibility  
- **新增维度支持（如 ALFHEIM）** / Added support for new dimensions (e.g., ALFHEIM)  
- **新增魔法材料（如 Livingsteel、Quicksilver）** / Added new magical materials (e.g., Livingsteel, Quicksilver)  
- **新增魔法进度条与里程碑显示** / Added magic progress bar and milestone display  
- **新增魔力相关配方与机器（如 Mana Infuser、Mana Condenser）** / Added mana-related recipes and machines (e.g., Mana Infuser, Mana Condenser)  
- **新增监工可乐功能 (#35)** / Added Overseer Cola feature (#35)  
- **允许水桶或水桶填充的桶在混凝土配方中使用 (#34)** / Allow barrels/drums filled with water to be used in the bucket of concrete recipe (#34)  

### Fixed
- **修复锅炉不切换水煤气配方** / Fixed boiler not switching to water-gas recipe  
- **修复在满足条件后依然不执行配方** / Fixed recipes not executing despite meeting conditions  
- **修复无限进气仓加载世界时初始化错误** / Fixed infinite air intake initialization error when loading world  
- **修复服务端崩溃 (#45)** / Fixed server crash (#45)  
- **修复大型锅炉配方执行问题** / Fixed large boiler recipe execution issue  
- **添加真空和热源监听器** / Added vacuum and heat source listeners  
- **修复仅客户端的mixin问题 (#3)** / Fixed a mixin being client-only (#3)  
- **修复大型锅炉温度计算错误** / Fixed temperature calculation error for large boiler  
- **修复多方块机器配方输出问题** / Fixed recipe output issues for multiblock machines  
- **新增中子动能不足提示** / Added notification for insufficient neutron kinetic energy  
- **修复组装机需真空环境的问题 (#47)** / Fixed assembler requiring vacuum environment before material input (#47)  
- **修复大型锅炉显示蒸汽输出为0的问题 (#38)** / Fixed large boiler displaying steam output as 0 (#38)  
- **修复进阶超能反应堆运行后游戏崩溃 (#33)** / Fixed game crash after running advanced hyper reactor (#33)  
- **修复EMI收藏在单人模式下不保存 (#30)** / Fixed EMI favorites not saving in single-player mode (#30)  
- **修复蒸馏塔EMI界面材质异常 (#29)** / Fixed texture issue in distillation tower EMI interface (#29)  
- **修复EMI配方显示中升降电压功能按键失灵 (#28)** / Fixed voltage up/down button malfunction in EMI recipe display (#28)  
- **修复工具合成后耐久异常 (#27)** / Fixed abnormal durability of tools after crafting (#27)  
- **修复速度/能量升级模块对电力高炉无效 (#26)** / Fixed speed/energy upgrade modules not working on electric blast furnace (#26)  
- **修复大型蒸汽输入仓问题 (#24)** / Fixed large steam input hatch issue (#24)  

### Changed
- **调整魔力多方块结构** / Adjusted mana multiblock structure  
- **调整部分配方** / Adjusted some recipes  
- **抽屉管理器配方修改 (#2)** / Modified drawer manager recipes (#2)  
- **结构和配方** / Structure and recipe adjustments  
- **大型钢结构能存的蒸汽调整为之前的十倍** / Adjusted large steel structure to store ten times the previous amount of steam  
- **优化世界生成与维度标记** / Optimized world generation and dimension markers  
- **优化机器与多方块结构功能（如加热、真空）** / Optimized machine and multiblock structure functions (e.g., heating, vacuum)  
- **优化配方搜索与生成逻辑** / Optimized recipe search and generation logic  
- **优化材料配方与获取难度** / Optimized material recipes and acquisition difficulty  
- **优化游戏性能与稳定性** / Optimized game performance and stability  
- **优化前期真空管制作流程 (#39)** / Optimized early-game vacuum tube crafting process (#39)  

### Updated
- **提升到0.0.7** / Upgraded to version 0.0.7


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