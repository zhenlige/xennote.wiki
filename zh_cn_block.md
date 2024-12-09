## 微分音音符盒
支持[微分音](https://en.xen.wiki)调律。

### 合成方式
![第一行3个红石粉，第二行居中放置一个原版音符盒，第三行两端2个红石粉](https://github.com/zhenlige/xennote/blob/main/recipe.png?raw=true)

方块实体格式：
* 父标签
  * [方块实体共通标签](https://zh.minecraft.wiki/w/方块实体数据格式)
  * <img src="https://zh.minecraft.wiki/images/Data_node_int.svg" width="16" alt="整型"> **p**：纯律音高的分子。
  * <img src="https://zh.minecraft.wiki/images/Data_node_int.svg" width="16" alt="整型"> **q**：纯律音高的分母。
  * **tuning**：调律信息，为下列之一：
    * <img src="https://zh.minecraft.wiki/images/Data_node_string.svg" width="16" alt="字符串"> 字符串，世界调律ID。
    * <img src="https://zh.minecraft.wiki/images/Data_node_structure.svg" width="16" alt="数据标签"> 调律的NBT表示。

## 你知道吗
* 微分音音符盒合成配方中，上方3个红石粉，下方2个红石粉，对应顶端纹理中间距之比为3∶2的两组等距平行线段。
  * 这两组线段象征性地代表泛音列的频谱，或单音的周期。泛音列是音乐的数学理论基础。
  * <span style="color:white">3∶2的比例关系源于作者的一段感情往事。</span>