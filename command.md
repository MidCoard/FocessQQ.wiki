# 指令

## 概述

指令作为本框架的一个核心部分，我们提供了大量的API来对其进行交互。让你在执行指令的过程中不会有传统指令系统的担忧。

## 简单使用

你可以通过两种方式来加载指令，一种是通过`CommandType`注解，一种是通过`Command#registerCommand(Plugin,Command)`。但无论哪一种方式，你都需要让你的指令类继承`Command`，并且实现`Command#init()`和`Command#usage(CommandSender,IOHandler)`方法。

```java
import com.focess.api.annotation.CommandType;
import com.focess.api.command.Command;
import com.focess.api.command.CommandSender;
import com.focess.api.util.IOHandler;

@CommandType(plugin = TestPlugin.class, name = "test", aliases = {"test1", "test2"})
public class TestCommand extends Command {

    @Override
    public void init() {

    }

    @Override
    public void usage(CommandSender sender, IOHandler ioHandler) {

    }
}
```

```java
import com.focess.api.LazyPlugin;
import com.focess.api.annotation.PluginType;
import com.focess.api.command.Command;
import com.focess.api.command.CommandSender;
import com.focess.api.util.IOHandler;

@PluginType(name = "TestPlugin" , author = "MidCoard", version = "1.0.0")
public class TestPlugin extends LazyPlugin {

    @Override
    public void enable() {
        Command.register(this,new TestCommand());
    }

    @Override
    public void disable() {
    }

}

public class TestCommand extends Command {

    public TestCommand() {
        super("test","test1","test2");
    }

    @Override
    public void init() {

    }

    @Override
    public void usage(CommandSender sender, IOHandler ioHandler) {

    }
}

```

`Command#init()`方法会在初始化的时候调用，用于初始化指令。`Command#usage(CommandSender,IOHandler)`会在指令得不到正确的解析时调用，用于提示执行者如何使用该指令。

