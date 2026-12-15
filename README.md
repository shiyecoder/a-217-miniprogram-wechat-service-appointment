# 基于SpringBoot+微信小程序的中小学课后服务预约与管理系统功能设计文档

**项目编号** `A-217`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-217，基于SpringBoot+微信小程序的中小学课后服务预约与管理系统功能设计文档」。具体材料以回复为准。

## 项目简介

为管理员提供课程、公共、菜单、角色、公告、学校等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　课程发布与名额、按年级浏览、在线报名缴费、报名名单与考勤、请假调课申请、班级管理。

后端由 AdminController、GlobalExceptionHandler 承载，对应前端页面 1 个。

#### 适用角色

- **管理员**　系统最高权限，负责全局监管、用户管理、数据维护、统计分析。
- **普通用户**　注册登录后使用系统的核心业务功能。

#### 核心功能

- **双端协同**　微信小程序面向学生和教师日常使用，Web管理后台面向管理员进行数据管理和统计分析。

管理后台登录页面采用左右分栏布局，左侧展示系统品牌背景图，右侧为登录表单。

- **数据表格**　展示课程编号、课程名称、课程类型、授课教师、上课时间、上课地点、报名人数/人数上限、状态。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。

- **预约时间窗口检查**　验证当前时间是否在reserve_start和reserve_end之间。

管理员可以在Web后台查看所有预约记录，支持按课程名称、学生姓名、预约状态等条件筛选，并支持人工补录预约和导出CSV功能。

后端菜单表中的perms字段定义了权限标识（如course:list、user:student:list），前端通过判断用户的权限列表控制按钮和操作的显示。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

通过Spring Security的SecurityFilterChain配置白名单路径（/auth/login、/uploads/）。

- **CSRF攻击**　JWT Token验证、Spring Security禁用CSRF（无状态架构）。

静态资源（上传文件）通过WebMvcConfig配置直接由Spring MVC提供服务。

#### 业务流程与规则

系统采用Spring Security + JWT实现无状态认证。用户通过用户名和密码登录后，后端验证通过Spring Security的AuthenticationManager，验证成功后生成JWT令牌返回给前端。前端在后续请求中携带该令牌进行身份认证。

管理员通过Web后台创建和管理课程，系统在创建和更新课程时自动检测教师时间冲突。

管理员通过Web后台发布通知公告，可以指定发布对象（全部用户、仅学生、仅教师、仅管理员）和目标学校。学生和教师通过小程序端查看通知列表和详情。

## 界面截图

[![Web管理端登录页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/01.jpg)
[![Web管理端课程管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/02.jpg)

[![小程序课程列表页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/03.jpg)
[![小程序课程详情与预约页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/04.jpg)

[![Web管理端预约管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/05.jpg)
[![教师端考勤管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/06.jpg)

[![教师端填写课堂反馈页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/07.jpg)
[![Web管理端异常事件管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/08.jpg)

[![Web管理端数据看板页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/09.jpg)
[![学生预约课程测试截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-217/10.jpg)

图片来自项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-217」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
