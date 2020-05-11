# Mirai
欢迎来到 Mirai wiki!

### 注意: 自 `0.39.0` 起, 此文档已过期, 请查看新的文档: [mirai.md](https://github.com/mamoe/mirai/blob/master/docs/mirai.md)

**Mirai 目前为快速流转（Moving fast）状态, 增量版本之间可能不具有兼容性，任何功能都可能在没有警告的情况下添加、删除或者更改。**

Mirai 源码完全开放, 您可以参考 Mirai 的协议实现来开发其他框架, 但需注明来源并遵守开源协议要求.

## 模块结构总览

![ModuleStrcture](.github/ModuleStrcture.png)

## 模块描述

### mirai-core

Kotlin 多平台, 协议通用的 API 核心.  
只含有最基础的 `interface` 和 `abstract class`. 接口和抽象类的实现均由 *协议模块* 完成(见下文).  
**插件都应参考此模块**

#### mirai-core-qqandroid
Android QQ 客户端协议的实现. 版本 8.2.7 (2020 年 3 月).  
正在持续开发中, 已支持功能列表: [Project](https://github.com/mamoe/mirai/projects/3)

#### mirai-core-timpc
PC TIM 客户端协议的实现. 登录协议版本 1.0.3 (2016 年), 功能协议版本 2.3.2 (2020 年).  
**不再更新**

### mirai-api-http

HTTP API 框架. 让所有语言都能使用 Mirai.  
[README](https://github.com/mamoe/mirai-api-http)

### mirai-console

控制台插件框架. 加载 Kotlin/Java 插件, 额外提供符合 Java 设计习惯的 API, 并可选加载 `mirai-api-http` 模块以支持更多语言的插件.

## 核心架构

快速了解核心架构.

面向对象的 mirai 在结构上实际很简单. 
在 `Kotlin`, mirai 提供了大量的扩展函数以让使用者能简单地主观猜测 API 而不需要 API 文档:
```kotlin
// 向监听到的消息回复: evnet.reply(...)
// 引用一个消息: message.quote()
// at 一个人: sender.at()
// Xml 消息: XmlMessage(...)
```

### Logger
Mirai 维护多平台的日志系统.  
JVM 控制台端实现为 `println`, Android 端实现为 `android.util.Log`.  
日志系统可被覆盖.
[查看详细说明(源码)](https://github.com/mamoe/mirai/tree/master/mirai-core/src/commonMain/kotlin/net.mamoe.mirai/utils/MiraiLogger.kt)

### 机器人对象

Bot 是 Mirai 的入口点, 启动 Mirai 总是从构造 Bot 开始.  
一个 Bot 实例即为一个机器人.

简要组成:

```kotlin
abstract class Bot : CoroutineScope {
  abstract val uin: Long
  abstract val logger: MiraiLogger

  abstract val qqs: ContactList<QQ>
  abstract fun getFriend(id: Long): QQ

  abstract val groups: ContactList<Group>
  abstract fun getGroup(id: Long): Group

  abstract suspend fun login()

  abstract suspend fun addFriend(id: Long, ...): ...
}
```

### 联系人结构

![Contact Structure](.github/Contact%20Structure.png)

#### Contact
Contact (联系人) 为所有可发送消息的对象的基类. 其子类包含 `QQ`, `Group`, `Member`.

```kotlin
interface Contact : CoroutineScope {
    @WeakRefProperty
    val bot: Bot

    val id: Long
    
    suspend fun sendMessage(message: MessageChain)
    suspend fun sendMessage(message: ...)
    
    suspend fun uploadImage(image: ExternalImage): Image
}
```
#### QQ

```kotlin
interface QQ : Contact, CoroutineScope {
    override val id: Long

    val nick: String
}
```

#### Group

```kotlin
interface Group : Contact, CoroutineScope {
    override val id: Long
    val owner: Member
    val botPermission: MemberPermission

    val members: ContactList<Member>
    operator fun get(id: Long): Member
    fun getOrNull(id: Long): Member?
    operator fun contains(id: Long): Boolean

    /* 对 var 的修改将会上传到服务器 */
    var name: String
    var announcement: String
    var muteAll: Boolean
    var confessTalk: Boolean
    var allowMemberInvite: Boolean
    var autoApprove: Boolean
    var anonymousChat: Boolean
    
    suspend fun quit(): Boolean
}
```

#### Member

```kotlin
interface Member : QQ, Contact {
    @WeakRefProperty
    val group: Group

    val permission: MemberPermission
    
    /* 对 var 的修改将会上传到服务器 */
    var groupCard: String
    var specialTitle: String

    suspend fun mute(durationSeconds: Int): Boolean
    suspend fun unmute(): Boolean
    suspend fun kick(message: String = ""): Boolean
}
```

### 消息
mirai 支持多元素组成的消息: [Message](https://github.com/mamoe/mirai/blob/master/mirai-core/src/commonMain/kotlin/net.mamoe.mirai/message/data/Message.kt)

### 事件

**请直接阅读源码内的注解**

事件监听: [subscribe.kt](https://github.com/mamoe/mirai/blob/master/mirai-core/src/commonMain/kotlin/net.mamoe.mirai/event/subscriber.kt)<!-- @IGNORE PREVIOUS: link -->

消息监听 DSL: [subscribeMessages.kt](https://github.com/mamoe/mirai/tree/master/mirai-core/src/commonMain/kotlin/net.mamoe.mirai/event/subscribeMessages.kt)<!-- @IGNORE PREVIOUS: link -->

同步（线性）事件监听: [linear.kt](https://github.com/mamoe/mirai/tree/master/mirai-core/src/commonMain/kotlin/net.mamoe.mirai/event/linear.kt)<!-- @IGNORE PREVIOUS: link -->

查看可用事件列表: [BotEvents](https://github.com/mamoe/mirai/tree/master/mirai-core/src/commonMain/kotlin/net.mamoe.mirai/event/events/BotEvents.kt)<!-- @IGNORE PREVIOUS: link -->