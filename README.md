# 客诉工单与服务质量分析系统

**项目编号** `050`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 050，客诉工单与服务质量分析系统」。具体材料以回复为准。

## 项目简介

面向具有售后服务团队的中小企业，集中受理电话、门店、邮件等渠道的客户投诉，完成分类定级、工单分派、限时处理、跨部门协同、客户确认、回访和服务质量统计。系统不接入呼叫中心和自然语言智能分析，保证毕设可独立实现。

#### 适用角色

- **客户**　提交投诉、补充证据、查看进度、确认处理结果和评价。
- **责任部门处理人**　接收工单、提交方案、记录处理过程和结果。
- **客服组长/质量经理**　分派、升级、审核、重开、分析问题和督促整改。
- **系统管理员**　管理组织、用户、角色、菜单、字典、公告和日志。

#### 核心功能

**客户与服务对象档案**

维护客户姓名、联系方式、客户类型、所属区域和服务历史。可维护产品、服务项目、门店或订单等投诉关联对象。按手机号和关联对象查询历史客诉，提示短期内相似重复投诉。

**投诉受理**

客户门户或客服登记投诉渠道、主题、内容、诉求、发生时间和地点。客服核实联系方式、关联对象和事实概况，可标记无效或重复工单。

系统按选定分类自动带出建议级别和 SLA，客服组长可调整并说明原因。

处理人可以接单或申请退回，退回必须填写依据并由组长确认。

**处理过程与客户沟通**

记录调查情况、内部意见、解决方案、计划完成时间和处理附件。内部备注与客户可见回复分开存储，防止内部信息误展示。

**结果审核与客户确认**

审核通过后向客户展示处理结果，客户可接受或提出异议。客户超期未确认时可按规则自动进入待回访，不能静默删除。

**重开与回访评价**

客户对结果不认可或问题复发时可申请重开，关联原工单处理记录。客服完成回访，记录是否解决、满意度、意见和后续行动。多次重开、低满意度和重大投诉自动进入质量复盘清单。

**整改与知识库**

质量经理将共性问题转为整改任务，指定部门、措施、期限和验收人。将成熟解决方案整理为内部知识条目，支持分类、关键词和启停管理。

**系统管理**

提供组织、用户、角色、菜单、字典、公告、SLA 参数和日志管理。客户仅查看本人投诉，部门人员仅查看本部门主办或协办工单。

**数据统计需求**

首页展示待受理、处理中、即将超时、已超时、待回访和本月投诉量。图表包括投诉趋势、渠道占比、问题类别、部门时效、一次解决率、重开率、满意度和共性问题排行。

#### 业务流程与规则

**关键业务流程与规则**

投诉提交 → 客服核实 → 分类分级 → 分派接单 → 调查处理 → 结果审核 → 客户确认 → 回访归档。超时、转派、退回、延时和重开必须记录原因和完整时间链。未完成客户确认或回访的工单不能直接进入最终归档状态。

- **主流程**　待受理→已分派→处理中→待审核→待客户确认→待回访→已归档。

#### 系统设计

**技术与运行要求**

数据库采用 MySQL 8，运行环境为 JDK 17、Node.js 18、Maven 3.9。采用前后端分离模式，统一响应、分页、异常、校验、时间格式和权限。所有列表分页，菜单按角色动态生成，工单流转和敏感修改写入日志。

#### 可演示的业务场景

**验收范围**

实现受理、分类、分派、协办、处理、预警、审核、确认、重开、回访、整改和统计闭环。测试数据覆盖多渠道、重复投诉、高等级投诉、超时升级、延时审批和多次重开。不要求呼叫中心、真实邮件短信、在线支付、情感分析和自动责任判定。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/050/10.jpg)

### 功能要点

- 客户与服务对象档案

- 投诉受理

- 工单分派与接单

- 处理过程与客户沟通

- 时限预警与升级

- 结果审核与客户确认

- 重开与回访评价

- 整改与知识库

### 演示视频

原项目包含演示视频。联系时发送「领取项目 050」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
