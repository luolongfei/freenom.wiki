*推荐没有自己服务器的用户使用此方案部署，此方案可一键部署，部署完成后，只需额外在 Uptimerobot 配置一个触发任务即可。*

1、首先，你需要有一个 Heroku 账户

右击，在新标签页打开链接 [https://signup.heroku.com](https://signup.heroku.com) ，完成注册，并登录

2、一键部署

右击在新标签页打开链接 [![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy) ，然后根据页面里的提示填写配置项，注意自定义 FF_TOKEN 的值并记下来，后续配置任务调用的时候会用到，部署成功后，点击 View，你会来到如下页面

![heroku02.png](https://s3.bmp.ovh/imgs/2022/08/20/c0a80e253ede7edd.png)

![heroku01.png](https://s3.bmp.ovh/imgs/2022/08/20/78535adb20f1c71d.png)

参考页面中的使用说明，点击“复制地址”

3、注册一个 uptimerobot 账户，用于任务触发

右击在新标签页打开链接 [https://uptimerobot.com](https://uptimerobot.com/) ，前往 uptimerobot 注册一个账户，并登录。接着在主控台点击 **Add New Monitor** 添加新的监控任务，如何填写各项配置请参考下图，注意将 URL 地址替换成你上一步复制的地址

![heroku03.png](https://s3.bmp.ovh/imgs/2022/08/20/0db00946caee3fa7.png)

由于每次请求我们的脚本地址都会触发脚本执行，故这里把请求间隔和超时时间都调整为最大。创建即可。

4、补充说明

由于 Heroku 部署画面我只列举了几个常见的环境变量，更多变量的配置与修改，请如下图移步到对应位置操作

![heroku04.png](https://s3.bmp.ovh/imgs/2022/08/20/989064b52bb7ccd3.png)

![heroku05.png](https://s3.bmp.ovh/imgs/2022/08/20/f85637a283d5e9eb.png)



*关于部署到 Heroku 的文档完*