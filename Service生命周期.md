https://blog.csdn.net/chuhe1989/article/details/104385096

## 一、startService()方式启动service

### 1、启动startService ： 

onCreate()--> onStartCommand()

### 2、关闭stopService ：  

onDestroy()

多次在调用startService(),onCreate()方法也只会被调用一次，而onStartCommand()会被多次调用

当我们调用stopService()的时候，onDestroy()就会被调用，从而销毁服务。

## 二、bindService()方式绑定service

### 1、bindService绑定 : 

 onCreate()-->onBind()

### 2、unbindService解绑: 

unBind()-->onDestroy() 
