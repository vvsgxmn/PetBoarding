# 基于SpringBoot+Vue的宠物寄养机构管理系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向宠物寄养机构与宠物主人的宠物寄养机构管理平台，针对传统寄养门店服务项目展示不规范、预约沟通成本高、在院照料过程缺乏记录以及多端协同难等痛点，将服务发布、在线预约、订单支付、日常照料与评价反馈纳入统一数字平台，构建“服务浏览—预约审核—支付寄养—照料记录—评价回复”的标准化机构寄养闭环。

系统采用 SpringBoot + Vue3 前后端分离架构，结合 Spring Security、JWT 与 Pinia 实现无状态鉴权与状态管理，严格隔离宠物主人、机构管理员与平台管理员三类角色权限；内置预约审核触发订单生成、服务状态流转校验、每日照料日志同步及图片文件存储等机制，适合作为毕业设计、课程设计与垂直服务业信息化实践参考。

## 主要功能模块

- **多角色安全认证与接口文档**：基于 Spring Security 与 JWT 实现注册登录与角色鉴权，集成 Knife4j 提供在线接口调试支持
- **宠物档案与图片上传**：宠物主人可创建、编辑和删除名下宠物档案，结合文件上传功能维护宠物照片与基础护理信息
- **寄养服务浏览与筛选**：前台展示机构发布的各类寄养套餐服务，支持主人按服务类型筛选并查看收费标准与详情
- **在线预约申请与进度跟踪**：宠物主人选择对应宠物与寄养服务后提交预约申请，并在我的预约页面实时查看审核状态
- **预约转订单与模拟支付**：机构审核通过预约后自动生成服务订单，支持模拟支付确认及寄养中、已完成等状态流转
- **机构日常照料记录管理**：机构管理员每日登记宠物喂食、清洁与健康照料情况，宠物主人端可同步查阅照料日志
- **服务评价与机构回复**：订单完成后宠物主人可对本次寄养服务进行评分与评价反馈，机构管理员可在后台进行回复处理
- **机构服务套餐与运营管理**：机构后台支持寄养服务上下架与编辑维护，统一受理预约审核、订单调度与照料记录录入
- **平台管理员用户管控**：平台超级管理员拥有全量用户管理视角，可维护宠物主人与机构管理员账号状态及角色权限

## 技术架构

- **后端**：Spring Boot 2.7.18 + Spring Security + MyBatis-Plus + JWT + Knife4j + Lombok
- **前端**：Vue 3 + Vue Router + Pinia + Element Plus + TypeScript + Vite
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petboarding/01-%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="01-登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petboarding/02-%E9%A6%96%E9%A1%B5.png" alt="02-首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petboarding/03-%E5%AF%84%E5%85%BB%E6%9C%8D%E5%8A%A1%E5%88%97%E8%A1%A8.png" alt="03-寄养服务列表" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petboarding/04-%E6%88%91%E7%9A%84%E5%AE%A0%E7%89%A9.png" alt="04-我的宠物" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petboarding/05-%E6%88%91%E7%9A%84%E9%A2%84%E7%BA%A6.png" alt="05-我的预约" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petboarding/06-%E6%9C%BA%E6%9E%84%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86.png" alt="06-机构服务管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petboarding/07-%E6%9C%BA%E6%9E%84%E9%A2%84%E7%BA%A6%E7%AE%A1%E7%90%86.png" alt="07-机构预约管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petboarding/08-%E6%9C%BA%E6%9E%84%E8%AE%A2%E5%8D%95%E7%AE%A1%E7%90%86.png" alt="08-机构订单管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petboarding/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petboarding/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/petboarding/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
