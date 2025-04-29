# [Version 0.0.9] - 2025-04-30


## 新增 / Added
- **魔法内容增强 / Magic Content Enhancement**  
  新增和完善了多项魔法相关功能，包括：
  - 添加了法术书连锁挖矿支持
  - 集成了新生魔艺(Ars Nouveau)系统
  - 新增无线魔力传输系统
  - 新增魔力放大器组件
  - 新增魔力分配器多方块结构
  - 添加了多种魔法配方构建器：
    - 精灵交易配方
    - 附魔装置配方
    - 浸注配方
    - 魔力注入配方
    - 花瓣药剂台配方
    - 符文祭坛配方
    - 聚合配方
  Added and improved various magic-related features, including:
  - Added Spell Book chain mining support
  - Integrated Ars Nouveau magic system
  - Added wireless mana transmission system
  - Added mana amplifier components
  - Added mana distributor multiblock structure
  - Added various magic recipe builders:
    - Elven Trade recipes
    - Enchanting Apparatus recipes
    - Imbuement recipes
    - Mana Infusion recipes
    - Petal Apothecary recipes
    - Runic Altar recipes
    - Terrestrial Agglomeration recipes

- **部分机器批处理支持 / Batch Processing Support**  
  为部分机器添加了批处理功能，提高生产效率：
  - 化学反应釜批量加工
  - 离心机批量处理
  - 电解机批量电解
  - 流体提取机批量抽取
  - 装配线批量组装
  Added batch processing functionality for several machines, improving production efficiency:
  - Chemical Reactor batch processing
  - Centrifuge batch separation
  - Electrolyzer batch electrolysis
  - Fluid Extractor batch extraction
  - Assembly Line batch assembly

- **超级缸流体交互支持 / Quantum Tank Fluid Interaction Support**  
  添加了超级缸的增强流体交互功能：
  - 流体自动导入/导出控制
  - 流体过滤系统
  - 流体管道连接优化
  - 高速流体传输接口
  - 流体储存状态显示
  Added enhanced fluid interaction features for Quantum Tanks:
  - Automatic fluid import/export control
  - Fluid filtering system
  - Fluid pipe connection optimization
  - High-speed fluid transfer interface
  - Fluid storage status display

- **魔法材料科技加工 / Magical Material Processing**  
  引入魔法材料的工业加工方法，提高产出效率：
  - 新增活石和活木的GT加工线
  - 添加精灵门核心自动化生产
  - 魔力钢粉尘的电弧炉冶炼工艺
  - 元素催化剂配方
  - 星辉矿石GT处理流程
  Added industrial processing methods for magical materials, improving output efficiency:
  - New GT processing lines for Livingrock and Livingwood
  - Added automated production of Alfheim Portal Core
  - Electric Arc Furnace smelting process for Manasteel Dust
  - Elemental Catalyst recipes
  - Astral ore GT processing flow

- **魔导电路板 / Magitech Circuit Boards**  
  开发了结合魔法能量与电子技术的新型电路板：
  - 基础魔导电路
  - 进阶魔导电路
  - 精英魔导电路
  - 究极魔导电路
  - 魔导控制器框架
  Developed new circuit boards combining magical energy with electronic technology:
  - Basic Magitech Circuit
  - Advanced Magitech Circuit
  - Elite Magitech Circuit
  - Ultimate Magitech Circuit
  - Magitech Controller Frame

- **魔力收集系统 / Mana Collection System**  
  完善了魔力收集与分配系统的自动化：
  - 魔力输入总线
  - 魔力输出总线
  - 魔力存储单元
  - 魔力调节器
  - 魔力路由器
  Improved automation for mana collection and distribution systems:
  - Mana Input Bus
  - Mana Output Bus
  - Mana Storage Cell
  - Mana Regulator
  - Mana Router

- **完美超频支持 / Perfect Overclocking Support**  
  为精密组装机添加了完美超频支持，提升了高级配方的加工效率，无需额外消耗能量即可获得更高的产出速度。  
  Added perfect overclocking support for the Precision Assembler, improving processing efficiency for advanced recipes with no additional energy consumption for higher output speeds.

