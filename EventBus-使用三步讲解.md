[GitHub地址](https://github.com/greenrobot/EventBus)

**第一步：添加gradle依赖**
```
implementation 'org.greenrobot:eventbus:3.1.1'
```

**第二步：新建Event类**
```
public class MessageEvent {
 
    public final String message;
 
    public MessageEvent(String message) {
        this.message = message;
    }
}
```

**第三步：在Activity使用**

在发送Event的Avtivity添加 `post`或 `postSticky` ，在接收Event的Activity注册

```java

/**
* 接收Event的组件
*/

@Override
public void onStart() {
    super.onStart();
    EventBus.getDefault().register(this);
}
 
@Subscribe(threadMode = ThreadMode.MAIN)
public void onMessageEvent(MessageEvent event) {
    Toast.makeText(getActivity(), event.message, Toast.LENGTH_SHORT).show();
}


//若发送Event之前，接收Event的组件还没有注册，就需要使用`sticky = true`方法进行黏贴
//@Subscribe(threadMode = ThreadMode.MAIN, sticky = true)
//public void onMessageEvent(MessageEvent event) {
//    Toast.makeText(getActivity(), event.message, Toast.LENGTH_SHORT).show();
//}

@Override
public void onStop() {
    EventBus.getDefault().unregister(this);
    super.onStop();
}
```

```java
/**
* 发送Event的组件
*/

EventBus.getDefault().post(new MessageEvent("Hello everyone!"));

//若发送Event之前，接收Event的组件还没有注册，就需要使用postSticky方法进行黏贴
EventBus.getDefault().postSticky(new MessageEvent("Hello everyone!"));

```

**备注：四种线程模型**

    POSTING (默认)  表示事件处理函数的线程跟发布事件的线程在同一个线程。

    MAIN            表示事件处理函数的线程在主线程(UI)线程，因此在这里不能进行耗时操作。

    BACKGROUND      表示事件处理函数的线程在后台线程，因此不能进行UI操作。
                    如果发布事件的线程是主线程(UI线程)，那么事件处理函数将会开启一个后台线程；
                    如果果发布事件的线程是在后台线程，那么事件处理函数就使用该线程。

    ASYNC           表示无论事件发布的线程是哪一个，事件处理函数始终会新建一个子线程运行，同样不能进行UI操作。