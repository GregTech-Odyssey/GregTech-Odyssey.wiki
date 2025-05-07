# 性能与优化
### 无以伦比，断档式的AE性能
![image](https://github.com/user-attachments/assets/c31c543f-b58c-40ea-9e9a-4b71bd4d71f2)
![image](https://github.com/user-attachments/assets/13746a81-b928-4013-b950-1d0c9b022a94)
![image](https://github.com/user-attachments/assets/601d2a32-4438-4cf1-b9bd-fc20121cb32b)

***

超级分子装配式，合成样板仓：让摒弃AE的分子装配室，让AE的合成以**INT*N**并行运行(N=AE并行数)！
### 无以伦比，的GT机器性能
![image](https://github.com/user-attachments/assets/5e0c568a-3664-495d-bdd3-da13af78f3a0)

批处理可以极大地节省TPS，并行逻辑在此整合包也被重写，每次合成的计算由4次下降到1次
更多批处理教程查看[ChangeLog-0.0.8](https://github.com/GregTech-Odyssey/GregTech-Odyssey/wiki/ChangeLog-0.0.8)

***

### 无以伦比的大数值，全部超越INT
![image](https://github.com/user-attachments/assets/034b8b57-b6f2-4840-aff7-dffbe8decd71)

***

### 无以伦比的机器效率，批处理，超过INT的并行
1个并行，批处理关闭：
![image](https://github.com/user-attachments/assets/f48f4d49-8509-4928-b4f6-f4be48be4e5b)

1个并行，批处理开启：
![image](https://github.com/user-attachments/assets/3c283662-d691-40ae-9638-ba2978ad09b8)

***

### 批处理甚至小机器也有！

![image](https://github.com/user-attachments/assets/82b443d7-0c7b-443a-bbdd-1c0c72e9af57)

这个小研磨机太厉害了！在7tick内输出8石头粉！

***

### 调整超频

![image](https://github.com/user-attachments/assets/5d52ff3d-4818-4ad4-8974-7cc85ed87084)

这个选项运行你调节机器超频后的时间，在功率不变的情况下，会被补偿为并行，平均处理的配方速度会有一小部分增长！

### 机器结构检测优化与超大规模机器

![image](https://github.com/user-attachments/assets/0c3c4457-e710-43f2-8ebd-3eb5da45d275)
![image](https://github.com/user-attachments/assets/f2d2c968-7437-4c40-9dea-f9ec52bf4132)

对于很多数量大的超大规模结构，不再会有结构检测影响性能，我们在优化的基础上加入了手动结构检测模式

# 游戏内容与系统修改
### 线程仓

![image](https://github.com/user-attachments/assets/6fccbb8f-717b-40fd-9f37-92f922cea913)

线程仓允许你拥有多个线程在同一台机器执行不同的配方，每多N个线程，你的并行数量(理论)会翻为原来的N倍


***

### 重写的样板总成

![image](https://github.com/user-attachments/assets/9fcd5efc-3b98-4764-a4d7-744d7d3b925f)

完全重写的样板总成，搭配完全优化的配方处理系统，让我们实现了每一个样板的物品和流体和其他物品都有其独立的空间！是的，每一个样板都有其独立空间，他们相互**完全**隔离

***

### 全流程，完整电压的GT体验

![image](https://github.com/user-attachments/assets/97c721ef-f987-4a18-9c49-ffca2c451d8c)

此整合包将会提供完整的LV-MAX内容，不必多说

***

# 模组整合与兼容性
### 使用大量mixin对数十个模组整合

无敌快速加载的EMI系统，不用再等着物品栏左下角的Baking...了
完全优化的Ender io管道性能，是原来的至少3倍速度
完全加入的魔法模组，例如Ars_nouveau,他的破坏法术甚至可以进行连锁挖矿

***

### 魔法支线对主线的帮助

![image](https://github.com/user-attachments/assets/848f528a-90db-48a6-99d2-3d810da53f44)

升级组件，允许使用魔法的方式对机器加速

![image](https://github.com/user-attachments/assets/3e9e30f3-ae2e-4504-a016-d60bf3a426f5)

监工可乐，让你再机器上跳来跳去的朋友有用！


***


# BUG修复与稳定性
### 修复大量原本模组的问题和性能问题

太多了懒得写了