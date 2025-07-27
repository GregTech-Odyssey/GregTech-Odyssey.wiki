# [Version 0.3.4] - 2025-07-27

## 🚨 非常重要更新提示 / CRITICAL UPDATE NOTICE 🚨
⚠️ **强制升级路径要求 / MANDATORY UPGRADE PATH REQUIRED**  
**⚠️⚠️⚠️ 非常强烈要求你必须先更新到0.3.1版本，加载完存档后再升级到0.3.4或更高版本！**  
**由于管道系统已完全重写，直接升级可能导致存档损坏或数据丢失！**

**⚠️⚠️⚠️ It is STRONGLY REQUIRED that you must first update to version 0.3.1, load your save completely, then upgrade to 0.3.4 or higher versions!**  
**Due to the complete rewrite of the pipeline system, direct upgrading may cause save corruption or data loss!**

## 重要更新 / Important Updates
⚠️ **管道系统重大变更 / Pipeline System Major Changes**  
**管道系统进行了大幅优化，删除了温度等限制，管道可能需要重新摆放。特大涡轮等部分结构也有微调。**  
**Pipeline system has been significantly optimized with temperature restrictions removed. Pipes may need to be repositioned. Some structures like mega turbines have been fine-tuned.**

⚠️ **配方变更提醒 / Recipe Changes Warning**  
**部分配方受到影响：日耀百合、太阳花装饰、木框架等，请注意调整相关生产线。**  
**Some recipes are affected: Daybloom, Sunflower Decoration, Wood Frame, etc. Please adjust related production lines accordingly.**

⚠️ **多方块结构调整 / Multiblock Structure Adjustments**  
**部分多方块结构进行了重新设计和微调，请检查并重新搭建以下结构：**
- **特大涡轮结构微调** - 部分组件位置和配置有所调整
- **巨形结构重新设计** - 多个巨形多方块结构的搭建方式已更新
- **超净间结构优化** - 维护仓识别逻辑改进，可能需要重新配置
**Some multiblock structures have been redesigned and fine-tuned. Please check and rebuild the following structures:**
- **Mega Turbine Structure Fine-tuning** - Some component positions and configurations adjusted
- **Mega MultiBlock Structure Redesign** - Multiple Mega MultiBlock structures' building methods updated  
- **Cleanroom Structure Optimization** - Maintenance hatch recognition logic improved, may need reconfiguration

## 新增 / Added
- **监控器系列套件 / Monitor Series Kit**  
  新增强大的监控器系列，支持：
  - 无线网络能量监控
  - 自定义文字输入显示
  - AE网络物品和流体变化监控
  - AE合成处理器状态监控
  - 颜色分割显示支持
  
  Added powerful monitor series supporting:
  - Wireless network energy monitoring
  - Custom text input display
  - AE network item and fluid change monitoring
  - AE crafting processor status monitoring
  - Color separation display support

- **原始人AE终端 / Primitive AE Terminal**  
  可直接贴在箱子上使用的便携式AE终端，为早期游戏提供便利。  
  Portable AE terminal that can be attached directly to chests, providing convenience for early game.

- **超大容量多方块箱子 / Ultra Large Multiblock Chest**  
  新增大容量存储解决方案，可与原始人AE终端完美配合使用。  
  Added large-capacity storage solution that works perfectly with Primitive AE Terminal.

## 优化 / Optimizations
- **GTM模块化结构重构 (GTO Edition) / GTM Modular Structure Refactoring**  
  采用更先进的模块化设计，提升代码可维护性和扩展性。  
  Adopted more advanced modular design, improving code maintainability and extensibility.

- **结构检查性能提升 / Structure Check Performance Enhancement**  
  大幅优化结构检查逻辑，显著提升检查速度和响应性。  
  Significantly optimized structure checking logic, greatly improving check speed and responsiveness.

- **管道系统全面优化 / Comprehensive Pipeline System Optimization**  
  - 删除温度等限制条件
  - 移除不必要的缓存机制
  - 提升传输效率和稳定性
  
  - Removed temperature and other restrictions
  - Eliminated unnecessary caching mechanisms
  - Improved transmission efficiency and stability

- **输出隔离增强 / Enhanced Output Isolation**  
  颜色分组现支持输入输出仓同色匹配，提供更灵活的物流管理。  
  Color grouping now supports same-color matching for input/output hatches, providing more flexible logistics management.

