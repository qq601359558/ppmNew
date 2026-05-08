# 企业资产管理系统 (Asset Management System)

基于 SpringBoot 2.7.x + MyBatis-Plus 3.5.x + Flowable 6.7.x + Vue 2 的企业级资产管理系统，支持多租户、按钮级权限控制、工作流审批。

---

## 技术栈

| 层级 | 技术 | 版本 |
|------|------|------|
| 后端框架 | Spring Boot | 2.7.18 |
| ORM | MyBatis-Plus | 3.5.7 |
| 工作流 | Flowable | 6.7.2 |
| 数据库 | MySQL | 5.7+ |
| 缓存 | Redis | 任意 |
| 安全 | Spring Security + JWT | - |
| 前端 | Vue 2 + Element UI | 2.x |
| 构建 | Maven | 3.6+ |
| JDK | OpenJDK / Oracle JDK | 1.8 |

---

## 项目结构

```
asset-management/
├── sql/                          # 数据库脚本
│   └── init.sql                  # 建表 + 初始数据
├── backend/                      # 后端项目
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/asset/
│       │   ├── AssetApplication.java          # 启动类
│       │   ├── common/                        # 公共模块
│       │   │   ├── constant/Constants.java    # 系统常量
│       │   │   ├── result/R.java              # 统一返回
│       │   │   ├── result/ResultCode.java     # 返回码
│       │   │   └── exception/                 # 异常处理
│       │   ├── config/                        # 配置
│       │   │   ├── MybatisPlusConfig.java     # 多租户+分页
│       │   │   ├── MetaObjectHandlerConfig.java
│       │   │   ├── RedisConfig.java
│       │   │   ├── CorsConfig.java
│       │   │   ├── SwaggerConfig.java
│       │   │   ├── WebMvcConfig.java
│       │   │   └── TenantContext.java
│       │   ├── security/                      # 安全模块
│       │   │   ├── JwtTokenProvider.java
│       │   │   ├── JwtAuthenticationFilter.java
│       │   │   ├── LoginUser.java
│       │   │   ├── SecurityConfig.java
│       │   │   ├── PreAuthorize.java          # 权限注解
│       │   │   ├── PreAuthorizeAspect.java    # 注解切面
│       │   │   └── PermissionService.java
│       │   └── module/
│       │       ├── system/                    # 系统模块
│       │       │   ├── controller/
│       │       │   ├── service/
│       │       │   ├── mapper/
│       │       │   ├── entity/
│       │       │   └── dto/
│       │       └── asset/                     # 资产模块
│       │           ├── controller/
│       │           ├── service/
│       │           ├── mapper/
│       │           ├── entity/
│       │           └── workflow/              # Flowable监听器
│       └── resources/
│           ├── application.yml                # 主配置
│           ├── processes/asset_approval.bpmn20.xml  # 审批流程定义
│           └── mapper/
├── frontend/                     # 前端项目
│   ├── package.json
│   ├── vue.config.js
│   ├── public/index.html
│   └── src/
│       ├── main.js
│       ├── App.vue
│       ├── api/                  # API接口
│       ├── store/                # Vuex状态管理
│       ├── router/               # 路由配置
│       ├── utils/                # 工具
│       └── views/                # 页面组件
│           ├── login/
│           ├── dashboard/
│           ├── asset/            # 资产管理
│           └── system/           # 系统管理
└── README.md                     # 本文件
```

---

## 快速启动

### 环境准备

1. **JDK 1.8** — 确保 `java -version` 输出为 1.8
2. **Maven 3.6+** — 确保 `mvn -v` 正常
3. **MySQL 5.7+** — 创建数据库 `asset_mgmt`，字符集 `utf8mb4`
4. **Redis** — 默认端口 6379，无密码
5. **Node.js 16+** — 前端构建

### 第一步：初始化数据库

```bash
mysql -uroot -p < sql/init.sql
```

### 第二步：启动后端

```bash
cd backend
mvn clean package -DskipTests
java -jar target/asset-management-1.0.0.jar
```

或者使用 IDE（IntelliJ IDEA / Eclipse）直接运行 `AssetApplication.java`。

配置文件位置：`backend/src/main/resources/application.yml`

