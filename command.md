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

但我们并不建议第二种实现，因为当你使用`CommandType`注解时，该指令会在插件被加载时自动注册，无需手动进行。

其中，`name`为指令的名字，也就是说我们通过这个名字来执行指令。`aliases`为指令的缩写，其在指令执行时与指令作用一致。

`Command#init()`方法会在初始化的时候调用，用于初始化指令。`Command#usage(CommandSender)`会在指令得不到正确的解析时调用，用于提示执行者如何使用该指令。

### 实现指令

在`Command#init()`方法中调用`Command#addExecutor(CommandExecutor,CommandArgument<?>...)`初始化指令。

```java
package top.focess.qq.plugin.example.command;

import com.google.common.collect.Lists;
import org.jetbrains.annotations.NotNull;
import top.focess.command.CommandArgument;
import top.focess.command.CommandResult;
import top.focess.qq.api.command.Command;
import top.focess.qq.api.command.CommandSender;
import top.focess.qq.api.command.CommandType;
import static top.focess.command.CommandArgument.*;

import java.util.List;

@CommandType(name = "test")
public class TestCommand extends Command {

    @Override
    public void init() {
        this.addExecutor((sender, dataCollection, ioHandler) -> {
            if (sender.isConsole()) {
                ioHandler.output("Hello, you are console.");
                return CommandResult.ALLOW;
            }
            return CommandResult.REFUSE;
        });
        this.addExecutor((sender, dataCollection, ioHandler) -> CommandResult.ALLOW, of("add"), ofString());
        this.addExecutor((sender, dataCollection, ioHandler) -> {
            ioHandler.output(dataCollection.get());
            return CommandResult.REFUSE;
        }, of("remove"), ofString());
    }

    @Override
    public @NotNull List<String> usage(CommandSender sender) {
        return Lists.newArrayList("test");
    }
}
```

通过以上代码，我们初始化了三条指令，分别对应上面三个`Command#addExecutor(CommandExecutor,CommandArgument<?>...)`方法。

- 第一个，其后没有`CommandArgument`，所以他会被以 "test" 执行。
- 第二个，其后有一个固定子指令"add"，以及一个可变`String`类型的参数，所以他会被以 "test add xxx" 执行。
- 第三个，其后有一个固定子指令"remove"，以及一个可变`String`类型的参数，所以他会被以 "test remove xxx" 执行。

对于第一条指令，如果是以控制台的身份去执行，将会在控制台输出"Hello, you are console."的语句，同时会返回`CommandResult.ALLOW`的结果，如果不是以控制台身份执行，则会直接返回`CommandResult.REFUSE`的结果。

对于第二条指令，无论任何身份执行，都会返回`CommandResult.ALLOW`的结果。

对于第三条指令，它会向执行者打印输出的那个可变`String`并返回`CommandResult.REFUSE`的结果

我们强烈建议使用`CommandResult.ALLOW`,`CommandResult.REFUSE`,`CommandResult.ARGS`作为指令执行完后的结果返回值，他们分别代表执行成功，执行失败以及需要调用`Command#usage(CommandSender)`输出打印信息。

注意，当指令没有通过默认权限`CommandPermission`检查时，会返回`CommandResult.COMMAND_REFUSE`的结果。当处于该指令状态下，但未找到合适的执行器时，会返回`CommandResult.ARGS_NOT_EXECUTED`的结果并调用`Command#usage(CommandSender)`输出打印信息。当指令没有通过执行器权限检查时会返回`CommandResult.REFUSE`的结果。当指令执行时有任何异常抛出时会返回`CommandResult.REFUSE_EXCEPTION`的结果。

我们强烈建议不要使用上面没有提到的`CommandResult`作为指令执行的返回值。

我们强烈建议只在`Executor#addCommandResultExecutor(CommandResult,CommandResultExecutor)`-中使用这三个`CommandResult.ALL`, `CommandResult.NEGATIVE`，`CommandResult.EXECUTED`枚举，它们分别代表所有`CommandResult`结果，所有负面结果，所有执行结果（即上方我们推荐使用作为指令执行完后的结果）。

我们强烈建议不要再任何情况下使用`CommandResult.NONE`，它代表没有解析到指令。

## 其他

### 全局设置

你可以通过`Command#setPermission`来设置指令权限，如果为`CommandPermission#MEMBER`，则它会允许所有权限。
如果为`CommandPermission#ADMINSTRATOR`，则它会允许`Friend`以及`Group`下的管理员和拥有者权限。
如果为`CommandPermission#OWNER`或者`CommandPermission#FRIEND`，则它会允许`Friend`以及`Group`下的拥有者权限。

你可以通过`Command#setExecutorPermission`来设置执行时对所有子指令`CommandSender`的限制。

### 内置指令




