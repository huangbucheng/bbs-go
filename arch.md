# bbs-go 系统架构
## 1. 系统模块结构图

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              BBS-GO 社区系统架构                                  │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                 │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐             │
│  │   Site (前台)    │    │  Admin (后台)   │    │  Server (API)   │             │
│  │   Nuxt.js/Vue   │    │   Vue + Arco    │    │   Golang/Iris   │             │
│  └────────┬────────┘    └────────┬────────┘    └────────┬────────┘             │
│           │                      │                      │                       │
│           └──────────────────────┼──────────────────────┘                       │
│                                  ▼                                              │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                           API 路由层 (Router)                             │  │
│  │  ┌────────────────────────┐    ┌────────────────────────────────────┐    │  │
│  │  │     /api (前台接口)     │    │      /api/admin (后台接口)          │    │  │
│  │  ├────────────────────────┤    ├────────────────────────────────────┤    │  │
│  │  │ • TopicController      │    │ • UserController                   │    │  │
│  │  │ • ArticleController    │    │ • RoleController                   │    │  │
│  │  │ • UserController       │    │ • MenuController                   │    │  │
│  │  │ • CommentController    │    │ • ArticleController                │    │  │
│  │  │ • LoginController      │    │ • TopicController                  │    │  │
│  │  │ • FavoriteController   │    │ • SysConfigController              │    │  │
│  │  │ • LikeController       │    │ • ForbiddenWordController          │    │  │
│  │  │ • CheckinController    │    │ • OperateLogController             │    │  │
│  │  │ • FansController       │    │ • ...                              │    │  │
│  │  │ • SearchController     │    │                                    │    │  │
│  │  └────────────────────────┘    └────────────────────────────────────┘    │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                  │                                              │
│                                  ▼                                              │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                         中间件层 (Middleware)                             │  │
│  │  • Install (安装检测)  • AdminAuth (管理员认证)  • CORS (跨域)             │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                  │                                              │
│                                  ▼                                              │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                          服务层 (Services)                                │  │
│  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐     │  │
│  │  │ 用户服务      │ │ 内容服务      │ │ 互动服务      │ │ 系统服务      │     │  │
│  │  ├──────────────┤ ├──────────────┤ ├──────────────┤ ├──────────────┤     │  │
│  │  │UserService   │ │TopicService  │ │CommentService│ │SysConfigSvc  │     │  │
│  │  │UserTokenSvc  │ │ArticleService│ │FavoriteService│ │MenuService  │     │  │
│  │  │UserFollowSvc │ │TagService    │ │UserLikeService│ │RoleService  │     │  │
│  │  │CheckInService│ │TopicNodeSvc  │ │MessageService│ │OperateLogSvc│     │  │
│  │  │UserScoreLogSvc│ │UploadService│ │UserReportSvc │ │DictService  │     │  │
│  │  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘     │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                  │                                              │
│                                  ▼                                              │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                          缓存层 (Cache)                                   │  │
│  │  UserCache │ TopicCache │ TagCache │ SysConfigCache │ ForbiddenWordCache │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                  │                                              │
│                                  ▼                                              │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                        数据访问层 (Repositories)                          │  │
│  │  UserRepository │ TopicRepository │ ArticleRepository │ CommentRepository │  │
│  │  TagRepository  │ RoleRepository  │ MenuRepository    │ SysConfigRepository│  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
│                                  │                                              │
│                                  ▼                                              │
│  ┌──────────────────────────────────────────────────────────────────────────┐  │
│  │                          数据库 (MySQL/GORM)                              │  │
│  └──────────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 功能模块划分

| 模块 | 说明 |
|------|------|
| **用户模块** | 注册/登录、用户信息、积分、签到、关注/粉丝 |
| **内容模块** | 话题(Topic)、文章(Article)、标签(Tag)、节点(TopicNode) |
| **互动模块** | 评论、点赞、收藏、消息通知、举报 |
| **权限模块** | 角色、菜单、API权限、用户角色关联 |
| **系统模块** | 系统配置、字典、友链、操作日志、违禁词 |

---

