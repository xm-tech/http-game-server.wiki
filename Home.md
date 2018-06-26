一轻量级分服 http 游戏服务器端，json 作为数据协议，游戏运行时所有玩家数据放内存，每5分钟落地到 mysql

***


db设计: 

* demo-ins-x: 实例库

* demo-conf: 配置库

 
***
包结构：
* `com.xxgames.core`: 核心部分
* `com.xxgames.demo`: 游戏demo，一个简单的经营挂机，比拼类游戏
* `com.xxgames.demo.model.handler`: 具体的消息处理逻辑，每1个类对应一条消息
* `com.xxgames.demo.model.battle`: 战斗比拼模块
* `com.xxgames.demo.model.chat`: 简单聊天
* `com.xxgames.demo.model.quest`: 任务
* `com.xxgames.util`: 工具集
***

主要组件：
* `GameContextListener` & `GameInitializer` : 游戏初始化

* `GateWay`: 网关，接收http消息

* `GameReq`: 简单封装Http请求

* `GameResp`: 简单封装Http响应

* `GameAct`: 业务逻辑抽象

* `GameActs`: 业务逻辑集合

* `HeartBeat`: 客户端心跳包

* `DbSaveTask`: db落地任务，每5分钟内存数据存库

* `LogTask`: 日志任务

* `AsynService`: 线程池

* `AbstractDataSource`: 数据源封装

***

**TODO**: 

* 消息重新封装

* 缓存结构改造

* 包结构整理

* wiki 整理

* 数据库可靠性设计，比如主从，集群。

* 用 maven 管理依赖