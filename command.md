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

#### 控制台级别指令

#### Load

`LoadCommand`用于通过控制台加载插件，使用方式为`load <file>`，其中，`<file>`代表插件所在的相对路径或者绝对路径。

#### Unload

`UnloadCommand`用于通过控制台卸载插件，使用方式为`unload <plugin>`，其中，`<plugin>`代表插件的名字。

#### Reload

`ReloadCommand`用于通过控制台重载插件，使用方式为`reload <plugin>`，其中，`<plugin>`代表插件的名字。

#### Stop

`StopCommand`用于通过控制台停止框架，使用方式为`stop`。

#### Pause

`PauseCommand`用于通过控制台暂停框架，使用方式为`pause`，再次调用会取消暂停状态。（通常用于Debug）

#### Debug

`DebugCommand`用于将`DEBUG`等级的日志输出到控制台中，使用方式为`debug`，再次调用会取消输出`DEBUG`等级的日志到控制台中。（通常用于Debug）

#### Bot

`BotCommand`用于输出和管理机器人相关信息。

- `bot list`，该指令会输出所有机器人ID。
- `bot login <bot-id> <password>`，其中，`<bot-id>`代表机器人的ID，`<password>`代表机器人的密码，该指令会重新通过ID和密码创建一个机器人。
- `bot login <bot-id>`，其中，`<bot-id>`代表机器人的ID，该指令会尝试登陆已经存在于框架中的机器人。
- `bot logout <bot-id>`，其中，`<bot-id>`代表机器人的ID，该指令会尝试登出已经存在于框架中的机器人。
- `bot relogin <bot-id>`，其中，`<bot-id>`代表机器人的ID，该指令会尝试重新登陆已经存在于框架中的机器人。
- `bot remove <bot-id>`，其中，`<bot-id>`代表机器人的ID，该指令会移除已经存在于框架中的机器人。

#### 管理者及控制台级别指令

#### Plugin

`PluginCommand`用于输出插件相关信息，使用方式为`plugin list`，该指令会输出所有插件名字。

#### Command

`CommandCommand`用于输出和管理指令相关信息。

- `command list`，该指令会输出所有指令名字。
- `command unload <command>`，其中，`<command>`代表指令的名字，该指令会卸载指令。

#### Test

`TestCommand`用于内部测试，一般请不要使用。

#### Friend

`FriendCommand`用于输出`Friend`相关信息。

- `friend list <bot-id>`，其中，`<bot-id>`代表机器人的ID，该指令会输出已经存在于框架中的机器人的所有`Friend`ID。
- `friend send <bot-id> <friend-id>`，其中，`<bot-id>`代表机器人的ID，`<friend-id>`代表想要对话的`Friend`ID，该指令会获取一条信息并发送给想要对话的`Friend`。


#### Group

`GroupCommand`用于输出`Group`相关信息。

- `group list <bot-id>`，其中，`<bot-id>`代表机器人的ID，该指令会输出已经存在于框架中的机器人的所有`Group`ID。
- `group send <bot-id> <group-id>`，其中，`<bot-id>`代表机器人的ID，`<group-id>`代表想要对话的`Group`ID，该指令会获取一条信息并发送给想要对话的`Group`。


#### 任意级别指令

#### Exec

`ExecCommand`用于执行指令，使用方式为`exec <command>`，其中，`<command>`代表要执行的指令。（其等价于执行者执行`<command>`）


### 手动调用

我们可以通过`CommandLine#exec(CommandSender,String,IOHandler)`来手动调用指令。

如果我们拿到了`Command`实例，我们还可以通过`Command#execute(CommandSender,String[],IOHandler)`来手动调用指令。

### 特殊参数

`SpecialArgumentComplexHandler`代表一个特殊参数，它会在指令执行前进行解析。

`SpecialArgumentHandler`是它的简化版本，它简化了提供的无用参数。

下面是一个已经存在于本框架的例子。

```java
package top.focess.qq.core.commands.special;

import org.checkerframework.checker.nullness.qual.NonNull;
import top.focess.qq.api.command.Command;
import top.focess.qq.api.command.CommandSender;
import top.focess.qq.api.command.SpecialArgumentHandler;

public class RandomDoubleArgumentHandler implements SpecialArgumentHandler {

    @Override
    public @NonNull String handle(final CommandSender sender, final Command command, final String[] args, final int i) {
        return String.valueOf(Math.random());
    }
}
```

