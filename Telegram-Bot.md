1、将`.env`文件中的`TELEGRAM_BOT_ENABLE`的值改为`1`，即可启用 Telegram Bot 送信功能

2、在 Telegram 客户端中搜索`@userinfobot`，并打开聊天窗口

3、发送`/start`给`@userinfobot`即可以获取自己的 Id，将`.env`文件中的`TELEGRAM_CHAT_ID`的值改为前面获取到的 Id

4、在 Telegram 客户端中搜索`@BotFather`，并打开聊天窗口

5、发送`/newbot`给`@BotFather`，然后根据提示创建，创建完成后根据图示操作获取`token`

[![I1gpFA.png](https://z3.ax1x.com/2021/11/07/I1gpFA.png)](https://imgtu.com/i/I1gpFA)

6、将`.env`文件中的`TELEGRAM_BOT_TOKEN`的值改为上一步获取的`token`值

7、在 Telegram 客户端中搜索你创建的机器人的账户，上面示例中机器人账户为`@fat_tiger_bot`，请替换为你自己的。找到机器人账户并打开聊天对话框，点击聊天输入框中的 `/start`
按钮或者直接给机器人发送 `/start`，以启用机器人

8、（可选）为 Telegram Bot 设置代理。针对国内网络环境，可将`.env`文件中的`TELEGRAM_PROXY`的值改为代理值，具体参考`.env`文件中的注释

更多与 Telegram Bot 相关内容请参考：[官方文档](https://core.telegram.org/bots#6-botfather)

*Telegram bot 送信部分完。*