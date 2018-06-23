一轻量级http游戏服务器端

***
包结构：
***

主要类：

**GateWay**: 网关，接收http消息

**GameReq**: 简单封装Http请求

**GameResp**: 简单封装Http响应

**GameAct**: 业务逻辑抽象

**GameActs**: 业务逻辑集合

**HeartBeat**: 客户端心跳，间隔可配

**DbSaveTask**: db落地线程，每5分钟存库

***

**TODO**: 

消息重新封装

缓存结构优化

整理wiki