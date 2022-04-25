# 事件系统

## 概述

事件系统采用事件链的模式，当一个事件被触发时，它的可监听父类也会触发，直到结束或者被拦截。

### 简单使用

要想监听一个事件，需要实现`Listener`，表明这是一个事件监听器。

事件监听起中的一个方法可以监听一个`Event`,每个监听`Event`的方法都应该被`EventHandler`标记。

你应该使用`Plugin#registerListener()`来注册事件监听器。

```java
package top.focess.qq.plugin.example;

import top.focess.qq.api.plugin.Plugin;
import top.focess.qq.api.plugin.PluginType;

@PluginType
public class TestPlugin extends Plugin {

    @Override
    public void enable() {
        this.registerListener(new TestListener());
    }

    @Override
    public void disable() {
    }
}
```

```java
package top.focess.qq.plugin.example.listeners;

import top.focess.qq.api.event.EventHandler;
import top.focess.qq.api.event.Listener;
import top.focess.qq.api.event.server.ServerStartEvent;

public class TestListener implements Listener {

    @EventHandler
    public void onServerStart(final ServerStartEvent event) {
        System.out.println("ServerStartEvent");
    }
}
```

例如上面这个例子，当`ServerStartEvent`事件被触发时，会在控制台输出"ServerStartEvent"。

## 事件

事件可以根据是否能够被监听分为两类：

- 可监听事件
- 不可监听事件

### 可监听事件

所有的可监听事件不可以是一个抽象类，都应该具有一个静态字段`LISTENER_HANDLER`。

可监听事件都可以被`Listener`使用`EventHandler`标记监听。

### 不可监听事件

只要不满足可监听事件条件的所有事件都是不可监听的。监听不可事件不会抛出异常，但试图提交不可监听事件会抛出异常。

不可监听事件例如：所有事件的基类`Event`。

## 自定义事件

我们可以通过继承Event自定义事件。如果要自定义可监听事件，则该自定义事件的类必须不是抽象类，并且应该具有一个静态字段`LISTENER_HANDLER`。例如如下这个例子。

```java
package top.focess.qq.plugin.example.events;

public class CustomEvent extends Event {
    private static final ListenerHandler LISTENER_HANDLER = new ListenerHandler();
    private final String customKey;

    public CustomEvent(String customKey){
        this.customKey = customKey;
    }
}
```

我们也可以实现一个不可监听事件，作为其他可监听事件的基类。

## 其他

### 可取消事件

某些事件如果实现了``Cancellable``接口，则可以被取消，之后的监听器如果设置取消不触发，那么之后的监听器将不会触发。我们可以通过`Cancellable#isCancelled()`来判断事件是否被取消，通过`Cancellable#setCancelled(boolean)`来设置事件是否被取消，通过`Cancellable#cancel`来取消事件。

### 拦截事件

所有可监听事件都可以被拦截，如果一个事件被拦截，之后的监听器如果设置拦截不触发，那么之后的监听器将不会触发。

取消与拦截不同之处在于，取消会影响事件本身，而拦截不会。

### EventHandler

EventHandler注解具有三个参数，用于定义事件监听器的相关属性。

- `priority` 事件监听器的优先级，优先级越高越线执行。默认为EventPriority.NORMAL。
- `notCallIfCancelled` 设置事件取消不触发
- `notCallIfPrevented` 设置事件拦截不触发

通过这三个属性我们能够自定义事件触发条件。


## 注意事项

### 取消和拦截

因为我们采用事件链的模式，所以如果我们取消了一个事件，但是如果之后的监听器没有设置取消不触发，之后的监听器可以将事件恢复不再取消。

同理，如果拦截了一个事件，如果之后的监听起没有设置拦截不触发，之后的监听起可以将事件取消拦截。