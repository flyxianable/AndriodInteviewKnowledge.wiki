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

### 9、组件化

https://github.com/flyxianable/AndriodInteviewKnowledge/wiki/%E7%BB%84%E4%BB%B6%E5%8C%96%E6%A8%A1%E5%9D%97%E8%B5%84%E6%BA%90id%E9%97%AE%E9%A2%98

### 10、java设计模式

https://github.com/flyxianable/javaDesignMode/wiki

### 10、kotlin

https://developer.android.com/kotlin/learn

### 11、jetpack compose

https://github.com/flyxianable/study_jetpack

#### 布局：（类似flutter的布局方式）

https://developer.android.com/jetpack/compose/tutorial?hl=zh-cn

### 12、flutter

https://github.com/flyxianable/study-flutter/wiki

二、项目技术或架构

1、Netty+Tcp网络架构

https://github.com/flyxianable/AndriodInteviewKnowledge/wiki/Netty-Tcp%E6%A1%86%E6%9E%B6%E4%BB%8B%E7%BB%8D

### 2、直播技术

https://github.com/flyxianable/AndriodInteviewKnowledge/wiki/%E7%9B%B4%E6%92%AD%E6%8A%80%E6%9C%AF 

## 三、项目使用的平台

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
国内：ARouter

### 7、自动化测试
国内：云测、testin


## 四、项目封装的Android组件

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

## 五、开发一个app涉及的技术汇总

1、选择技术栈：

   Android原生、Flutter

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