## 修复 / Fixed
- **配方冲突 / Recipe Conflicts**  
  修复了大量配方冲突问题，包括：
  - 修复了高纯度二氧化硅的配方定义
  - 优化了配方编辑器的物品和流体标签处理
  - 修复了闪电杆的能量计算和爆炸机制
  - 优化了虚空采矿机的矿石生成算法
  - 修复了原始蒸馏塔的流体输出处理
  - 新增并修复了多个组装机配方：
    - 钢制矿车车轮
    - 漏斗
    - 矿车
    - 铁制矿车车轮
    - 切石机
    - 物品清空覆盖板
  - 移除了专业扫描仪的组装线配方
  - 新增发酵配方：
    - 发酵生物质
  - 优化魔力冷凝器配方：
    - 元素锭
    - 龙石
    - 精灵尘
  - 修复各种流体配方冲突
  - 解决电路生产路线中的配方重复问题
  - 修复魔法材料与GT材料的处理冲突
  Fixed numerous recipe conflicts, including:
  - Fixed High Purity Silica recipe definition
  - Optimized recipe editor's item and fluid tag handling
  - Fixed Lightning Rod energy calculation and explosion mechanism
  - Optimized Void Miner ore generation algorithm
  - Fixed Primitive Distillation Tower fluid output handling
  - Added and fixed multiple Assembler recipes:
    - Steel Minecart Wheels
    - Hopper
    - Minecart
    - Iron Minecart Wheels
    - Stonecutter
    - Item Voiding Cover
  - Removed Professional Scanner Assembly Line recipe
  - Added Fermenting recipes:
    - Fermented Biomass
  - Optimized Mana Condenser recipes:
    - Elementium Ingot
    - Dragonstone
    - Pixie Dust
  - Fixed various fluid recipe conflicts
  - Resolved recipe duplication issues in circuit production lines
  - Fixed processing conflicts between magical materials and GT materials

- **样板填充问题 / Pattern Fill Issues**  
  修复了自动化样板填充系统问题：
  - 解决了样板无法正确识别NBT数据的问题
  - 修复了样板填充器意外过度提取物品的bug
  - 优化了样板物品槽位锁定机制
  - 提高了样板系统与ME网络的兼容性
  - 修复了样板复制过程中的数据丢失问题
  Fixed automated pattern filling system issues:
  - Resolved pattern inability to correctly recognize NBT data
  - Fixed pattern filler accidentally over-extracting items bug
  - Optimized pattern item slot locking mechanism
  - Improved pattern system compatibility with ME networks
  - Fixed data loss issues during pattern duplication process

- **多方块结构问题 / Multiblock Structure Issues**  
  修复了魔法多方块结构的形成和运行问题：
  - 修复了魔力分配器结构无法正确形成的问题
  - 解决了魔力控制器在高负载下的稳定性问题
  - 优化了魔法多方块与GT多方块之间的兼容性
  - 修复了结构验证过程中的性能瓶颈
  - 改进了结构GUI的显示和交互方式
  Fixed formation and operation issues with magical multiblock structures:
  - Fixed Mana Distributor structure not forming correctly
  - Resolved stability issues with Mana Controllers under high load
  - Optimized compatibility between magic multiblocks and GT multiblocks
  - Fixed performance bottlenecks in structure validation process
  - Improved structure GUI display and interaction methods

- **能源连接问题 / Energy Connection Issues**  
  修复了部分机器的能源连接问题:
  - 修复了虚空采矿机能源输入连接限制
  - 优化了机器能源分配逻辑
  Fixed energy connection issues for certain machines:
  - Fixed Void Miner energy input connection limits
  - Optimized machine energy distribution logic

