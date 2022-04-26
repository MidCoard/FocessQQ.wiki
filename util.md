# 工具类

## 概述

为了更好的开发插件，我们提供了一些工具类。

## YamlConfiguration

你可以通过 `YamlConfiguration` 来读取yaml文件。

```yaml
# hello.yml
hello: "I am a yaml file"
```

```java
package top.focess.qq.plugin.example;

import top.focess.qq.api.plugin.Plugin;
import top.focess.qq.api.plugin.PluginType;
import top.focess.util.yaml.YamlConfiguration;

@PluginType
public class TestPlugin extends Plugin {

    @Override
    public void enable() {
        YamlConfiguration config = YamlConfiguration.load(this.getClass().getResourceAsStream("hello.yml"));
        String hello = config.get("hello");
        System.out.println(hello);
    }

    @Override
    public void disable() {
    }
}
```

## NetworkHandler

你可以通过 `NetworkHandler` 来进行网络API交互。

```java
package top.focess.qq.plugin.example;

import com.google.common.collect.Maps;
import top.focess.qq.api.plugin.Plugin;
import top.focess.qq.api.plugin.PluginType;
import top.focess.qq.api.util.network.NetworkHandler;
import top.focess.util.network.HttpResponse;
import top.focess.util.yaml.YamlConfiguration;

@PluginType
public class TestPlugin extends Plugin {

    @Override
    public void enable() {
        NetworkHandler networkHandler = new NetworkHandler(this);
        HttpResponse response = networkHandler.get("https://www.baidu.com", Maps.newHashMap(),Maps.newHashMap());
        System.out.println(response.getAsString());
    }

    @Override
    public void disable() {
    }
}
```

## JSONObject

你可以通过 `JSONObject` 来进行JSON解析。

```java
package top.focess.qq.plugin.example;

import top.focess.qq.api.plugin.Plugin;
import top.focess.qq.api.plugin.PluginType;
import top.focess.util.json.JSONObject;
import top.focess.qq.api.util.network.NetworkHandler;
import top.focess.util.network.HttpResponse;
import top.focess.util.yaml.YamlConfiguration;

@PluginType
public class TestPlugin extends Plugin {

    @Override
    public void enable() {
        JSONObject jsonObject = JSONObject.parse("{\"hello\":\"I am a json file\"}");
        System.out.println(jsonObject.getString("hello"));
        NetworkHandler networkHandler = new NetworkHandler(this);
        HttpResponse response = networkHandler.get("https://www.baidu.com", Maps.newHashMap(), Maps.newHashMap());
        JSONObject object = response.getAsJSON();
        System.out.println(object.get("title"));
    }

    @Override
    public void disable() {
    }
}
```

## Property

你可以通过 `Property` 来读取全局配置。

```java
package top.focess.qq.plugin.example;

import top.focess.qq.api.plugin.Plugin;
import top.focess.qq.api.plugin.PluginType;
import top.focess.qq.api.util.Property;
import top.focess.util.json.JSONObject;
import top.focess.qq.api.util.network.NetworkHandler;
import top.focess.util.network.HttpResponse;
import top.focess.util.yaml.YamlConfiguration;

@PluginType
public class TestPlugin extends Plugin {

    @Override
    public void enable() {
        System.out.println(Property.get("test.test"));
    }

    @Override
    public void disable() {
        Property.put("test.test", "test");
    }
}
```

## Base64

你可以通过 `Base64` 来进行Base64编码解码。

```java
package top.focess.qq.plugin.example;

import top.focess.qq.api.plugin.Plugin;
import top.focess.qq.api.plugin.PluginType;
import top.focess.util.Base64;
import top.focess.util.json.JSONObject;
import top.focess.qq.api.util.network.NetworkHandler;
import top.focess.util.network.HttpResponse;
import top.focess.util.yaml.YamlConfiguration;

import java.util.Arrays;

@PluginType
public class TestPlugin extends Plugin {

    @Override
    public void enable() {
        System.out.println(Arrays.toString(Base64.base64Decode("aGVsbG8gd29ybGQ=")));
    }

    @Override
    public void disable() {
        System.out.println(Base64.base64Encode("hello world".getBytes()));
    }
}
```

## Serialization

你可以通过 `FocessWriter` 和 `FocessReader` 来进行序列化和反序列化。

除了基本类型和 `String` 可以直接存储，其他类型的类都必须实现`FocessSerializable`来实现序列化。除去实现了`FocessSerializable`的类，某些常用类，我们也对其进行了特殊处理，以保证其可以在序列化时正常存储，例如`ArrayList`。

`YamlConfiguration`会自动进行序列化存储。

```java

package top.focess.qq.plugin.example;

import top.focess.qq.api.plugin.Plugin;
import top.focess.qq.api.plugin.PluginType;
import top.focess.util.Base64;
import top.focess.util.json.JSONObject;
import top.focess.qq.api.util.network.NetworkHandler;
import top.focess.util.network.HttpResponse;
import top.focess.util.serialize.FocessReader;
import top.focess.util.serialize.FocessSerializable;
import top.focess.util.serialize.FocessWriter;
import top.focess.util.yaml.YamlConfiguration;

import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.util.Arrays;

@PluginType
public class TestPlugin extends Plugin {

    @Override
    public void enable() {
        FileOutputStream fileOutputStream = new FileOutputStream("test.obj");
        FocessWriter focessWriter = FocessWriter.newFocessWriter(fileOutputStream);
        focessWriter.write(new A());

    }

    @Override
    public void disable() {
        FileInputStream fileInputStream = new FileInputStream("test.obj");
        FocessReader focessReader = FocessReader.newFocessReader(fileInputStream);
        A a = (A)focessReader.read();
        System.out.println(a.value);
    }
}


public class A implements FocessSerializable {
    private final int value;

    public A(int value) {
        this.value = value;
    }
}
```

## Scheduler

你可以通过 `Scheduler` 来进行定时任务。你无需主动关闭 `Scheduler`，它会在插件被卸载时自动关闭。

```java

package top.focess.qq.plugin.example;

import top.focess.qq.api.plugin.Plugin;
import top.focess.qq.api.plugin.PluginType;
import top.focess.qq.api.schedule.Schedulers;
import top.focess.scheduler.Scheduler;
import top.focess.util.Base64;
import top.focess.util.json.JSONObject;
import top.focess.qq.api.util.network.NetworkHandler;
import top.focess.util.network.HttpResponse;
import top.focess.util.yaml.YamlConfiguration;

import java.time.Duration;
import java.util.Arrays;

@PluginType
public class TestPlugin extends Plugin {

    @Override
    public void enable() {
        Scheduler scheduler = Schedulers.newFocessScheduler(this);
        scheduler.run(() -> {
            System.out.println("Hello World");
        }, Duration.ofSeconds(10));
    }

    @Override
    public void disable() {
    }
}
```