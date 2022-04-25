# 联系人

## 概述

我们将简单阐述整个框架的联系人概念。这其实本质上就是QQ联系人的体现。其中部分概念是基于[mirai](https://github.com/mamoe/mirai)的。

### 可直接交互的联系人

#### Friend

QQ中的QQ好友。

#### Group

QQ中的QQ群。

#### Stranger

QQ中的临时会话。

#### OtherClient

QQ中的其他端设备。

### 特殊的联系人

#### Member

QQ中的群成员。不可以直接交互，可以通过QQ群获取群成员信息。

## 分类

### Transmitter

`Transmitter`是指可以发送消息的联系人。

`Friend`, `Group`, `Stranger`都是`Transmitter`。


### CommandExecutor

`CommandExecutor`是指可以执行指令的联系人。

`Friend`, `Member`, `Stranger`都是`CommandExecutor`。其中`Stranger`有一点特殊，它不能直接执行指令，只能通过`CommandLine#(CommandSender,String,IOHandler)`来执行。

### Speaker

`Speaker`是指可以发送语音消息的联系人。

`Friend`, `Group`都是`Speaker`。

## 其他

`Contact`是所有联系人的基类。