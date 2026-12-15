# 基于SpringBoot+Vue的景区智慧导览与语音讲解系统

**项目编号** `NEW-044`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-044，基于SpringBoot+Vue的景区智慧导览与语音讲解系统」。具体材料以回复为准。

## 项目简介

提供电子地图、POI 讲解、推荐路线与实时公告，游客扫码或靠近自动播放讲解，景区可按位置推送临时通知，后台统计各点位热度。

游客进景区后不知道往哪走，租讲解器要押金、还机器排队。景区想把新修的步道、临时的演出推给游客，也没有触达渠道。

#### 适用角色

- **游客**　看地图、听讲解、选路线、接收公告。
- **景区运营**　POI 与讲解维护、路线配置、公告推送。
- **导游**　上传自定义讲解、带团模式。

#### 核心功能

**地图导览**

- **电子地图**　缩放拖动，展示当前位置与 POI。
- **自动播放**　进入触发半径自动播讲解。
- **路线导航**　选路线后按顺序指引。

**内容管理**

- **POI 维护**　地图打点、上传讲解。
- **路线配置**　拖拽点位生成路线。
- **公告推送**　按区域与时间推送。

**数据统计**

- **点位热度**　播放次数与完播率。
- **客流分布**　按小时统计在线人数。

#### 业务流程与规则

**核心业务流程**

运营在地图上标注 POI（景点、卫生间、餐饮、出入口）并录讲解。配置推荐路线（经典 2 小时、亲子半日等）。游客扫码进入，授权定位后看到当前位置与周边 POI。靠近 POI 自动播放讲解，也可点击播放。景区发布临时公告，按区域推送给在园游客。后台统计各 POI 播放次数与停留时长。

**关键业务规则**

同一游客同一 POI 10 分钟内只自动播放一次。紧急公告优先展示且不可关闭，需游客确认。导游上传的讲解需审核通过后才对其他游客可见。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **点位**　相关记录包括名称、景点、卫生间、餐饮、出入口、服务点、经度、纬度、触发半径米、文字介绍、语音讲解。
- **推荐路线**　相关记录包括路线名、主题、建议时长分钟、点位顺序、总距离 km。
- **景区公告**　相关记录包括标题、内容、推送区域、开始、结束、普通、重要、紧急。
- **讲解播放**　相关记录包括点位、游客、播放时间、播放秒数、是否听完。
- **导游自定义讲解**　相关记录包括导游、点位、语音、待审、通过、驳回。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用点位、推荐路线、景区公告定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-044/10.jpg)

### 功能要点

- 地图导览

- 内容管理

- 数据统计

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-044」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
