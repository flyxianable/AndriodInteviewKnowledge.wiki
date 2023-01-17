Welcome to the andriodInteviewKnowledge wiki!

## 一、Android知识

### 1、Android知识脑图：

https://shimo.im/docs/QdyGqGHXX8PyQ8pw/read

### 2、Activity生命周期

https://github.com/flyxianable/androidLifeCycle/wiki

### 3、Service的生命周期

https://github.com/flyxianable/AndriodInteviewKnowledge/wiki/Service%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F

### 4、Fragment的生命周期

https://github.com/flyxianable/AndriodInteviewKnowledge/wiki/Fragment%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F

### 5、Android事件分发

https://github.com/flyxianable/study-AnroidEventDispatch/wiki

### 6、Android架构：MVC、MVP、MVVM

https://github.com/flyxianable/AndriodInteviewKnowledge/wiki/MVC%5CMVP%5CMVVM

### 7、Handler机制

https://github.com/flyxianable/AndroidHandler/wiki

### 8、webview漏洞

https://github.com/flyxianable/androidWebview/wiki/webview%E5%AE%89%E5%85%A8%E9%97%AE%E9%A2%98%E5%A4%84%E7%90%86

### 9、java设计模式

https://github.com/flyxianable/javaDesignMode/wiki

### 10、kotlin

https://developer.android.com/kotlin/learn

### 11、jetpack compose

https://github.com/flyxianable/study_jetpack

#### 布局：（类似flutter的布局方式）

https://developer.android.com/jetpack/compose/tutorial?hl=zh-cn

### 12、flutter

https://github.com/flyxianable/study-flutter/wiki

### 13、直播技术

https://github.com/flyxianable/AndriodInteviewKnowledge/wiki/%E7%9B%B4%E6%92%AD%E6%8A%80%E6%9C%AF

#### （1）播放器选型：

ijkplayer与exoplayer播放器的对比

https://github.com/flyxianable/AndriodInteviewKnowledge/wiki/ijkplayer%E4%BC%98%E7%82%B9

ijkplayer是Android和iOS平台都支持，ExoPlayer只支持Android

ijkplayer支持的流媒体格式更多。

####（2）流媒体协议

    【点播协议】 直播回看使用HLS （m3u8），比mp4启播速度快

    原因：m3u8下载完一个切片就可以播放，之后连续下载切片地址播放就可以了。
         mp4格式，ftyp与moov box需同时加载完成后，并下载部分mdat box的帧数据后，才能开始播放。

     【直播协议】RTMP：Real Time Messaging Protocol。延时低 1～3s
                    把数据信息拆分成一个个小信息块（Chunk）传输

               HLS：延时比RTMP高，5～20s
                    延时主要是服务器切片时间，客户端下载索引和切片视频的时间
                    直播中索引是动态更新的，客户端要重复下载，


（3）WebSocket消息

   https://www.jianshu.com/p/6ff879706d9c

  使用WebSocket原因：http只能轮询，效率低下
  服务器可以主动向客户端推送信息，客户端也可以主动向服务器发送信息，是真正的双向平等对话，属于[“服务器推送技术”]的一种。

  原生类WebSocketClient，接收消息：回调onMessage，发送消息：send方法

 【封装类】WebSocketManager

  （3.1）发送消息WebSocketManager.getInstance().sendMessage
  （3.2）消息通过handler进行分发
  （3.3）消息接收：WebSocketManager的onPacketReceived回调方法
  

（4）主播端和观看端的消息协议：用于解析公告、主播直播间状态变化等；

（5）用户状态：游客、登录用户

（6）直播间状态：直播和回放

 (5)直播功能：直播列表（预报、直播中、回看）；直播间（直播流展示、主播信息、直播间信息、弹幕、点赞及点赞动画，关注、举报）；购物车列表、优惠券列表


  

## 二、平台

### 1、crash收集

#### （1）崩溃收集平台

京东：鹰眼

国内：腾讯的bugly  地址： https://bugly.qq.com/

国外：Firebase Crashlytics 地址：https://firebase.google.com/products/crashlytics?hl=zh-cn

####（2）崩溃率指标：

 toC的app端：万分之5以下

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

              从哪个页面挑战到哪个页面等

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

        

### 2、推送平台：

京东：jdpush
国内：个推、极光、华为push
国外：Firebase Cloud Messaging

### 3、性能监控

京东：shooter
国内：
国外：Firebase Performance Monitoring  地址：https://firebase.google.com/products/performance?hl=zh-cn

### 4、app应用统计平台

京东：阿凡达平台-用户数据
国内：百度mtj.baidu.com；友盟
国外：Google Analytics

### 5、埋点：
京东：子午线
国内：神策
国外：

### 6、组件化
京东：Aura
国内：ARoute

### 7、自动化测试
国内：云测、testin


## 三、Android实例

### 1、网络请求架构

https://github.com/flyxianable/AndroidNetWorkCommon

### 2、webview封装

https://github.com/flyxianable/androidWebview

### 3、图片上传

https://github.com/flyxianable/androidImageUpload

### 4、NFC

https://github.com/flyxianable/androidNFC

### 5、蓝牙

https://github.com/flyxianable/androidBluetooth

### 6、带事件拦截并支持左右滑动的ViewPager（左右滑动页面，同时拦截上下滑动事件）

https://github.com/flyxianable/lybLiveViewPager

### 7、短信拦截（google api）

https://github.com/flyxianable/google-sms-retriever

### 8、flutter（github客户端）

https://github.com/flyxianable/gsy_github_lyb_demo

## 四、开发一个app涉及的技术

1、选择技术栈：Android原生、Flutter
   交互复杂的页面还是建议用Android原生开发
   Flutter可根据团队技术力量综合考虑；

2、hybird混合开发：使用频率低，交互少的可以考虑使用H5开发。

3、网络请求框架：RxJava + OkHttp / Retrofit

4、开发模式： MVC / MVP / MVVM

5、组件化方案

（1）基础和公共功能放入base组件
（2）相对独立的功能模块形成一个独立的组件
（3）组件构建后上传到私有maven平台，形成依赖地址
（4）组件之间使用ARoute之间进行调用
 (5)使用壳工程对各组件进行依赖。

6、本地数据存储方案：SharePreference 、 sqlLite数据库

7、图片/：Glide

  动画加载：Glide、APGN、SVGA

8、推送方案

国内：个推、极光、华为push

国外：Firebase Cloud Messaging

9、crash收集

国内：腾讯的bugly 

国外：Firebase Crashlytics

10、用户数据统计

国内：百度mtj.baidu.com；友盟

国外：Google Analytics

11、埋点 ： 神策等

12、代码管理、分支管理、codeReview