需要修改的配置项：
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/asset_mgmt?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai
    username: root         # 改为你的数据库用户名
    password: root         # 改为你的数据库密码
  data:
    redis:
      host: localhost      # Redis 地址
      port: 6379           # Redis 端口
```

启动成功后访问：
- API 文档: http://localhost:8080/api/swagger-ui/index.html
- Druid 监控: http://localhost:8080/api/druid

### 第三步：启动前端

```bash
cd frontend
npm install
npm run dev
```

前端默认运行在 http://localhost:9527，自动代理 API 请求到后端 8080 端口。

### 默认账号

| 用户名 | 密码 | 角色 |
|--------|------|------|
| admin | admin123 | 超级管理员（拥有全部权限） |

---

## 功能模块

### 系统管理
- **用户管理**：用户CRUD、角色分配、密码重置、状态管理
- **角色管理**：角色CRUD、菜单权限分配
- **菜单管理**：菜单/按钮CRUD、树形结构
- **操作日志**：操作审计日志查询

### 资产管理
- **资产台账**：资产信息CRUD、多条件搜索、分页
- **资产分类**：分类树管理、CRUD
- **资产审批**：Flowable 工作流驱动的二级审批
  - 申请人提交 → 部门经理审批 → 资产管理员审批 → 完成
  - 支持通过/驳回操作
- **维修记录**：维修记录CRUD
- **资产处置**：处置记录CRUD

### 核心特性
- **多租户**：MyBatis-Plus 插件自动注入 `tenant_id`
- **按钮级权限**：`@PreAuthorize` 注解 + 前端权限校验
- **工作流**：Flowable 6.7.2 实现资产审批流程
- **统一返回**：全局 `R<T>` 封装响应
- **全局异常**：统一异常处理，分类返回错误信息
- **逻辑删除**：MyBatis-Plus 全局 `del_flag` 逻辑删除
- **JWT认证**：无状态认证，Redis 支持 token 黑名单
- **Swagger**：在线 API 文档

---

## 自定义流程

审批流程定义文件：`backend/src/main/resources/processes/asset_approval.bpmn20.xml`

流程节点：
1. **startEvent** — 启动事件，接收 `assetId`, `businessType`, `reason`
2. **submitTask** — 提交申请（自动完成）
3. **deptManagerTask** — 部门经理审批（候选组: ROLE_DEPT_MANAGER）
4. **assetManagerTask** — 资产管理员审批（候选组: ROLE_ASSET_MANAGER）
5. **approvedEnd / rejectedEnd** — 结束事件

修改流程后需重新编译并启动应用。

---

## API 接口概览

### 认证
| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/auth/login` | 登录 |
| POST | `/api/auth/logout` | 登出 |
| PUT | `/api/auth/password` | 修改密码 |

### 用户管理
| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/system/user/page` | `system:user:list` | 分页查询 |
| GET | `/api/system/user/{id}` | `system:user:query` | 用户详情 |
| POST | `/api/system/user` | `system:user:add` | 新增 |
| PUT | `/api/system/user` | `system:user:edit` | 修改 |
| DELETE | `/api/system/user/{id}` | `system:user:delete` | 删除 |

### 资产
| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/asset/info/page` | `asset:info:list` | 资产分页 |
| POST | `/api/asset/info` | `asset:info:add` | 新增资产 |
| POST | `/api/asset/info/{id}/submit-approval` | `asset:info:submit` | 提交审批 |
| GET | `/api/asset/approval/pending` | `asset:approval:list` | 待办列表 |
| POST | `/api/asset/approval/approve/{taskId}` | — | 审批通过 |
| POST | `/api/asset/approval/reject/{taskId}` | — | 审批驳回 |

完整 API 文档请查看 Swagger UI。

---

## 开发建议

1. **租户隔离**：所有业务表必须带 `tenant_id` 字段，MyBatis-Plus 自动注入
2. **权限设计**：前端通过 `v-if="hasPerm('xxx')"` 控制按钮显示，后端通过 `@PreAuthorize("xxx")` 控制接口
3. **逻辑删除**：使用 MyBatis-Plus 的 `@TableLogic` 注解，所有查询自动过滤已删除数据
4. **自动填充**：`MetaObjectHandlerConfig` 自动填充 `createTime`, `updateTime`, `createBy`, `updateBy`
5. **审批流程**：Flowable 流程通过 `RuntimeService` 启动，`TaskService` 处理审批任务
