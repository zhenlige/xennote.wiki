## 相对音高
**相对音高**指绝对音高（频率）与参考音高之间的音程，命令`/playsound`的音调参数即为相对音高。参考音高指资源包中音频素材的音高，原版资源包下多数乐器为370Hz（[F♯4\\12](https://www.yacavone.net/xen-calc/?q=F%E2%99%AF%5C12)），详见[Minecraft Wiki](https://zh.minecraft.wiki/w/%E9%9F%B3%E7%AC%A6%E7%9B%92#乐器)。

微分音音符盒的音高由纯律相对音高和调律确定。在内部代码中，纯律的相对音高用原始比值表示，调律后的相对音高用自然对数值表示。

## 调律
**调律（tuning）**<!---->是将纯律相对音高映射到调律后相对音高的函数$`f:ℚ_+\rightarrowℝ`$<!--GayHub特色，不支持mathbb，只能直接打了-->。**规则调律（regular tuning）**<!---->是满足可乘性的调律，即$`f(xy)=f(x)+f(y)`$，相同音程保持相同。[良律（well temperament）](https://en.xen.wiki/w/Well_temperament)一般不是规则调律。除一种[特殊情况](#特殊情况)外，此mod目前支持的调律均为规则调律。

参见：Xenharmonic Wiki：[调律系统](https://en.xen.wiki/w/Tuning_system)、[调律映射](https://en.xen.wiki/w/Tuning_map)（英语）

此mod目前支持以下3大类调律。
### [纯律](https://en.xen.wiki/w/Just_intonation)及其拉伸
不改变频率比（即$`f(x)=\ln\ x`$），或整体拉伸。

### [平均律](https://en.xen.wiki/w/Equal-step_tuning)
将频率比进行质因数分解，将每个质因数映射到平均律中最接近的音程，然后重新组合，再进行拉伸。注意：这种方式得到的音程可能与直接取整映射的结果大相径庭。
例如：19平均律（`ede`值为$`\frac{19}{\ln\ 2}`$，双精度浮点数表示为`27.411205776890306`）下256/243的映射：
1. 质因数分解：$`\frac{256}{243}=2^8\times3^{-5}`$；
2. 映射每个质因数：
  * 2：$`19\times\log_22=19`$，映射为19\\19；
  * 3：$`19\times\log_23\approx30.1143\approx30`$，映射为30\\19；
3. 重新组合：$`8\times19-5\times30=2`$，结果为2\\19。

对比直接取整映射：$`19\times\log_2\frac{256}{243}\approx1.4286\approx1`$，映射为1\\19。

### 质数映射
指定一部分质数，将频率比中相应的质因数映射到该调律中的大小（不进行拉伸），未指定的质因数保持原有大小或等比拉伸。
* 例如：1/4音差中庸全音律下11/6的映射
  1. 质因数分解：$`\frac{11}{6}=2^{-1}\times3^{-1}\times11`$
  2. 映射质因数（为简便起见，映射后的音程大小仍使用频率比表示）：$`2\rightarrow2, 3\rightarrow2\times\root4\of5`$
  3. 未指定的质因数保持不变：$`11\rightarrow11`$
  4. 重新组合：$`2^{-1}\times(2\times\root4\of5)^{-1}\times11=\frac{11}{4\times\root4\of5}`$

#### 特殊情况
此mod在技术上并未限制将合数指定为质数映射的“质数”，因此可以实现某些包含非质数生成元的[子群](https://en.xen.wiki/w/Just_intonation_subgroup)的调律。mod会尝试尽可能多地映射纯律音高中的“质数”因数。

例如：将4指定为映射的“质数”，则4/1、4/3等音高受影响，8/1视为4×2，2/1、3/2等不受影响。

由于此mod底层使用哈希表存储质数映射，若将不互质的多个整数指定为映射的“质数”，结果可能不确定。例如：同时映射4和6，则12可能视为4×3或6×2。

**注意：此特性可能在未来版本移除，请谨慎使用。**

## 拉伸
拉伸（streching）指将频率比代入幂函数$`y=x^\alpha`$，或对数值代入线性函数$`y=\alpha x`$重新调整。在本wiki中，α称为拉伸比。

## NBT格式
* 调律共通标签：
  * <img src="https://zh.minecraft.wiki/images/Data_node_structure.svg" width="16" alt="复合标签"> 父标签
    * <img src="https://zh.minecraft.wiki/images/Data_node_string.svg" width="16" alt="字符串"> **type**：调律类型：
      * 纯律及其拉伸：`ji`
      * 平均律：`equal`
      * 质因数映射：`primeMap`
    * <img src="https://zh.minecraft.wiki/images/Data_node_double.svg" width="16" alt="双精度浮点数"> **stretch**（可选）：拉伸比，默认为1（即不拉伸）。
* 平均律：
  * <img src="https://zh.minecraft.wiki/images/Data_node_structure.svg" width="16" alt="复合标签"> 父标签
    * <img src="https://zh.minecraft.wiki/images/Data_node_double.svg" width="16" alt="双精度浮点数"> **ede**：将频率比为自然底数$`\mathrm{e}\approx2.7183`$的音程等分的份数，允许非整数值。
* 质数映射：
  * <img src="https://zh.minecraft.wiki/images/Data_node_structure.svg" width="16" alt="复合标签"> 父标签
    * <img src="https://zh.minecraft.wiki/images/Data_node_list.svg" width="16" alt="列表"> **primeMap**：质数映射列表。
      * <img src="https://zh.minecraft.wiki/images/Data_node_structure.svg" width="16" alt="复合标签">：一个质数的映射。
        * <img src="https://zh.minecraft.wiki/images/Data_node_double.svg" width="16" alt="整型"> **prime**：待映射的质数。
        * <img src="https://zh.minecraft.wiki/images/Data_node_double.svg" width="16" alt="双精度浮点数"> **mapTo**：映射后的音程大小。

## 内置调律
此mod内置以下调律：
* `ji`：纯律；
* `qcomMeantone`：[1/4音差中庸全音律](https://en.xen.wiki/w/Quarter-comma_meantone)；
* `septQcomMeantone`：1/4音差中庸全音律，增加了[7限映射](https://en.xen.wiki/Septimal_meantone)，将7/4映射到增六度；
* `argent`：[白银调律](https://en.xen.wiki/w/Logarithmic_approximants#Argent_temperament)；
* `argentHemi5ths`：白银调律下的[hemififths律制](https://en.xen.wiki/w/Hemififths)。