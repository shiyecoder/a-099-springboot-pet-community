# 基于SpringBoot+Vue的基于springboot电子宠物社区设计与实现

**项目编号** `A-099`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-099，基于SpringBoot+Vue的基于springboot电子宠物社区设计与实现」。具体材料以回复为准。

## 项目简介

随着互联网的快速发展和人们生活水平的提高，宠物已经成为许多家庭的重要成员。宠物主人对宠物相关信息的交流、分享以及服务需求日益增长。然而，目前市场上缺乏一个集宠物社区交流、宠物信息管理、宠物知识科普、宠物领养发布等功能于一体的综合性平台。本项目旨在基于SpringBoot框架，设计并实现一个电子宠物社区系统，为宠物爱好者提供一个便捷、高效的线上交流与服务平台。

搭建一个功能完善、界面友好的宠物社区Web平台。

实现用户管理、宠物信息管理、社区互动、宠物领养、宠物百科等核心功能模块。

采用前后端分离架构，后端基于SpringBoot，前端基于Vue.js。

#### 适用角色

- **管理员（Admin）**　系统管理者，拥有最高权限，负责用户管理、内容审核、系统配置等。
- **普通用户（User）**　注册用户，可以发布帖子、管理宠物、浏览社区、参与互动等。
- **游客（Guest）**　未注册用户，仅能浏览部分公开内容，不可参与互动。

#### 核心功能

- **功能描述**　用户通过填写用户名、密码、确认密码、邮箱、手机号等信息完成注册。

**用户管理（管理员）**

- **功能描述**　管理员可查看所有用户列表，并对用户进行管理操作。
- 用户列表查询（支持按用户名、邮箱、状态筛选）。

- **输入项**　宠物名称、宠物品种、宠物类型（猫/狗/兔/鸟/鱼/其他）、性别、年龄、体重、宠物照片、健康状况、宠物简介。

- **业务规则**　删除前需二次确认，逻辑删除（保留数据库记录）。

- **展示方式**　卡片式展示，包含宠物头像、名称、品种、年龄。

- **展示内容**　宠物照片轮播、基本信息、健康状况、宠物简介、主人信息。

**发布帖子**

- **功能描述**　用户可在社区发布帖子，分享宠物日常、养宠经验等。
- **输入项**　帖子标题、帖子内容（支持富文本编辑）、帖子分类、配图（最多9张）、关联宠物（可选）。

- **排序方式**　最新发布、最多点赞、最多评论、最多浏览。

- **展示内容**　标题、作者信息（头像+昵称）、发布时间、内容、配图、点赞数、评论数、浏览数。

- **功能描述**　用户可删除自己发布的帖子，管理员可删除任意帖子。

- **功能描述**　管理员可对用户发布的帖子进行审核。

- **输入项**　宠物名称、宠物品种、宠物类型、年龄、性别、健康状况、是否绝育、领养要求、联系方式、宠物照片（最多6张）、详细描述。

**领养信息列表**

- **功能描述**　展示所有已审核通过的领养信息。
- **展示内容**　宠物照片、名称、品种、年龄、发布人城市、发布时间。

- **展示内容**　宠物完整信息、领养要求、发布人信息（脱敏处理）。

**领养申请管理**

- **功能描述**　发布人可查看并处理收到的领养申请。
- **业务规则**　同意某一申请后，该宠物状态变为"已领养"，其他申请自动拒绝。

- **功能描述**　管理员审核用户发布的领养信息。

- **操作**　新增分类、编辑分类、删除分类、调整排序。

- **功能描述**　展示用户的个人信息及动态汇总。

- **功能描述**　用户可查看自己发布的所有帖子。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/01.jpg)
[![演示视频 00:20](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/02.jpg)

[![演示视频 00:22](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/03.jpg)
[![演示视频 00:40](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/04.jpg)

[![演示视频 00:43](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/05.jpg)
[![演示视频 01:01](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/06.jpg)

[![演示视频 01:03](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/07.jpg)
[![演示视频 01:18](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/08.jpg)

[![演示视频 01:21](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/09.jpg)
[![演示视频 01:26](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-099/10.jpg)

图片来自演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-099」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
