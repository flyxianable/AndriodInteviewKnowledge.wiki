参考：https://juejin.cn/post/6844903613861462030

# 一、不同模块是id冲突问题

## R.java介绍

文件是 aapt 打包资源文件时生成的。

### 组件 module 中的静态变量并没有被赋予final属性。

对应文件位置为：/build/generated/source/r/debug/包名/R.java。

新gradle版本：build\intermediates\runtime_symbol_list\debug/R.txt

每个资源项名称都分配了一个id，id值是一个四字节无符号整数，格式：0xpptteeee，

p代表的是package，t代表的是type，e代表的是entry，最高字节代表Package ID，次高字节代表Type ID，后面两个字节代表Entry ID。

#### 【例如】

【lib工程】

布局textview ID：

int id tvLib1 0x7f0801bb

【主工程】

引用到主工程后会重新分配id：

int id tvLib1 0x7f080194

### 【Package ID】

一个命名空间，限定资源的来源。Android系统当前定义了两个资源命令空间，
其中一个系统资源命令空间，它的Package ID等于0x01，另外一个是应用程序资源命令空间，它的Package ID等于0x7f。
所有位于[0x01, 0x7f]之间的Package ID都是合法的，而在这个范围之外的都是非法的Package ID。

### 【Type ID】

资源的类型ID。资源的类型有animator、anim、color、drawable、layout、menu、raw、string和xml等等若干种，每一种都会被赋予一个ID。

### 【Entry ID】

每一个资源在其所属的资源类型中所出现的次序。注意，不同类型的资源的Entry ID有可能是相同的，但是由于它们的类型不同，我们仍然可以通过其资源ID来区别开来。

当各个组件 module 被汇总到 app module时，也就是编译初期解析资源阶段，会检测所有的R.java文件，然后通过合并，最终生成唯一的一份R.java资源文件。

### 总结：

  不同模块编译成aar时有一个不为final的id，当被引用到主工程编译时，aapt会重新分配id。

  所以即便不同的模块在编译成aar有相同的id，引用到主工程后因为aapt会重新分配id，所以不存在冲突的问题。



