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
* 微分音音符盒合成配方中，上方3个红石粉，下方2个红石粉，对应顶面纹理中间距之比为3∶2的两组等距平行线段。
  * 这两组线段象征性地代表泛音列的频谱，或单音的周期。泛音列是音乐的数学理论基础。
  * [3∶2](https://en.xen.wiki/w/3/2)是纯五度在纯律中的频率比。纯五度是音乐中一个重要的音程，是自然音阶的生成元，也是很多和弦中五音相对于根音的音程。
  * ~实际上3∶2源于作者的一段感情往事。作者初中时开始暗恋本班一位女同学，她的学号与作者本人的学号恰好构成3∶2的关系。微分音音符盒顶面的第一版纹理绘制于暗恋期间，当时作者计划在未来与该女同学成立“3∶2工作室”，然而后来表白被拒，计划不了了之。（不要在本项目的issues和discussions中讨论此事）~