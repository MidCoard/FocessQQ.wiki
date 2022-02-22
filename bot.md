# 机器人管理

## 概述

通过本框架，你能够轻松登陆，登出，重新登陆机器人，同时无需过多担心机器人的配置问题。同样，由于默认是安卓PAD登陆，所以你也无需担心会和自己手机登陆、电脑登陆存在冲突的问题。

## 简单使用

在`BotManager`中，你可以通过`BotManager#login(long,String)`和`BotManager#loginDirectyly(long,String)`来登陆机器人。第二个方法是一个阻塞方法，他会一直等待机器人登陆成功。如果由于某些不确定因素，机器人登陆失败了，则会抛出一个`BotLoginException`的异常。

```java
import com.focess.Main;
import com.focess.api.LazyPlugin;
import com.focess.api.annotation.PluginType;
import com.focess.api.bot.Bot;
import com.focess.api.exceptions.BotLoginException;

import java.util.concurrent.ExecutionException;
import java.util.concurrent.Future;

@PluginType(name = "TestPlugin" , author = "MidCoard", version = "1.0.0")
public class TestPlugin extends LazyPlugin {

    @Override
    public void enable() {
        try {
            Main.getBotManager().loginDirectly(1234567L,"1234567");
        } catch (BotLoginException e) {
            // todo 
        }
        Future<Bot> bot = Main.getBotManager().login(1234567L,"1234567");
        try {
            Bot b = bot.get();
        } catch (InterruptedException e) {
            e.printStackTrace();
        } catch (ExecutionException e) {
            if (e.getCause() instanceof BotLoginException) {
                // todo
            }
        }

    }

    @Override
    public void disable() {
    }

}
```

你不需要在`Plugin#disable()`方法里面登出机器人，机器人会在框架关闭的时候自动登出。

当框架启动时，你需要在启动参数指定一个默认机器人或者在启动后手动键入默认机器人参数。如果默认机器人登陆失败，则框架会直接关闭。

当你拿到一个机器人实例时，你可以通过`Bot#login()`、`Bot#logout()`和`Bot#relogin()`三个方法来登陆、登出、重新登陆机器人。`BotManager#login(Bot)`、`BotManager#logout(Bot)`和`BotManager#relogin(Bot)`亦是如此。同时，你可以通过`BotManager#getBot(long)`来获取机器人实例，通过`BotManager#getBots()`来获取所有机器人实例,还可以通过`BotManager#remove(long)`来移除机器人实例。

```java
import com.focess.Main;
import com.focess.api.LazyPlugin;
import com.focess.api.annotation.PluginType;
import com.focess.api.bot.Bot;

@PluginType(name = "TestPlugin" , author = "MidCoard", version = "1.0.0")
public class TestPlugin extends LazyPlugin {

    @Override
    public void enable() {
        Bot bot = Main.getBot();
        Main.getBotManager().logout(bot);
        Main.getBotManager().login(bot);
//        Main.getBotManager().relogin(bot);
        for (Bot b : Main.getBotManager().getBots()) {
            Main.getLogger().info(b.getId() + "");
        }
        Main.getBotManager().remove(1234567L);
    }

    @Override
    public void disable() {
    }

}
```