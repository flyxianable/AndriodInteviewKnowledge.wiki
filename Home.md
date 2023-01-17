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

https://github.com/flyxianable/AndriodInteviewKnowledge/wiki/crash%E6%94%B6%E9%9B%86
     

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
