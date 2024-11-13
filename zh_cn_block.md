## 微分音音符盒
支持[微分音](https://en.xen.wiki)调律。

参见：[Xenharmonic Wiki的介绍（英语）](https://en.xen.wiki/w/Tuning_map)

方块实体格式：
* 父标签
  * [方块实体共通标签](https://zh.minecraft.wiki/w/方块实体数据格式)
  * <img src="https://zh.minecraft.wiki/images/Data_node_int.svg" width="16" alt="整型"> **p**：纯律音高的分子。
  * <img src="https://zh.minecraft.wiki/images/Data_node_int.svg" width="16" alt="整型"> **q**：纯律音高的分母。
  * **tuning**：调律信息，为下列之一：
    * <img src="https://zh.minecraft.wiki/images/Data_node_string.svg" width="16" alt="字符串"> 字符串，世界调律名称。
    * <img src="https://zh.minecraft.wiki/images/Data_node_structure.svg" width="16" alt="数据标签"> 调律的NBT表示。