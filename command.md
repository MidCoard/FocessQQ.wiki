# 指令

## 概述

指令作为本框架的一个核心部分，我们提供了大量的API来对其进行交互。让你在执行指令的过程中不会有传统指令系统的担忧。

## 简单使用

### 初始化

你可以通过两种方式来加载指令，一种是通过`CommandType`注解，一种是通过`Command#registerCommand(Plugin,Command)`。但无论哪一种方式，你都需要让你的指令类继承`Command`，并且实现`Command#init()`和`Command#usage(CommandSender,IOHandler)`方法。

注意，你继承的Command类的全名是`top.focess.qq.api.command.Command`，而不是`top.focess.command.Command`。
后者是FocessCommand类库的具体实现，是本框架依赖的，你应该不需要知道它的存在。

```java
package top.focess.qq.plugin.example.command;

import com.google.common.collect.Lists;
import org.jetbrains.annotations.NotNull;
import top.focess.qq.api.command.Command;
import top.focess.qq.api.command.CommandSender;
import top.focess.qq.api.command.CommandType;

import java.util.List;

@CommandType(name = "test", aliases = {"test1", "test2"})
public class TestCommand extends Command {

    @Override
    public void init() {

    }

    @Override
    public @NotNull List<String> usage(CommandSender sender) {
        return Lists.newArrayList("test");
    }
}
```

```java
package top.focess.qq.plugin.example;

import com.google.common.collect.Lists;
import org.jetbrains.annotations.NotNull;
import top.focess.qq.api.command.Command;
import top.focess.qq.api.command.CommandSender;
import top.focess.qq.api.plugin.Plugin;
import top.focess.qq.api.plugin.PluginType;

@PluginType
public class TestPlugin extends Plugin {

    @Override
    public void enable() {
        System.out.println("Hello, this is TestPlugin");
        this.registerCommand(new TestCommand());
    }

    @Override
    public void disable() {
        System.out.println("Goodbye");
    }
}

public class TestCommand extends Command {

    public TestCommand() {
        super("test", "test1", "test2");
    }

    @Override
    public void init() {

    }

    @Override
    public @NotNull List<String> usage(CommandSender sender) {
        return Lists.newArrayList("test");
    }
}
```

但我们并不建议第二种实现，当你指定CommandType时，该指令会在插件被加载时自动注册，无需手动进行。

`Command#init()`方法会在初始化的时候调用，用于初始化指令。`Command#usage(CommandSender)`会在指令得不到正确的解析时调用，用于提示执行者如何使用该指令。

### 实现指令

```java


```

