# [Version 0.2.0] - 2025.5.15

> **⚠️ 重要提示 / Important Notice:**
> 
> **多方块结构方向调整 / Multiblock structure direction adjustments**  
> **调整了部分多方块可以摆放的方向，使其更符合逻辑，部分过去成型的多方块结构会失效。**  
> **The placement directions of some multiblock structures have been adjusted to be more logical. Some previously formed multiblock structures will no longer work.**

## 修复 / Fixed
- **器官修改系统 / Organ Modification System**  
  修复了器官修改不生效的问题。  
  Fixed issues where organ modifications weren't taking effect properly.

- **机器并行处理 / Machine Parallel Processing**  
  修复了机器并行运行与物品堆积的问题。  
  Fixed issues with parallel processing and item accumulation in machines.

- **并发处理错误 / Concurrency Issues**  
  修复了并发导致的吞材料问题。  
  Fixed material consumption issues caused by concurrency problems.

## 优化 / Optimizations
- **AE系统性能提升 / AE System Performance Boost**  
  优化了AE大量物品插入和取出的性能，提高至少五倍的处理速度。  
  Optimized the performance of mass item insertion and extraction in AE systems, achieving at least a 5x speed improvement.

- **配方搜索优化 / Recipe Search Optimization**  
  使用非异步recipe搜索以减少多机器适配和维护的工作量。经过优化的非异步搜索保证了更好的稳定性，同时性能仍堪比异步recipe搜索，可以看最下方的配图。
  Implemented optimized synchronous recipe search to reduce adaptation and maintenance work across multiple machines. The optimized synchronous search ensures better stability while maintaining performance comparable to asynchronous recipe search.You can see the accompanying picture at the bottom

## 新增 / Added
- **魔法大机器配方 / Magic Machine Recipes**  
  补充了魔法大型机器的配方。  
  Added missing recipes for large magical machines.

## 移除 / Removed
- **异步搜索功能 / Asynchronous Search**  
  删除了异步搜索功能以提高稳定性。  
  Removed asynchronous search functionality to improve stability.

## 调整 / Tweaks
- **多方块结构方向 / Multiblock Structure Directions**  
  调整了部分多方块结构可摆放的方向，使其更符合逻辑。这可能导致部分已建造的结构失效。  
  Adjusted the placement directions of some multiblock structures to be more logical. This may cause some existing structures to stop working.

![image](https://github.com/user-attachments/assets/c68c21cc-25c9-44fc-8ab4-afddd56b0381)
![image](https://github.com/user-attachments/assets/8e654dc1-1ed5-4fc6-99ab-c5df2074184c)
![image](https://github.com/user-attachments/assets/2b7a8d62-e768-47eb-a6a0-cb8c3241d6b5)
![image](https://github.com/user-attachments/assets/d01b3960-6cda-4234-aebb-36b03e4acdbf)



