# 插件

## 概述

本框架采用插件热加载，热卸载的模式对机器人进行交互。所以对于本框架而言，机器人是通过插件的方式进行交互（虽然框架默认自带对机器人进行简单管理的指令，但是我们建议使用插件的形式对机器人进行交互）。

## 简单使用

可以通过以下方式创建一个插件。

```java
package top.focess.qq.plugin.example;
import com.focess.Main;
import com.focess.api.Plugin;
import com.focess.api.annotation.PluginType;

@PluginType(name = "TestPlugin" , author = "MidCoard", version = "1.0.0")
public class TestPlugin extends Plugin {

    @Override
    public void enable() {
        Main.getLogger().info("Hello, this is TestPlugin.");
    }

    @Override
    public void disable() {
        Main.getLogger().info("Goodbye");
    }
}
```

同时你需要在根路径上创建plugin.yml。

```yaml
main: top.focess.qq.plugin.example.TestPlugin
```

对于一个插件来说，`Plugin#enable()`方法就是它的入口方法，`Plugin#disable()`方法就是它的退出方法。你需要在`Plugin#disable()`方法里面创建你所需要的资源，然后在`Plugin#enable()`方法里面释放你创建的资源。

在这个例子中，我们创建了一个插件，它的名字是TestPlugin，作者是MidCoard，版本是1.0.0。当它被加载的时候，会在控制台打印一条消息 "Hello, this is TestPlugin".当它被卸载的时候，会在控制台打印一条消息 "Goodbye"。

但在某些时候，我们并不需要`Plugin#enable()`方法和`Plugin#disable()`方法来创建和销毁资源，我们就可以让我们的插件继承`LazyPlugin`，这样就可以不用写`Plugin#enable()`方法和`Plugin#disable()`方法了。但是仍然需要创建plugin.yml文件。

```java
import com.focess.api.LazyPlugin;
import com.focess.api.annotation.PluginType;

@PluginType(name = "TestPlugin" , author = "MidCoard", version = "1.0.0")
public class TestPlugin extends LazyPlugin {
}
```

通过一个插件实例，你可以获取插件的名字，作者，版本等信息，可以得到它的默认配置文件以及默认文件夹，可以修改默认配置文件的配置，也可以将自己的数据保存在默认文件夹下面。

```java
import com.focess.Main;
import com.focess.api.LazyPlugin;
import com.focess.api.annotation.PluginType;

@PluginType(name = "TestPlugin" , author = "MidCoard", version = "1.0.0")
public class TestPlugin extends LazyPlugin {

    @Override
    public void enable() {
        Main.getLogger().info("TestPlugin enable");
        Main.getLogger().info("TestPlugin author:" + getAuthor());
        Main.getLogger().info("TestPlugin version:" + getVersion());
        this.getDefaultConfig().set("test", "test");
    }

    @Override
    public void disable() {
        this.getDefaultConfig().save();
    }
}
```

## 加载插件

### 初始化加载

你可以将插件放在与框架本体同目录的plugins文件夹下面，当框架启动的时候，它会自动加载plugins文件夹下所有的插件。当框架关闭的时候，它会自动卸载所有的插件。

### 热加载

你可以通过在控制台输入load指令来对插件进行加载。输入unload指令来对插件进行卸载。