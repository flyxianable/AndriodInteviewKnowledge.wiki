https://www.jianshu.com/p/70d7bfae18f3

![image](https://user-images.githubusercontent.com/2321886/212030467-18d4b3f5-ee25-41c5-901f-90ba90d83916.png)

onAttach() 在Fragment 和 Activity 建立关联是调用（Activity 传递到此方法内）

onCreateView() 当Fragment 创建视图时调用

onActivityCreated() 在相关联的 Activity 的 onCreate() 方法已返回时调用。

onDestroyView() 当Fragment中的视图被移除时调用

onDetach() 当Fragment 和 Activity 取消关联时调用。


![image](https://user-images.githubusercontent.com/2321886/212030596-5c016037-330b-4298-a4d5-cc14a4eb725b.png)

是否可见：setUserVisibleHint(boolean isVisibleToUser) 

启    动：onAttach -> onCreate -> onCreateView -> onActivityCreated -> onStart -> onResume  

进入后台：onPause -> onStop

回到前台：onStart -> onResume

关   闭：onPause ->  onStop ->  onDestroyView ->  onDestroy -> 
