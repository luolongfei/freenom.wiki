Bark 是一款 IOS 端用于推送自定义通知的 app，是个人开发者在维护，项目地址为 [https://github.com/Finb/Bark](https://github.com/Finb/Bark) ，客户端和服务端均开源。

1、前往 App Store 搜索`Bark`并安装

![bark_01.png](https://s3.bmp.ovh/imgs/2022/09/20/8ad836fd678b9b19.png)

2、打开`Bark` app，点击`注册设备`，记得允许通知，然后就可以看到，右边红框中两个`/`之间的字符便是你的`BARK_KEY`，请将`.env`文件中的`BARK_KEY`的值设为此处获取的值

![bark_02.png](https://s3.bmp.ovh/imgs/2022/09/20/d55bb906d32059ce.png)

3、将`.env`文件中的`BARK_ENABLE`的值设为`1`，以启用`Bark`送信功能

*Bark 送信部分完。*