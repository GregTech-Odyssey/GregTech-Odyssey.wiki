# [Version 0.1.4] - 2025.5.11

> **⚠️ 重要提示 / Important Notice:**
> 
> **蒸汽机器现在需要排气仓。**  
> **Steam machines now require exhaust hatches.**
> 
> **活塞锤的产量是矿石破碎机产量的一半，且没有副产物。**  
> **Piston hammer outputs half the amount of ore crusher and has no byproducts.**
> 
> **矿脉如果枯竭了，现在可以在地图上标记枯竭。**  
> **Depleted veins can now be marked on the map.**

## 修复 / Fixed
- **粗钯粉处理过程碳元素损失 / Carbon Loss in Raw Palladium Powder Processing**  
  修复了粗钯粉处理过程中碳元素损失的问题。  
  Fixed carbon element loss during raw palladium processing.

- **启动时实例更新失败 / Instance Update Failure at Launch**  
  修复了游戏启动时有概率出现的实例更新失败问题。  
  Fixed occasional instance update failures during game launch.

- **符文祭坛制作问题 / Runic Altar Crafting Issue**  
  修复了材料、魔源充足情况下无法制作符文祭坛的bug。  
  Fixed a bug preventing crafting at the Runic Altar despite sufficient materials and mana.

- **矿石破碎配方产量异常 / Ore Crushing Recipe Output Anomaly**  
  修复了矿石破碎配方产量与锻造配方产量相同的问题，锻造恢复为正确的一倍产量。  
  Fixed ore crushing recipes producing the same output as forging recipes instead of the correct one output.

- **小方块机器批处理失效 / Small Block Machine Batch Processing Failure**  
  修复了小方块机器批处理失效的问题。  
  Fixed batch processing not working for small block machines.

- **多方块机器并行失效 / Multiblock Machine Parallel Processing Failure**  
  修复了一些多方块机器并行数大于1时不工作的问题。  
  Fixed some multiblock machines not working when parallel processing count is greater than 1.

- **大型蒸汽洗矿机产出异常 / Large Steam Ore Washer Output Probability Issue**  
  修复了大型蒸汽洗矿机产出概率异常(总是1)的问题。  
  Fixed the Large Steam Ore Washer always using probability 1 for outputs.

- **ME输出接口崩溃 / ME Export Bus Crash**  
  修复了使用ME输出接口导致的游戏崩溃问题。  
  Fixed game crashes caused by using ME Export Bus.

- **更新GTM / GTM Updated**  
  更新了GTM，如果有任何问题请不吝啬提出issue。  
  Updated GTM. Please feel free to report any issues.

- **配方系统重构 / Recipe System Rewrite**  
  全面重写游戏内配方类，大幅提升游戏性能。  
  Completely rewrote in-game recipe classes, significantly improving performance.

## 新增 / Added
- **电弧炉配方支持 / Arc Furnace Recipe Support**  
  为通用工厂添加了电弧炉配方模式。  
  Added Arc Furnace recipe mode for the Universal Factory.

- **合金炉配方支持 / Alloy Smelter Recipe Support**  
  为通用工厂添加了合金炉配方模式。  
  Added Alloy Smelter recipe mode for the Universal Factory.

- **锅炉蒸汽产量说明 / Boiler Steam Production Information**  
  添加了对锅炉每秒产生蒸汽量的详细说明。  
  Added detailed information about steam production rate per second for boilers.

- **编码模式自动输出 / Encoded Pattern Auto-Output**  
  添加了Shift点击时将编码模式自动输出到玩家物品栏的功能。  
  Added functionality to auto-output encoded patterns into player inventory when shift clicking.

- **游戏加载速度优化 / Game Loading Speed Enhancement**  
  大幅提升了游戏启动和进入速度，减少了玩家等待时间。  
  Significantly improved game startup and loading speed, reducing player wait time.

- **机器并行处理能力提升 / Machine Parallel Processing Capacity Upgrade**  
  将机器并行数量最大支持数从INT提升至LONG级别，支持更大规模的并行处理。  
  Increased maximum machine parallel processing capacity from INT to LONG level, supporting larger-scale parallel operations.

- **批处理功率优化 / Batch Processing Power Optimization**  
  改进了机器批处理功能，使其能够完全利用机器最大功率，提高生产效率。  
  Enhanced machine batch processing functionality to fully utilize maximum machine power, improving production efficiency.

# [Version 0.1.3] - 2025.5.8

## 改进 / Improved
- **模式供应器体验优化 / Pattern Provider QoL Improvements**  
  改进了模式供应器的使用体验，提供更便捷的操作方式。  
  Improved Pattern Provider quality of life with more convenient operation methods.

- **钇钡铜氧化物锭流程优化 / YBCO Ingot Production Process Optimization**  
  优化了IV时期钇钡铜氧化物锭的生产流程，使其更加合理。  
  Optimized the YBCO ingot production process in the IV tier for better workflow.

## 新增 / Added
- **矿脉枯竭标记功能 / Vein Depletion Marking Feature**  
  添加了将矿脉标记为枯竭的功能，便于玩家管理已开采的矿脉。  
  Added functionality to mark ore veins as depleted, making it easier for players to manage mined-out veins.