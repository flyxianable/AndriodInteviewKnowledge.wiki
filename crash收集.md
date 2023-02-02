1、crash收集
（1）崩溃收集平台
京东：鹰眼

国内：腾讯的bugly 地址： https://bugly.qq.com/

国外：Firebase Crashlytics 地址：https://firebase.google.com/products/crashlytics?hl=zh-cn

####（2）崩溃率指标：

toC的app端：千分之1以下

####（3）崩溃的解决

[3.1] 崩溃堆栈对崩溃发生的代码位置进行分析

    a、崩溃出现在自己的代码里

       查找自身代码逻辑

    b、崩溃出现在三方的代码里

      三方官网查看版本更新和适配记录，如有，则更新最新版本；如没有，留言反馈。

    c、崩溃出现在android系统代码里

      去官方或技术论坛查找兼容或解决方法
      https://developer.android.com/about/versions/12/feedback?hl=zh-cn
      stackoverflow

[3.2] 找共性，看是否是适配问题

  Android版本、机型、品牌、cpu架构（so包报错）等 

 【cpu架构介绍】

   armeabi-v7a: 第7代及以上的 ARM 处理器。2011年15月以后的生产的大部分Android设备都使用它.

   arm64-v8a: 第8代、64位ARM处理器，很少设备，三星 Galaxy S6是其中之一。

   armeabi: 第5代、第6代的ARM处理器，早期的手机用的比较多。

   x86: 平板、模拟器用得比较多。

   x86_64: 64位的平板。

[3.3] 崩溃时的环境分析

   [3.3.1] 手机崩溃时的内存情况

   [3.3.2] 运行栈情况 

   [3.3.3] 从哪个页面挑战到哪个页面等

[3.4] 常见Android崩溃问题

   参考：https://developer.android.com/games/optimize/crash?hl=zh-cn

        https://blog.csdn.net/u011489043/article/details/88351299

        https://developer.aliyun.com/article/593274

   a、空指针异常 （null 指针异常是 Google Play 上应用崩溃的最大原因）

      增加空指针检查

   b、数组越界
    
      逻辑优化

   c、内存溢出：OutOfMemoryError

     查找内存泄漏点并解决

   d、ConcurrentModificationException

     该异常表示迭代器迭代过程中，迭代的对象发生了改变，如数据项增加或删除。

   e、IllegalArgumentException

     具体问题具体分析查找原因

   f、IllegalStateException

     具体问题具体分析查找原因

   g、Resources$NotFoundException

      该异常表示找不到字符串资源 ID，检查引用的字符串资源 ID 是否在 R.java 文件中定义，或者检查传递的 ID 参数是否正确。

      这种报错通常是因为将 int 等整型变量作为了参数传给了 View.setText() 调用，
    
   h、权限关闭导致的崩溃

      动态申请权限 

   i、ActivityNotFoundException

     Intent里传递的URL不是以“http”开头的

     手机没有安装第三方的app，找不到对应的activity

   j、依赖版本问题

    NoClassDefFoundError、NoSuchFieldError、NoSuchMethodError
    
    依赖包版本冲突造成自动打包成高版本，低版本api被调用报错。

   解决：在开发阶段统一版本，并进行版本检查。