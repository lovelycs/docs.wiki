**【参考】**

https://github.com/AlanZhang001/H5CallUpNative

http://blog.csdn.net/u013152587/article/details/71374706

http://junshengluo.com/2016/11/30/android-5-%E6%8E%A2%E7%A9%B6%20Android%20%20apk%20%E5%AE%89%E8%A3%85%E8%BF%87%E7%A8%8B/

https://juejin.im/entry/5912bc79128fe10058695526

## 如何唤起手机应用？
### 【first】需要简单了解一个问题：H5页面与手机应用可以沟通的桥梁是什么？

在Android和iOS浏览器中，可以通过schema协议的方式唤醒本地APP客户端。

具体实现有3种方式。

<img src="https://github.com/lovelycs/docs/blob/master/images/webWakeupApp/1.png">

**【注意】微信有白名单限制，只有白名单内的app才能通过微信浏览器唤醒。**

### 【second】需要客户端同学配合，在APP注册后告知schema协议，以及具体的跳转、传参格式等。

我们将协议放在上述3种方式中，实现激活这个链接，基本就可以完成需求。

## 如何确定APP已被唤起？

简单说一下，大体思路就是页面消失的时机，超过一段时间页面仍然未消失，则代表APP未被唤起。

也可以通过js在后台不能允许的特点来做测试，但是不是所有情况都可以生效，所以最好用的还是上一种。

具体实现时会遇到较多的兼容性问题。不说了。

URL Scheme就是一个可以让app相互之间可以跳转的协议。

每个app的URL Scheme都是不一样的，如果存在一样的URL Scheme，那么系统就会响应先安装那个app的URL Scheme，因为后安装的app的URL Scheme被覆盖掉了，是不能被调用的。

## 为什么可以通过schema唤起APP？

说的不对的地方，请指正。大体上是这样的。

### 首先，安装APP。

系统通过文件的后缀名判断文件是否为一个安装包，以及其安装方式。

是的话则调用安装程序，读取APP的注册信息，其中就包含这个APP的schema信息等。

### 其次，一个前提。

在UIWebView内发起的所有网络请求，都可以在Native层得到通知。

**也是通过这种方式可以实现jsBridge：https://tech.youzan.com/jsbridge/**

然后通过解析不同的schema、host等，执行不同操作。（微信浏览器通过解析schema，不在白名单内的则进行拦截）。

### 最后，判断如果不是APP可以自行处理的schema则触发系统校验。

系统（Android/iOS）会检查是否有一个APP可以处理此种类型的schema。

以Android为例，如果有则会弹出确认框，确定唤起则发送系统级别通知 => 调起APP。后续则该APP内自行处理。