- **并行操作改进 / Parallel Operation Improvements**  
  改进了多方块机器的并行操作系统:
  - 修复了并行组件数量限制逻辑
  - 优化了巨型合金冶炼炉的并行处理机制
  Improved parallel operation systems for multiblock machines:
  - Fixed parallel component quantity limit logic
  - Optimized parallel processing mechanisms for the Mega Alloy Blast Smelter

## 更改 / Changed
- **魔法系统整合 / Magic System Integration**  
  将植物魔法配方从包内转移到核心模组，优化了魔法相关功能的结构。  
  Transferred Botania recipes from the package to the core mod, optimizing the structure of magic-related functionality.

- **配方输出显示优化 / Recipe Output Display Optimization**  
  优化了配方输出的显示方式：
  - 改进了JEI集成，更清晰地显示复杂配方
  - 添加了概率输出的百分比显示
  - 优化了副产物展示逻辑
  - 添加了能量消耗指示器
  - 改进了流体配方的可视化展示
  Optimized the display of recipe outputs:
  - Improved JEI integration for clearer display of complex recipes
  - Added percentage display for probability outputs
  - Optimized byproduct display logic
  - Added energy consumption indicators
  - Improved visualization of fluid recipes

- **连锁挖矿增强 / Chain Mining Enhancement**  
  增强了连锁挖矿功能，使法术书能够支持更高效的矿石开采：
  - 根据法术书等级提高最大连锁方块数
  - 优化连锁挖矿算法以减少服务器负载
  - 提升与GT工具的兼容性
  Enhanced chain mining functionality, enabling spell books to support more efficient ore extraction:
  - Increased maximum chain block count based on spell book tier
  - Optimized chain mining algorithm to reduce server load
  - Improved compatibility with GT tools

- **魔法与科技交互 / Magic and Technology Interaction**  
  深化了魔法系统与GT科技树的交互，打造更加无缝的游戏体验：
  - 魔力可转化为电能，反之亦然
  - 魔法装置可与GT机器协同工作
  - 新增魔法材料在GT加工线中的相关配方
  Deepened interaction between the magic system and GT tech tree for a more seamless gaming experience:
  - Mana can be converted to electrical energy and vice versa
  - Magical devices can work in conjunction with GT machines
  - Added recipes for magical materials in GT processing lines

- **多方块结构改进 / Multiblock Structure Improvements**  
  优化了多个多方块结构的设计与功能:
  - 精密组装机现可通过外壳等级决定配方等级上限，玻璃等级决定并行度
  - 巨型合金冶炼炉结构改进，添加了中央垂直通道支持
  - 为多方块结构添加了魔力加速接口支持
  Optimized the design and functionality of multiple multiblock structures:
  - Precision Assembler now determines recipe tier limit by casing tier and parallelism by glass tier
  - Improved Mega Alloy Blast Smelter structure with central vertical channel support
  - Added mana acceleration interface support for multiblock structures

- **性能优化 / Performance Optimization**  
  优化了多个系统的性能，提升游戏流畅度：
  - 魔力网络传输计算优化，减少50%CPU使用率
  - 使用缓存系统减少魔法物品属性计算
  - 优化了魔法多方块结构的验证流程
  - 魔力转换系统代码精简与重构
  Optimized performance of multiple systems, improving game smoothness:
  - Mana network transmission calculation optimization, reducing CPU usage by 50%
  - Using cache system to reduce magical item property calculations
  - Optimized verification process for magical multiblock structures
  - Streamlined and refactored mana conversion system code

- **平衡性调整 / Balance Adjustments**  
  重新平衡了魔法系统与GT的进度路线：
  - 调整了魔法材料在GT工艺中的难度曲线
  - 重新设计高级魔导电路的生产路线
  - 优化了魔力产出与消耗的比例
  - 平衡了魔法工具与GT工具的性能差异
  Rebalanced progression paths for magic systems and GT:
  - Adjusted difficulty curve of magical materials in GT processes
  - Redesigned production path for advanced magitech circuits
  - Optimized ratio between mana production and consumption
  - Balanced performance differences between magical tools and GT tools

