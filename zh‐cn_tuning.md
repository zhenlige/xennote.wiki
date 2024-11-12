**调律（tuning）**<!---->是将纯律音高映射到调整后大小的函数$`f:ℚ_+\rightarrowℝ`$<!--GayHub特色，不支持mathbb，只能直接打了-->。在此mod中，纯律音高用相对于参考音高（即源文件音高，原版资源包约为370Hz）的频率比表示，调律后音程用频率比的对数表示。

**规则调律（regular tuning）**<!---->是满足可乘性的调律，能确保相同音程保持相同。此mod目前支持的调律均为规则调律。

参见：[Xenharmonic Wiki的介绍（英语）](https://en.xen.wiki/w/Tuning_map)

目前支持3大类调律：
* [纯律](https://en.xen.wiki/w/Just_intonation)及其拉伸：不改变频率比（即$`f(x)=\ln\ x`$），或整体拉伸。
* [平均律](https://en.xen.wiki/w/Equal-step_tuning)：将频率比进行质因数分解，将每个质因数映射到平均律中最接近的音程，然后重新组合，再进行拉伸。注意：这种方式得到的音程可能与直接取整映射的结果大相径庭。
  * 例如：19平均律（`ede`值为$`\frac{19}{\ln\ 2}`$，双精度浮点数表示为`27.411205776890306`）下256/243的映射：
    1. 质因数分解：$`\frac{256}{243}=2^8\times3^{-5}`$；
    2. 映射每个质因数：
      * 2：$`19\times\log_22=19`$，映射为19\\19；
      * 3：$`19\times\log_23\approx30.1143\approx30`$，映射为30\\19；
    3. 重新组合：$`8\times19-5\times30=2`$，结果为2\\19。
  * 对比直接取整映射：$`19\times\log_2\frac{256}{243}\approx1.4286\approx1`$，映射为1\\19。
* 质数映射：指定一部分质数，将频率比中相应的质因数映射到该调律中的大小（不进行拉伸），未指定的质因数保持原有大小或等比拉伸。
  * 例如：1/4音差中庸全音律下11/6的映射
    1. 质因数分解：$`\frac{11}{6}=2^{-1}\times3^{-1}\times11`$
    2. 映射质因数（为简便起见，映射后的音程大小仍使用频率比表示）：$`2\rightarrow2, 3\rightarrow2\times\root4\of5`$
    3. 未指定的质因数保持不变：$`11\rightarrow11`$
    4. 重新组合：$`2^{-1}\times(2\times\root4\of5)^{-1}\times11=\frac{11}{4\times\root4\of5}`$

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
* `septQcomMeantone`：1/4音差中庸全音律，增加了[7限映射](https://en.xen.wiki/Septimal_meantone)，将7/4映射到增六度。