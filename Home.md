一轻量级http游戏服务器端

**db设计**: 

* demo-ins-x: 实例库

* demo-conf: 配置库

 
***
包结构：
* `com.ppgames.core`: 核心部分

* `com.ppgames.demo`: 游戏demo

* `com.ppgames.util`: 工具集
***

主要类：

* `GateWay`: 网关，接收http消息

* `GameReq`: 简单封装Http请求

* `GameResp`: 简单封装Http响应

* `GameAct`: 业务逻辑抽象

* `GameActs`: 业务逻辑集合

* `HeartBeat`: 客户端心跳，间隔可配

* `DbSaveTask`: db落地线程，每5分钟存库

* `LogTask`: 日志线程

***

**TODO**: 

* 消息重新封装

* 缓存结构优化

* 整理wiki