## 2. 数据库 Schema 关系图

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                               BBS-GO 数据库 ER 图                                        │
└─────────────────────────────────────────────────────────────────────────────────────────┘

                              ┌─────────────────────┐
                              │      t_user         │
                              ├─────────────────────┤
                              │ id (PK)             │
                              │ type                │
                              │ phone               │
                              │ username            │
                              │ email               │
                              │ nickname            │
                              │ avatar              │
                              │ password            │
                              │ score               │
                              │ status              │
                              │ topic_count         │
                              │ comment_count       │
                              │ follow_count        │
                              │ fans_count          │
                              └──────────┬──────────┘
                                         │
         ┌───────────────┬───────────────┼───────────────┬───────────────┬───────────────┐
         │               │               │               │               │               │
         ▼               ▼               ▼               ▼               ▼               ▼
┌────────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐
│ t_user_token   │ │ t_check_in │ │t_user_score│ │t_user_follow│ │ t_user_feed│ │t_user_role │
├────────────────┤ ├────────────┤ │   _log     │ ├────────────┤ ├────────────┤ ├────────────┤
│ id (PK)        │ │ id (PK)    │ ├────────────┤ │ id (PK)    │ │ id (PK)    │ │ id (PK)    │
│ token          │ │ user_id(FK)│ │ id (PK)    │ │ user_id(FK)│ │ user_id(FK)│ │ user_id(FK)│
│ user_id (FK)   │ │ latest_day │ │ user_id(FK)│ │ other_id   │ │ data_id    │ │ role_id(FK)│
│ expired_at     │ │ consec_days│ │ source_type│ │ status     │ │ data_type  │ └────────────┘
│ status         │ └────────────┘ │ score      │ └────────────┘ │ author_id  │       │
└────────────────┘                └────────────┘                └────────────┘       │
                                                                                     ▼
                                                                            ┌────────────┐
                                                                            │  t_role    │
                                                                            ├────────────┤
                                                                            │ id (PK)    │
                                                                            │ type       │
                                                                            │ name       │
                                                                            │ code       │
                                                                            └─────┬──────┘
                                                                                  │
                                                                                  ▼
                                                                            ┌────────────┐
                                                                            │t_role_menu │
                                                                            ├────────────┤
                                                                            │ id (PK)    │
                                                                            │ role_id(FK)│
                                                                            │ menu_id(FK)│
                                                                            └─────┬──────┘
                                                                                  │
                                                                                  ▼
                                                                            ┌────────────┐
                                                                            │  t_menu    │
                                                                            ├────────────┤
                                                                            │ id (PK)    │
                                                                            │ parent_id  │
                                                                            │ type       │
                                                                            │ name       │
                                                                            │ path       │
                                                                            └─────┬──────┘
                                                                                  │
                                                                                  ▼
                                                                            ┌────────────┐
                                                                            │ t_menu_api │
                                                                            ├────────────┤
                                                                            │ id (PK)    │
                                                                            │ menu_id(FK)│
                                                                            │ api_id(FK) │
                                                                            └─────┬──────┘
                                                                                  │
                                                                                  ▼
                                                                            ┌────────────┐
                                                                            │   t_api    │
                                                                            ├────────────┤
                                                                            │ id (PK)    │
                                                                            │ name       │
                                                                            │ method     │
                                                                            │ path       │
                                                                            └────────────┘

═══════════════════════════════════════════════════════════════════════════════════════════

                        【内容模块关系】

┌────────────────┐                              ┌────────────────┐
│    t_topic     │                              │   t_article    │
├────────────────┤                              ├────────────────┤
│ id (PK)        │                              │ id (PK)        │
│ type           │                              │ user_id (FK)   │──────┐
│ node_id (FK)   │──┐                           │ title          │      │
│ user_id (FK)   │──┼──────────┐                │ content        │      │
│ title          │  │          │                │ content_type   │      │
│ content        │  │          │                │ status         │      │
│ content_type   │  │          │                │ view_count     │      │
│ recommend      │  │          │                │ comment_count  │      │
│ sticky         │  │          │                │ like_count     │      │
│ view_count     │  │          │                └───────┬────────┘      │
│ comment_count  │  │          │                        │               │
│ like_count     │  │          │                        ▼               │
│ status         │  │          │                ┌────────────────┐      │
└───────┬────────┘  │          │                │ t_article_tag  │      │
        │           │          │                ├────────────────┤      │
        │           │          │                │ id (PK)        │      │
        ▼           │          │                │ article_id(FK) │      │
