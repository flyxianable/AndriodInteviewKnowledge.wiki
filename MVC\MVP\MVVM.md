## 一、MVC （ Model View Control ）

Model：代表我们的数据模型，管理数据状态，比如Android项目中Java Bean。

View：视图，即呈现给用户的UI，xml布局

Controller：控制者，负责处理用户与app之间的交互，包含业务逻辑。所以Controller是Model与View的中介，比如Android项目中Activity和Fragment。

MVC，Model View Controller，是软件架构中最常见的一种框架。简单来说就是通过controller的控制去操作model层的数据，并且返回给view层展示，具体见下图：

![image](https://user-images.githubusercontent.com/2321886/212002518-83d60ead-4669-4c2d-8f84-7e4f8e2d6635.png)

### 【缺点】

Activity和Fragment即是view层又是Control层，耦合且过于庞大。


## 二、MVP（ Model View Presenter）

https://www.jianshu.com/p/a8b03ba2b146

Model：代表我们的数据模型，管理数据状态。

View：视图，即呈现给用户的UI，并且负责与客户进行交互。比如我们的XML/Activity/Fragment。

Presenter：主持者，Presenter通过View接收用户的输入，然后在Model的帮助下处理用户的数据并将结果传递回View。

Presenter通过接口与View进行通信。接口在presenter类中定义，它传递所需的数据。

Activity/Fragment 及其他View视图组件实现此接口获得他们想要的数据并呈现数据。


1.View接受用户的请求，然后将请求传递给Presenter。

2.Presenter进行业务逻辑处理，修改Model。

3.Presenter通知View去更新界面显示。

![image](https://user-images.githubusercontent.com/2321886/212004768-000c000f-dfa7-4949-b619-890286409521.png)

### 【优点】

将View与Model解耦，方便进行单元测试。

Presenter层可通过实现接口与View层通信从而避免Presenter层与View层耦合。

activity和fragment不再是controller层，而是纯粹的view层。

### 【缺点】

虽然是MVC模式的演变，但Presenter依旧很‘重’，很复杂


## 三、MVVM（ Model View ViewModel）

https://www.jianshu.com/p/54f82b17c4d3

1.View与ViewModel进行绑定，能够实现双向的交互。ViewModel数据改变时，View会相应变动UI，反之亦然。

2.ViewModel进行业务逻辑处理，通知Model去更新。

3.Model数据更新后，把新数据传递给ViewModel

![image](https://user-images.githubusercontent.com/2321886/212009390-9c4bf71e-4941-457c-9283-1024436a1f29.png)




