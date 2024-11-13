## 新内容
### 调律参数
格式为以下之一（所有双精度浮点数允许使用分数形式，如`0.5`可表示为`1/2`）：
* 一个双精度浮点数，表示将频率比为自然常数e≈2.718281828459045的音程等分为指定份数，如：`17.3123`
* <code>*a*ed*b*</code>，其中a和b为两个双精度浮点数，表示将频率比为b的音程等分为a份，如：`12ed2`，其中b可用以下文本代替：
  * `o`或`O`，表示2/1，如：`12edo`（相当于`12ed2`）
  * `t`或`T`，表示3/1，如：`13edt`（相当于`13ed3`）
  * `f`或`F`，表示3/2，如：`9edf`（相当于`9ed3/2`）
  * `e`或`E`，表示自然常数，如：`17.3123ede`（相当于`17.3123`）
  * `phi`或`Phi`，表示黄金分割比，如：`25edphi`
* 调律名称，包括由`/tuning create`创建的调律和以下内置调律：
  * `ji`：纯律
  * `qcomMeantone`：[1/4音差中庸全音律](https://en.xen.wiki/w/Quarter-comma_meantone)
  * `septQcomMeantone`：1/4音差中庸全音律，额外将7/4映射到增六度
* [NBT](zh_cn_tuning#nbt格式)

### `/tuning`
语法：
* `/tuning set <from> <tuning>`
  * 将`from`位置的微分音音符盒设置为调律`tuning`。
* `/tuning set <from> <to> <tuning>`
  * 将坐标`from`和`to`围成的长方体区域内的微分音音符盒设置为调律`tuning`。
* `/tuning create <id> <tuning>`
  * 创建名称为`id`，值为`tuning`的世界调律。
* `/tuning remove <id> <tuning>`
  * 删除名称为`id`的世界调律。
* `/tuning show <tuning>`
  * 显示调律`tuning`的SNBT表示。
* `/tuning showall`
  * 显示所有世界调律的SNBT表示。