```java

package top.focess.qq.plugin.example;

import com.google.common.collect.Lists;
import org.jetbrains.annotations.NotNull;
import top.focess.qq.api.command.Command;
import top.focess.qq.api.command.CommandSender;
import top.focess.qq.api.command.SpecialArgumentType;
import top.focess.qq.api.plugin.Plugin;
import top.focess.qq.api.plugin.PluginType;
import top.focess.qq.core.commands.special.RandomDoubleArgumentHandler;

@PluginType
public class TestPlugin extends Plugin {

    @SpecialArgumentType(
            name = "random_double"
    )
    private static final RandomDoubleArgumentHandler RANDOM_DOUBLE_ARGUMENT_HANDLER = new RandomDoubleArgumentHandler();

    @Override
    public void enable() {
        this.registerSpecialArgumentComplexHandler("random_double", new RandomDoubleArgumentHandler());
    }

    @Override
    public void disable() {
    }
}
```

我们可以通过注解对其进行注册，**或者**在`Plugin#enable()`时对其进行注册。

我们假定`Test`是这个插件的名字，`test`是这个插件的一个指令。当我们执行`test @Test:random_double`会触发特殊参数进行替换，按照我们的实现它会被替换为`test 2.093`。

当我们的特殊参数所属插件和指令所属插件为同一个时，我们可以忽略其命名空间，即我们可以执行`test @random_double`达到和上面一样的效果。

### 会话

我们可以通过`CommandSender#getSession()`对象存储本插件命名空间的会话信息，同一个`CommandSender`的`Session`是不会改变。

### 数据转换

在与指令进行交互时，我们可以通过数据转换器将我们的`String`类型的参数直接转换成我们想要的类型。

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
        },ofInt(),ofLong());
    }

    @Override
    public @NotNull List<String> usage(CommandSender sender) {
        return Lists.newArrayList("test");
    }
}
```

例如上面这个例子，我们可以通过`ofInt()`和`ofLong()`来获取`int`和`long`类型的数据。这其中就用到了框架默认提供的数据转换器。

下面这个例子是Demo插件中对于一个枚举的数据转换器。

```java
package top.focess.qq.plugin.send.command;

import top.focess.command.converter.ExceptionDataConverter;
import top.focess.qq.api.command.converter.DataConverterType;
import top.focess.qq.plugin.send.data.MessageTypeBuffer;

import java.util.Locale;

public class MessageTypeDataConverter extends ExceptionDataConverter<SendCommand.MessageType> {

    @DataConverterType(buffer = MessageTypeBuffer.class)
    public static final MessageTypeDataConverter MESSAGE_TYPE_DATA_CONVERTER = new MessageTypeDataConverter();

    private MessageTypeDataConverter() {}

    @Override
    public SendCommand.MessageType convert(String arg) {
        return SendCommand.MessageType.valueOf(arg.toUpperCase(Locale.ROOT));
    }

    @Override
    protected Class<SendCommand.MessageType> getTargetClass() {
        return SendCommand.MessageType.class;
    }
}

```

通过这个数据转换器，我们能够简单的通过`dataCollection.get(MessageType.class)`来获取`MessageType`类型的数据。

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
        this.addExecutor((commandSender, dataCollection, ioHandler) -> {
            if (commandSender.isMember()) {
                Group group = commandSender.getMember().getGroup();
                if (dataCollection.get(MessageType.class) == MessageType.MIRAI){
                    ioHandler.outputLang("send-command-input-one-message");
                    ioHandler.hasInput(true);
                    try {
                        group.sendMessage(ioHandler.input());
                    } catch (InputTimeoutException ignored) {}
                } else return CommandResult.ARGS;
                return CommandResult.ALLOW;
            } else if (commandSender.isFriend()) {
                Friend friend = commandSender.getFriend();
                if (dataCollection.get(MessageType.class) == MessageType.MIRAI){
                    ioHandler.outputLang("send-command-input-one-message");
                    ioHandler.hasInput(true);
                    try {
                        friend.sendMessage(ioHandler.input());
                    } catch (InputTimeoutException ignored) {}
                } else return CommandResult.ARGS;
                return CommandResult.ALLOW;
            }
            return CommandResult.REFUSE;
        },of(MessageTypeDataConverter.MESSAGE_TYPE_DATA_CONVERTER));
    }

    @Override
    public @NotNull List<String> usage(CommandSender sender) {
        return Lists.newArrayList("test");
    }
}
```

## 注意事项

### 调用者

只有`Friend`和`Member`有执行指令的权限。`Stranger`没有执行指令的权限。但是仍然可以让`Stranger`的`CommandSender`执行指令。

### 指令参数

如果想要让参数包含空格，请在参数两边加入引号。

转义字符是支持的。

### 会话

会话的信息会在插件被卸载时移除。