- **扩大外置热源锅炉容量 / Expanded External Heat Source Boiler Capacity**  
  显著提升锅炉容量，满足大规模生产需求。  
  Significantly increased boiler capacity to meet large-scale production demands.

## 新功能 / New Features
- **高级终端镜像摆放 / Advanced Terminal Mirror Placement**  
  高级终端现支持镜像摆放功能，提供更多布局选择。  
  Advanced terminals now support mirror placement, providing more layout options.

- **合成样板流体替换 / Crafting Pattern Fluid Replacement**  
  合成样板现允许流体替换功能，增强配方灵活性。  
  Crafting patterns now allow fluid replacement, enhancing recipe flexibility.

- **EMI合成列表可见性 / EMI Crafting List Visibility**  
  EMI现在在合成列表页面也保持可见，改善用户体验。  
  EMI now remains visible on crafting list pages, improving user experience.

## 修复 / Fixed
- **器官系统修复 / Organ System Fixes**  
  修复了器官系统中的多个问题，提升稳定性。  
  Fixed multiple issues in the organ system, improving stability.

- **样板总成翻页崩溃修复 / Pattern Assembly Page Turning Crash Fix**  
  修复了样板总成翻页时可能导致的游戏崩溃问题。  
  Fixed game crash that could occur when turning pages in pattern assemblies.

- **AE物品保存问题修复 / AE Item Saving Issue Fix**  
  修复了AE系统可能保存不及时导致物品丢失的问题。  
  Fixed AE system issue where delayed saving could cause item loss.

- **多项关键修复 / Multiple Critical Fixes**  
  - 修复合成终端相关问题
  - 修复蓄能变电站传输上限错误
  - 修复命名模具失效问题
  - 修复超净间错误识别维护仓
  - 修复输出仓可能不工作的问题
  - 修复超净间可能导致线圈发光
  - 修复EMI多方块结构显示过长问题
  - 修复新生魔艺魔法书双击问题
  - 修复虚空矿机维度数据崩溃
  - 修复样板修改器Pro无法使用
  - 修复殷钢打火机崩溃问题(By Gtm)
  
  - Fixed crafting terminal related issues
  - Fixed energy substation transmission limit errors
  - Fixed naming mold failure issues
  - Fixed cleanroom incorrectly identifying maintenance hatches
  - Fixed output hatches potentially not working
  - Fixed cleanroom potentially causing coil glow
  - Fixed EMI multiblock structure display being too long
  - Fixed Ars Nouveau spellbook double-click issue
  - Fixed void miner dimension data crash
  - Fixed Pattern Modifier Pro unusability
  - Fixed Invar Lighter crash issue(By Gtm)

## 增强功能 / Enhanced Features
- **更详细的错误提示 / More Detailed Error Messages**  
  增加了更精确和有用的错误提示信息，帮助快速定位问题。  
  Added more precise and useful error messages to help quickly locate issues.

- **AE嵌套检测增强 / Enhanced AE Nesting Detection**  
  - 增加自复制检测功能
  - 显示物品命名空间信息
  - 提升检测准确性
  
  - Added self-replication detection
  - Display item namespace information
  - Improved detection accuracy

- **默认状态优化 / Default State Optimization**  
  输入、输出仓室现默认为开启工作状态，减少配置步骤。  
  Input and output hatches now default to enabled working state, reducing configuration steps.

## 整合包更新 / Modpack Updates
- **任务系统完善 / Quest System Improvements**  
  - 添加了新的任务内容
  - 修复了多个任务错误
  - 优化了任务流程体验
  
  - Added new quest content
  - Fixed multiple quest errors
  - Optimized quest flow experience

- **模组版本提升 / Mod Version Upgrades**  
  提升了多个核心模组的版本，带来性能和稳定性改进。  
  Upgraded versions of multiple core mods, bringing performance and stability improvements.

- **配方和翻译优化 / Recipe and Translation Optimization**  
  - 修复了配方冲突问题
  - 修正了部分翻译错误
  - 提升了本地化体验
  
  - Fixed recipe conflicts
  - Corrected translation errors
  - Improved localization experience

---
**升级提醒：由于管道系统和结构的变更，建议升级后检查相关设施并根据需要重新配置！**  
**Upgrade Reminder: Due to pipeline system and structural changes, it's recommended to check related facilities and reconfigure as needed after upgrading!**