## [Version 0.0.7] - 2025-04-25

### 新增 / Added
- **真空泵和加热器的配方监听器** / Added recipe listeners for vacuum pump and heater  
- **植物魔法配方构建器 (#1)** / Botanical magic recipe builder (#1)  
- **机器机制进度条 (#4)** / Machine mechanism progress bar (#4)  
- **魔力模拟室** / Added mana simulation chamber  
- **多种模组依赖支持与兼容性增强** / Added support for multiple mod dependencies and enhanced compatibility  
- **维度支持（如 ALFHEIM）** / Added support for new dimensions (e.g., ALFHEIM)  
- **魔法材料（如 Livingsteel、Quicksilver）** / Added new magical materials (e.g., Livingsteel, Quicksilver)  
- **魔法进度条与里程碑显示** / Added magic progress bar and milestone display  
- **魔力相关配方与机器（如 Mana Infuser、Mana Condenser）** / Added mana-related recipes and machines (e.g., Mana Infuser, Mana Condenser)  
- **允许水桶或水桶填充的桶在混凝土配方中使用 (#34)** / Allow barrels/drums filled with water to be used in the bucket of concrete recipe (#34)  

### 修复 / Fixed
- **锅炉不切换水煤气配方** / Fixed boiler not switching to water-gas recipe  
- **满足条件后依然不执行配方** / Fixed recipes not executing despite meeting conditions  
- **无限进气仓加载世界时初始化错误** / Fixed infinite air intake initialization error when loading world  
- **服务端崩溃 (#45)** / Fixed server crash (#45)  
- **大型锅炉配方执行问题** / Fixed large boiler recipe execution issue  
- **仅客户端的mixin问题 (#3)** / Fixed a mixin being client-only (#3)  
- **大型锅炉温度计算错误** / Fixed temperature calculation error for large boiler  
- **多方块机器配方输出问题** / Fixed recipe output issues for multiblock machines  
- **中子动能不足提示** / Added notification for insufficient neutron kinetic energy  
- **大型锅炉显示蒸汽输出为0的问题 (#38)** / Fixed large boiler displaying steam output as 0 (#38)  
- **进阶超能反应堆运行后游戏崩溃 (#33)** / Fixed game crash after running advanced hyper reactor (#33)  
- **EMI收藏在单人模式下不保存 (#30)** / Fixed EMI favorites not saving in single-player mode (#30)  
- **蒸馏塔EMI界面材质异常 (#29)** / Fixed texture issue in distillation tower EMI interface (#29)  
- **EMI配方显示中升降电压功能按键失灵 (#28)** / Fixed voltage up/down button malfunction in EMI recipe display (#28)  
- **工具合成后耐久异常 (#27)** / Fixed abnormal durability of tools after crafting (#27)  
- **速度/能量升级模块对电力高炉无效 (#26)** / Fixed speed/energy upgrade modules not working on electric blast furnace (#26)  
- **大型蒸汽输入仓问题 (#24)** / Fixed large steam input hatch issue (#24)  

### 更改 / Changed
- **魔力多方块结构调整** / Adjusted mana multiblock structure  
- **部分配方调整** / Adjusted some recipes  
- **抽屉管理器配方修改 (#2)** / Modified drawer manager recipes (#2)  
- **结构和配方优化** / Structure and recipe adjustments  
- **大型钢结构蒸汽存储量提升** / Adjusted large steel structure to store ten times the previous amount of steam  
- **世界生成与维度标记优化** / Optimized world generation and dimension markers  
- **机器与多方块结构功能优化** / Optimized machine and multiblock structure functions (e.g., heating, vacuum)  
- **配方搜索与生成逻辑优化** / Optimized recipe search and generation logic  
- **材料配方与获取难度优化** / Optimized material recipes and acquisition difficulty  
- **游戏性能与稳定性优化** / Optimized game performance and stability  
- **前期真空管制作流程优化 (#39)** / Optimized early-game vacuum tube crafting process (#39)  