┌────────────────┐  │          │                │ tag_id (FK)    │──┐   │
│  t_topic_tag   │  │          │                │ status         │  │   │
├────────────────┤  │          │                └────────────────┘  │   │
│ id (PK)        │  │          │                                    │   │
│ topic_id (FK)  │──┘          │                                    │   │
│ tag_id (FK)    │─────────────┼────────────────────────────────────┘   │
│ status         │             │                                        │
└────────────────┘             │         ┌────────────────┐             │
                               │         │     t_tag      │             │
┌────────────────┐             │         ├────────────────┤             │
│  t_topic_node  │             │         │ id (PK)        │◄────────────┘
├────────────────┤             │         │ name           │
│ id (PK)        │◄────────────┘         │ description    │
│ name           │                       │ status         │
│ description    │                       └────────────────┘
│ logo           │
│ sort_no        │
│ status         │
└────────────────┘

═══════════════════════════════════════════════════════════════════════════════════════════

                        【互动模块关系】

┌────────────────┐     ┌────────────────┐     ┌────────────────┐     ┌────────────────┐
│   t_comment    │     │  t_favorite    │     │  t_user_like   │     │   t_message    │
├────────────────┤     ├────────────────┤     ├────────────────┤     ├────────────────┤
│ id (PK)        │     │ id (PK)        │     │ id (PK)        │     │ id (PK)        │
│ user_id (FK)   │     │ user_id (FK)   │     │ user_id (FK)   │     │ from_id        │
│ entity_type    │     │ entity_type    │     │ entity_id      │     │ user_id (FK)   │
│ entity_id      │     │ entity_id      │     │ entity_type    │     │ title          │
│ content        │     └────────────────┘     └────────────────┘     │ content        │
│ content_type   │                                                   │ type           │
│ quote_id       │     entity_type: topic/article/comment            │ status         │
│ like_count     │                                                   └────────────────┘
│ comment_count  │
│ status         │
└────────────────┘

═══════════════════════════════════════════════════════════════════════════════════════════

                        【系统模块】

┌────────────────┐     ┌────────────────┐     ┌────────────────┐     ┌────────────────┐
│  t_sys_config  │     │ t_operate_log  │     │ t_user_report  │     │t_forbidden_word│
├────────────────┤     ├────────────────┤     ├────────────────┤     ├────────────────┤
│ id (PK)        │     │ id (PK)        │     │ id (PK)        │     │ id (PK)        │
│ key            │     │ user_id (FK)   │     │ data_id        │     │ type           │
│ value          │     │ op_type        │     │ data_type      │     │ word           │
│ name           │     │ data_type      │     │ user_id (FK)   │     │ remark         │
│ description    │     │ data_id        │     │ reason         │     └────────────────┘
└────────────────┘     │ description    │     │ audit_status   │
                       │ ip             │     └────────────────┘
┌────────────────┐     └────────────────┘
│    t_link      │                           ┌────────────────┐     ┌────────────────┐
├────────────────┤     ┌────────────────┐     │  t_dict_type   │     │    t_dict      │
│ id (PK)        │     │  t_email_code  │     ├────────────────┤     ├────────────────┤
│ url            │     ├────────────────┤     │ id (PK)        │◄────│ type_id (FK)   │
│ title          │     │ id (PK)        │     │ name           │     │ id (PK)        │
│ summary        │     │ user_id (FK)   │     │ code           │     │ parent_id      │
│ status         │     │ email          │     │ status         │     │ name           │
└────────────────┘     │ code           │     └────────────────┘     │ label          │
                       │ token          │                            │ value          │
                       │ used           │                            └────────────────┘
                       └────────────────┘
