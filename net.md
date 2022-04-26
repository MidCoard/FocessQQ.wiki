# 网络

## 概述

该API是基于`Socket`的具体实现，它提供了一个简单的网络通信框架。它主要是用于于一些非计算机设备通信，也可以用于框架之间通信。

## 类别

我们一共实现了四种`Socket`：

- `FocessSocket`，最基础的`Socket`实现。可以包含客户端和服务端。
- `FocessSidedSocket`，只包含服务端的`Socket`。
- `FocessSidedClientSocket`, 只包含客户端的`Socket`。
- `FocessUDPSocket`,基于UDP协议的只包含服务端的`Socket`。


## 详述

一般而言，`Socket`本身只是一个通信的工具，不能实现具体的功能，具体功能的实现是体现在`Receiver`上面，选取不同的`Receiver`，可以实现不同的功能。

例如，`FocessSocket`可以包含两个`Receiver`，分别是`FocessReceiver`和`FocessClientReceiver`，分别实现了服务端和客户端的功能。

`FocessSidedSocket`只能包含一个`Receiver`，它是`FocessSidedReceiver`，它实现了服务端的功能。

`FocessSidedClientSocket`只能包含一个`Receiver`，它是`FocessSidedClientReceiver`，它实现了客户端的功能。

`FocessUDPSocket`只能包含一个`Receiver`，但是存在两种，分别是`FocessUDPReceiver`和`FocessUDPMultiReceiver`，一个是单名服务端，一个是可以多重名字的服务端。

一个拥有`Receiver`的`Socket`，可以作为服务端或者客户端接受或者发送包。客户端可以主动连接对应ip地址以及端口的服务端，连接完成后，可以通过发送包来与其通信。服务端可以连接多个客户端，在收到客户端的包时做出相应，也可以主动向客户端发送包。

我们可以通过启动参数来确定我们需要启动怎样的`Socket`以及选取怎样的`Receiver`。

我们一般不建议自己实现`Receiver`，而是使用已经存在的`Receiver`，例如`FocessReceiver`，`FocessClientReceiver`，`FocessSidedReceiver`，`FocessSidedClientReceiver`，`FocessUDPReceiver`，`FocessUDPMultiReceiver`。

如果想要和已经存在的`Receiver`进行交互，可以使用`ServerReceiver#register(Plugin,String,Class<T>,PackHandler<T>)`或者`ClientReceiver#register(Plugin,Class<T>,PackHandler<T>)`方法来注册想要监听的包。

```java
package top.focess.qq.plugin.embedpacket;


import top.focess.qq.FocessQQ;
import top.focess.qq.api.net.ServerReceiver;
import top.focess.qq.api.net.packet.MessagePacket;
import top.focess.qq.api.plugin.Plugin;
import top.focess.qq.api.plugin.PluginType;

@PluginType
public class EmbedPacketPlugin extends Plugin {
    @Override
    public void enable() {
        if (FocessQQ.getUdpServerMultiReceiver() != null) {
            ServerReceiver serverReceiver = FocessQQ.getUdpServerMultiReceiver();
            serverReceiver.register(this,"test", MessagePacket.class, packet -> {
                if (packet.getMessage().equals("Hello"))
                    serverReceiver.sendPacket("test",new MessagePacket("Hi"));
                else if (packet.getMessage().equals("Goodbye"))
                    serverReceiver.sendPacket("test",new MessagePacket("Bye"));
                else if (packet.getMessage().equals("query"))
                    serverReceiver.sendPacket("test",new MessagePacket(FocessQQ.getBot().getId() + ""));
            });
        }
    }

    @Override
    public void disable() {

    }
}
```

## 其他

### 通信过程

一般而言，由客户端首先发送一个`ConnectPacket`或者`SidedConnectPacket`（`FocessSidedClientReceiver`），如果服务端收到了这个包并同意创建客户端，那么服务端就会发送一个`ConnectedPacket`，客户端收到这个包后代表已经和服务端连接上了。

连接上之后，客户端会定时向服务端发送`HeartPacket`以保证客户端与服务端仍存在连接。如果客户端没有在指定时间内发送`HeartPacket`或者客户端主动发送`DisconnectPacket`，服务端在面对对应的情况后，会发送`DisconnectedPacket`以确认客户端断链。

在客户端与服务端通信过程中，由于实现不同，某些实现下，客户端会定时向服务端发送`Packet`（在没有`Packet`的情况下，会发送`WaitPacket`以代替）。同样，如果我们想要发送一个字符串信息，我们可以使用`MessagePacket`来向客户端或者服务端发送。

### 自定义包

我们可以自定义包，客户端包，或者服务端包。

```java
package top.focess.qq.api.net.packet;

/**
 * Used to send String message.
 */
public class MessagePacket extends Packet {


    public static final int PACKET_ID = 1;
    /**
     * The message
     */
    private final String message;

    /**
     * Constructs a MessagePacket
     *
     * @param message the message
     */
    public MessagePacket(final String message) {
        this.message = message;
    }

    @Override
    public int getId() {
        return PACKET_ID;
    }

    public String getMessage() {
        return this.message;
    }
}
```

```java
package top.focess.qq.api.net.packet;

import top.focess.qq.api.net.PacketPreCodec;

/**
 * Codec for MessagePacket.
 */
public class MessagePacketCodec extends PacketCodec<MessagePacket> {

    @Override
    public MessagePacket readPacket(final PacketPreCodec packetPreCodec) {
        return new MessagePacket(packetPreCodec.readString());
    }

    @Override
    public void writePacket(final MessagePacket packet, final PacketPreCodec packetPreCodec) {
        packetPreCodec.writeString(packet.getMessage());
    }
}
```

这是一个已经在本框架实现的包。用于传输`String`类型数据。一个包需要有一个PACKET_ID用于指示唯一的`Packet`。
同样一个`Packet`需要一个`PacketCodec`来解析这个包。
一个`PacketCodec`需要调用`PacketPreCodec#register(int,PackCodec)`来注册。


## 注意事项

### 包

通过`ServerReceiver#register(Plugin,String,Class<T>,PackHandler<T>)`或者`ClientReceiver#register(Plugin,Class<T>,PackHandler<T>)`发送的包都被包上了一层`ServerPackPacket`或者`ClientPackPacket`，代表非默认包，但是监听时可以忽略，因为接收方会解除这层封装。



