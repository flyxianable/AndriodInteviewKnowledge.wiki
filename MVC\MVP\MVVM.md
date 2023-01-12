## 一、MVC （ Model View Control ）

Model：代表我们的数据模型，管理数据状态，比如Android项目中Java Bean。

View：视图，即呈现给用户的UI，比如Android项目中的layout.xml文件、Activity和Fragment。

Controller：控制者，负责处理用户与app之间的交互，包含业务逻辑。所以Controller是Model与View的中介，比如Android项目中Activity和Fragment。

MVC，Model View Controller，是软件架构中最常见的一种框架。简单来说就是通过controller的控制去操作model层的数据，并且返回给view层展示，具体见下图：

![image](https://user-images.githubusercontent.com/2321886/212002518-83d60ead-4669-4c2d-8f84-7e4f8e2d6635.png)

### 【缺点】

Activity和Fragment作为Control过于庞大

## 二、MVP（ Model View Presenter）

Model：代表我们的数据模型，管理数据状态。

View：视图，即呈现给用户的UI，并且负责与客户进行交互。比如我们的XML/Activity/Fragment。

Presenter：主持者，Presenter通过View接收用户的输入，然后在Model的帮助下处理用户的数据并将结果传递回View。

Presenter通过接口与View进行通信。接口在presenter类中定义，它传递所需的数据。

Activity/Fragment 及其他View视图组件实现此接口获得他们想要的数据并呈现数据。


![image](https://user-images.githubusercontent.com/2321886/212004768-000c000f-dfa7-4949-b619-890286409521.png)