```

### 核心表关系说明

| 关系 | 说明 |
|------|------|
| `User` ↔ `Topic/Article` | 一对多：用户发布多个话题/文章 |
| `User` ↔ `Comment` | 一对多：用户发布多条评论 |
| `Topic/Article` ↔ `Tag` | 多对多：通过 `TopicTag/ArticleTag` 关联 |
| `Topic` ↔ `TopicNode` | 多对一：话题属于某个节点 |
| `User` ↔ `Role` | 多对多：通过 `UserRole` 关联 |
| `Role` ↔ `Menu` | 多对多：通过 `RoleMenu` 关联 |
| `Menu` ↔ `Api` | 多对多：通过 `MenuApi` 关联 |
| `User` ↔ `UserFollow` | 自关联：用户关注用户 |
| `Comment/Favorite/UserLike` | 多态关联：通过 `entity_type` + `entity_id` 关联不同实体 |


这是一个很好的架构设计问题。让我先深入分析现有的 API 结构，然后给出完整的技术方案。



现在让我查看更多关于评论和收藏的服务，了解它们如何关联实体：

现在我已经充分了解了系统架构。让我为您设计一个完整的圈子功能技术方案。

---

# 圈子（Circle）功能技术设计方案

## 一、需求概述

| 需求项 | 描述 |
|--------|------|
| 圈子隔离 | 每个圈子是独立的子论坛，拥有独立的 TopicNode、Topic、Article 等内容 |
| 权限控制 | 用户需加入圈子后才能访问圈子内容、参与互动 |
| 低耦合 | 不修改 bbs-go 核心代码，通过外部逻辑层实现 |
| 非侵入 | 圈子层作为代理/网关，透明转发请求到 bbs-go |

---

## 二、架构设计

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                                   客户端请求                                         │
│                          Header: X-Circle-Id: <circle_id>                           │
└─────────────────────────────────────────────────────────────────────────────────────┘
                                         │
                                         ▼
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                              圈子逻辑层 (Circle Gateway)                             │
│  ┌─────────────────────────────────────────────────────────────────────────────┐   │
│  │                           请求拦截 & 解析                                    │   │
│  │  1. 解析 X-Circle-Id Header                                                 │   │
│  │  2. 解析 User Token (复用 bbs-go 的 token)                                   │   │
│  └─────────────────────────────────────────────────────────────────────────────┘   │
│                                         │                                           │
│                                         ▼                                           │
│  ┌─────────────────────────────────────────────────────────────────────────────┐   │
│  │                           权限校验模块                                       │   │
│  │  1. 用户是否已加入该圈子？                                                   │   │
│  │  2. 用户在圈子中的角色（成员/管理员/创建者）                                  │   │
│  │  3. 操作权限检查（读/写/管理）                                               │   │
│  └─────────────────────────────────────────────────────────────────────────────┘   │
│                                         │                                           │
│                                         ▼                                           │
│  ┌─────────────────────────────────────────────────────────────────────────────┐   │
│  │                         资源归属校验模块                                     │   │
│  │  1. 根据 API 类型解析目标资源（Topic/Article/Comment 等）                    │   │
│  │  2. 查询资源所属的 TopicNode                                                │   │
│  │  3. 校验 TopicNode 是否属于当前圈子                                         │   │
│  └─────────────────────────────────────────────────────────────────────────────┘   │
│                                         │                                           │
│                                         ▼                                           │
│  ┌─────────────────────────────────────────────────────────────────────────────┐   │
│  │                         请求转发 (Proxy)                                     │   │
│  │  校验通过后，透传请求到 bbs-go 服务                                          │   │
│  └─────────────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────────┘
                                         │
                                         ▼
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                              BBS-GO 核心服务 (不修改)                                │
└─────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 三、数据模型设计

### 3.1 新增表结构

```sql
-- 圈子表
CREATE TABLE `t_circle` (
    `id` bigint(20) NOT NULL AUTO_INCREMENT,
    `name` varchar(64) NOT NULL COMMENT '圈子名称',
    `description` varchar(1024) DEFAULT '' COMMENT '圈子描述',
    `logo` varchar(1024) DEFAULT '' COMMENT '圈子Logo',
    `cover` varchar(1024) DEFAULT '' COMMENT '圈子封面',
    `owner_id` bigint(20) NOT NULL COMMENT '创建者用户ID',
    `member_count` int(11) NOT NULL DEFAULT 0 COMMENT '成员数量',
    `topic_count` int(11) NOT NULL DEFAULT 0 COMMENT '帖子数量',
    `status` int(11) NOT NULL DEFAULT 0 COMMENT '状态：0正常 1禁用 2删除',
    `join_type` int(11) NOT NULL DEFAULT 0 COMMENT '加入方式：0公开 1需审批 2邀请制',
    `create_time` bigint(20) NOT NULL,
    `update_time` bigint(20) NOT NULL,
    PRIMARY KEY (`id`),
    KEY `idx_owner_id` (`owner_id`),
    KEY `idx_status` (`status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='圈子表';

-- 圈子成员表
CREATE TABLE `t_circle_member` (
    `id` bigint(20) NOT NULL AUTO_INCREMENT,
    `circle_id` bigint(20) NOT NULL COMMENT '圈子ID',
    `user_id` bigint(20) NOT NULL COMMENT '用户ID',
    `role` varchar(32) NOT NULL DEFAULT 'member' COMMENT '角色：owner/admin/member',
    `status` int(11) NOT NULL DEFAULT 0 COMMENT '状态：0正常 1待审批 2已拒绝 3已退出',
    `join_time` bigint(20) NOT NULL COMMENT '加入时间',
    `create_time` bigint(20) NOT NULL,
    PRIMARY KEY (`id`),
    UNIQUE KEY `idx_circle_user` (`circle_id`, `user_id`),
    KEY `idx_user_id` (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='圈子成员表';

-- 圈子与TopicNode关联表
CREATE TABLE `t_circle_node` (
    `id` bigint(20) NOT NULL AUTO_INCREMENT,
    `circle_id` bigint(20) NOT NULL COMMENT '圈子ID',
    `node_id` bigint(20) NOT NULL COMMENT 'TopicNode ID',
    `create_time` bigint(20) NOT NULL,
    PRIMARY KEY (`id`),
    UNIQUE KEY `idx_circle_node` (`circle_id`, `node_id`),
    UNIQUE KEY `idx_node_id` (`node_id`) -- 一个Node只能属于一个圈子
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='圈子节点关联表';
```

### 3.2 ER 关系图

```
┌────────────────┐         ┌────────────────────┐         ┌────────────────┐
│   t_circle     │         │  t_circle_member   │         │    t_user      │
├────────────────┤         ├────────────────────┤         │   (bbs-go)     │
│ id (PK)        │◄───┐    │ id (PK)            │    ┌───►├────────────────┤
│ name           │    │    │ circle_id (FK)     │────┘    │ id (PK)        │
│ owner_id (FK)  │────┼───►│ user_id (FK)       │─────────┤ ...            │
│ status         │    │    │ role               │         └────────────────┘
│ join_type      │    │    │ status             │
└────────────────┘    │    └────────────────────┘
        │             │
        │             │
        ▼             │
┌────────────────┐    │
│ t_circle_node  │    │
├────────────────┤    │
│ id (PK)        │    │
│ circle_id (FK) │────┘
│ node_id (FK)   │─────────────────────────────────────────┐
└────────────────┘                                         │
                                                           ▼
                                              ┌────────────────────┐
                                              │   t_topic_node     │
                                              │     (bbs-go)       │
                                              ├────────────────────┤
                                              │ id (PK)            │
                                              │ name               │
                                              │ ...                │
                                              └─────────┬──────────┘
                                                        │
                            ┌───────────────────────────┼───────────────────────────┐
                            │                           │                           │
                            ▼                           ▼                           ▼
                   ┌────────────────┐         ┌────────────────┐         ┌────────────────┐
                   │    t_topic     │         │   t_article    │         │   t_comment    │
                   │    (bbs-go)    │         │    (bbs-go)    │         │    (bbs-go)    │
                   ├────────────────┤         ├────────────────┤         ├────────────────┤
                   │ id (PK)        │         │ id (PK)        │         │ id (PK)        │
                   │ node_id (FK)   │         │ ...            │         │ entity_type    │
                   │ user_id        │         │                │         │ entity_id      │
                   │ ...            │         │                │         │ ...            │
                   └────────────────┘         └────────────────┘         └────────────────┘
```

---

## 四、API 资源归属分析

### 4.1 API 分类与 TopicNode 推导规则

| API 路径 | 方法 | 资源类型 | TopicNode 推导方式 |
|----------|------|----------|-------------------|
| `/api/topic/create` | POST | Topic | 请求参数 `nodeId` |
| `/api/topic/{topicId}` | GET | Topic | 查询 `Topic.NodeId` |
| `/api/topic/edit/{topicId}` | POST | Topic | 查询 `Topic.NodeId` |
| `/api/topic/delete/{topicId}` | POST | Topic | 查询 `Topic.NodeId` |
| `/api/topic/topics` | GET | Topic列表 | 请求参数 `nodeId` |
| `/api/topic/nodes` | GET | Node列表 | **需过滤**：只返回圈子内的节点 |
| `/api/topic/node` | GET | Node | 请求参数 `nodeId` |
| `/api/comment/create` | POST | Comment | 通过 `entityType` + `entityId` 反查 |
| `/api/comment/comments` | GET | Comment列表 | 通过 `entityType` + `entityId` 反查 |
| `/api/favorite/{topicId}` | GET | Favorite | 查询 `Topic.NodeId` |
| `/api/like/...` | POST | Like | 通过 `entityType` + `entityId` 反查 |
| `/api/article/*` | * | Article | **Article 无 NodeId**，需单独处理 |

### 4.2 资源归属查询链路

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                          资源 → TopicNode 查询链路                               │
└─────────────────────────────────────────────────────────────────────────────────┘

【直接关联】
  Topic ──────────────────────────────────────────────► NodeId (Topic.NodeId)

【间接关联 - Comment】
  Comment 
    ├─ entityType = "topic"  ──► Topic.Id ──► Topic.NodeId
    ├─ entityType = "article" ──► Article.Id ──► (需扩展，见下文)
    └─ entityType = "comment" ──► 递归查询父评论 ──► 最终找到 Topic/Article

【间接关联 - UserLike/Favorite】
  UserLike/Favorite
    ├─ entityType = "topic"   ──► Topic.Id ──► Topic.NodeId
    ├─ entityType = "article" ──► Article.Id ──► (需扩展)
    └─ entityType = "comment" ──► 递归查询 ──► Topic.NodeId

【Article 特殊处理】
  当前 Article 没有 NodeId 字段，有两种方案：
  方案A: 在圈子层维护 circle_article 关联表
  方案B: 圈子内不支持 Article，只支持 Topic（推荐，简化设计）
```

---

## 五、圈子层核心模块设计

### 5.1 目录结构

```
circle-gateway/
├── cmd/
│   └── main.go                    # 入口
├── internal/
│   ├── config/
│   │   └── config.go              # 配置
│   ├── models/
│   │   ├── circle.go              # 圈子模型
│   │   ├── circle_member.go       # 成员模型
│   │   └── circle_node.go         # 节点关联模型
│   ├── repositories/
│   │   ├── circle_repository.go
│   │   ├── member_repository.go
│   │   └── node_repository.go
│   ├── services/
│   │   ├── circle_service.go      # 圈子管理
│   │   ├── member_service.go      # 成员管理
│   │   └── permission_service.go  # 权限校验
│   ├── middleware/
│   │   ├── circle_auth.go         # 圈子权限中间件
│   │   └── resource_checker.go    # 资源归属校验
│   ├── proxy/
│   │   └── bbs_proxy.go           # 请求转发代理
│   ├── handlers/
│   │   ├── circle_handler.go      # 圈子API
│   │   └── member_handler.go      # 成员API
│   └── router/
│       └── router.go              # 路由配置
├── pkg/
│   └── bbsclient/
│       └── client.go              # bbs-go 客户端（查询资源）
└── go.mod
```

### 5.2 核心中间件伪代码

```go
// middleware/circle_auth.go
func CircleAuthMiddleware() iris.Handler {
    return func(ctx iris.Context) {
        // 1. 获取圈子ID
        circleId := ctx.GetHeader("X-Circle-Id")
        if circleId == "" {
            // 无圈子上下文，直接透传（访问公共区域）
            ctx.Next()
            return
        }

        // 2. 获取当前用户（复用 bbs-go 的 token）
        token := ctx.GetCookie("bbsgo_token")
        user, err := bbsclient.GetUserByToken(token)
        if err != nil {
            ctx.JSON(web.JsonError(errs.NotLogin()))
            return
        }

        // 3. 检查用户是否是圈子成员
        member := memberService.GetMember(circleId, user.Id)
        if member == nil || member.Status != StatusOk {
            ctx.JSON(web.JsonErrorMsg("您不是该圈子成员"))
            return
        }

        // 4. 存储上下文
        ctx.Values().Set("circleId", circleId)
        ctx.Values().Set("circleMember", member)
        ctx.Values().Set("user", user)

        ctx.Next()
    }
}
```

```go
// middleware/resource_checker.go
func ResourceCheckerMiddleware() iris.Handler {
    return func(ctx iris.Context) {
        circleId := ctx.Values().GetInt64("circleId")
        if circleId == 0 {
            ctx.Next()
            return
        }

        // 根据请求路径和参数，解析目标资源的 NodeId
        nodeId, err := resolveNodeId(ctx)
        if err != nil {
            ctx.JSON(web.JsonError(err))
            return
        }

        // 如果解析出 NodeId，校验是否属于当前圈子
        if nodeId > 0 {
            if !circleNodeService.IsNodeInCircle(circleId, nodeId) {
                ctx.JSON(web.JsonErrorMsg("资源不属于当前圈子"))
                return
            }
        }

        ctx.Next()
    }
}

// resolveNodeId 根据 API 路径解析 NodeId
func resolveNodeId(ctx iris.Context) (int64, error) {
    path := ctx.Path()
    
    switch {
    // Topic 相关
    case strings.HasPrefix(path, "/api/topic/create"):
        return params.FormValueInt64(ctx, "nodeId")
    
    case strings.HasPrefix(path, "/api/topic/") && ctx.Method() == "GET":
        topicId := extractPathParam(path, "/api/topic/")
        topic := bbsclient.GetTopic(topicId)
        if topic != nil {
            return topic.NodeId, nil
        }
    
    case strings.HasPrefix(path, "/api/topic/topics"):
        return params.FormValueInt64Default(ctx, "nodeId", 0), nil
    
    // Comment 相关
    case strings.HasPrefix(path, "/api/comment/"):
        entityType := params.FormValue(ctx, "entityType")
        entityId := params.FormValueInt64Default(ctx, "entityId", 0)
        return resolveEntityNodeId(entityType, entityId)
    
    // Like 相关
    case strings.HasPrefix(path, "/api/like/"):
        entityType := params.FormValue(ctx, "entityType")
        entityId := params.FormValueInt64Default(ctx, "entityId", 0)
        return resolveEntityNodeId(entityType, entityId)
    }
    
    return 0, nil // 无需校验
}

// resolveEntityNodeId 递归解析实体的 NodeId
func resolveEntityNodeId(entityType string, entityId int64) (int64, error) {
    switch entityType {
    case "topic":
        topic := bbsclient.GetTopic(entityId)
        if topic != nil {
            return topic.NodeId, nil
        }
    case "comment":
        comment := bbsclient.GetComment(entityId)
        if comment != nil {
            // 递归查找
            return resolveEntityNodeId(comment.EntityType, comment.EntityId)
        }
    case "article":
        // Article 暂不支持圈子，返回 0 或错误
        return 0, errors.New("圈子内暂不支持文章功能")
    }
    return 0, nil
}
```

### 5.3 请求转发代理

```go
// proxy/bbs_proxy.go
func ProxyToBBS(ctx iris.Context) {
    // 创建代理请求
    targetURL := config.BBSGoBaseURL + ctx.Path()
    
    req, _ := http.NewRequest(ctx.Method(), targetURL, ctx.Request().Body)
    
    // 复制所有 Header（包括 Cookie）
    for key, values := range ctx.Request().Header {
        for _, value := range values {
            req.Header.Add(key, value)
        }
    }
    
    // 复制 Query 参数
    req.URL.RawQuery = ctx.Request().URL.RawQuery
    
    // 发送请求
    resp, err := httpClient.Do(req)
    if err != nil {
        ctx.JSON(web.JsonErrorMsg("服务暂不可用"))
        return
    }
    defer resp.Body.Close()
    
    // 复制响应
    for key, values := range resp.Header {
        for _, value := range values {
            ctx.Header(key, value)
        }
    }
    ctx.StatusCode(resp.StatusCode)
    io.Copy(ctx.ResponseWriter(), resp.Body)
}
```

---

## 六、圈子专属 API 设计

### 6.1 圈子管理 API

| 接口 | 方法 | 说明 |
|------|------|------|
| `/api/circle/create` | POST | 创建圈子 |
| `/api/circle/{id}` | GET | 获取圈子详情 |
| `/api/circle/{id}` | PUT | 更新圈子信息 |
| `/api/circle/list` | GET | 获取圈子列表 |
| `/api/circle/my` | GET | 获取我加入的圈子 |
| `/api/circle/{id}/join` | POST | 申请加入圈子 |
| `/api/circle/{id}/leave` | POST | 退出圈子 |
| `/api/circle/{id}/members` | GET | 获取圈子成员列表 |
| `/api/circle/{id}/nodes` | GET | 获取圈子内的节点列表 |
| `/api/circle/{id}/node/create` | POST | 在圈子内创建节点 |

### 6.2 节点过滤处理

对于 `/api/topic/nodes` 和 `/api/topic/node_navs` 接口，需要在圈子层进行响应过滤：

```go
func FilterNodesResponse(ctx iris.Context, circleId int64) {
    // 先转发请求获取原始响应
    resp := proxyAndGetResponse(ctx)
    
    // 获取圈子内的节点ID列表
    circleNodeIds := circleNodeService.GetNodeIdsByCircle(circleId)
    
    // 过滤响应中的节点
    var filteredNodes []NodeResponse
    for _, node := range resp.Data {
        if node.Id <= 0 || contains(circleNodeIds, node.Id) {
            filteredNodes = append(filteredNodes, node)
        }
    }
    
    ctx.JSON(web.JsonData(filteredNodes))
}
```

---

## 七、部署架构

```
                              ┌─────────────────┐
                              │   Nginx/网关    │
                              │   (可选)        │
                              └────────┬────────┘
                                       │
                    ┌──────────────────┼──────────────────┐
                    │                  │                  │
                    ▼                  ▼                  ▼
           ┌───────────────┐  ┌───────────────┐  ┌───────────────┐
           │ Circle Gateway│  │ Circle Gateway│  │ Circle Gateway│
           │   实例 1      │  │   实例 2      │  │   实例 N      │
           └───────┬───────┘  └───────┬───────┘  └───────┬───────┘
                   │                  │                  │
                   └──────────────────┼──────────────────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    │                 │                 │
                    ▼                 ▼                 ▼
           ┌───────────────┐  ┌───────────────┐  ┌───────────────┐
           │   BBS-GO      │  │   BBS-GO      │  │   BBS-GO      │
           │   实例 1      │  │   实例 2      │  │   实例 N      │
           └───────────────┘  └───────────────┘  └───────────────┘
                                      │
                                      ▼
                              ┌───────────────┐
                              │    MySQL      │
                              │  (共享数据库)  │
                              └───────────────┘
```

---

## 八、关键问题解答

### Q1: 每个 API 参数是否能推导出 TopicNode？

| 场景 | 能否推导 | 方式 |
|------|----------|------|
| 创建 Topic | ✅ 能 | 请求参数 `nodeId` |
| 查看/编辑/删除 Topic | ✅ 能 | 查询 `Topic.NodeId` |
| Topic 列表 | ✅ 能 | 请求参数 `nodeId` |
| 创建 Comment | ✅ 能 | 通过 `entityType` + `entityId` 递归查询 |
| Comment 列表 | ✅ 能 | 通过 `entityType` + `entityId` 递归查询 |
| 点赞/收藏 | ✅ 能 | 通过 `entityType` + `entityId` 递归查询 |
| Article 相关 | ❌ 不能 | Article 无 NodeId，建议圈子内不支持 |

### Q2: 性能优化建议

1. **缓存圈子-节点映射**：`circleId → []nodeId` 使用 Redis 缓存
2. **缓存资源-节点映射**：`topicId → nodeId` 使用本地缓存
3. **批量查询**：列表接口批量校验，避免 N+1 查询

### Q3: 数据一致性

- Circle Gateway 与 BBS-GO 共享同一数据库
- 圈子相关表（`t_circle`、`t_circle_member`、`t_circle_node`）由 Circle Gateway 管理
- BBS-GO 原有表不做修改

---

## 九、实施步骤

| 阶段 | 内容 | 工时估计 |
|------|------|----------|
| **Phase 1** | 数据库设计 + 基础模型 | 1天 |
| **Phase 2** | 圈子 CRUD API | 2天 |
| **Phase 3** | 成员管理 API | 1天 |
| **Phase 4** | 权限校验中间件 | 2天 |
| **Phase 5** | 资源归属校验中间件 | 2天 |
| **Phase 6** | 请求代理转发 | 1天 |
| **Phase 7** | 节点过滤 + 响应处理 | 1天 |
| **Phase 8** | 测试 + 联调 | 2天 |
| **总计** | | **12天** |

---

这个方案实现了**低耦合、非侵入**的设计目标，通过外部圈子层作为代理网关，在不修改 bbs-go 核心代码的前提下，实现了圈子功能的完整支持。
