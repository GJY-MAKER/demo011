# 小区快递驿站代收管理系统

> Java 实训项目 | SpringBoot 2.7.15 + MySQL 8.0 + MyBatis-Plus 3.5 + JDK 8

---

## 一、项目简介

面向小区的快递驿站代收管理系统，覆盖快递从**入库 → 通知住户 → 取件核销 → 滞留提醒 → 异常处理**的全生命周期，支持**管理员、快递员、住户**三种角色。

---

## 二、技术栈

| 层次 | 技术 | 版本 |
|------|------|------|
| 后端框架 | Spring Boot | 2.7.15 |
| ORM | MyBatis-Plus | 3.5.3.1 |
| 数据库 | MySQL | 8.0 |
| 认证 | UUID Token + MySQL 存储 | - |
| 工具 | Lombok / Commons Lang3 | - |
| 构建 | Maven | 3.x |
| JDK | OpenJDK | 1.8 |

---

## 三、项目架构

```
express-station
├── pom.xml
├── README.md
├── src/main/java/com/example/express/
│   ├── ExpressStationApplication.java       # 启动类
│   │
│   ├── common/                               # ── 公共基础设施 ──
│   │   ├── config/
│   │   │   ├── MybatisPlusConfig.java        # MP分页插件配置
│   │   │   ├── WebMvcConfig.java             # 拦截器注册（放行/拦截路径）
│   │   │   └── CorsConfig.java               # 跨域配置（待补）
│   │   ├── annotation/
│   │   │   └── RequireRole.java              # 角色权限注解
│   │   ├── aspect/
│   │   │   └── AuthAspect.java               # 角色校验 AOP 切面
│   │   ├── interceptor/
│   │   │   └── LoginInterceptor.java         # Token 校验拦截器
│   │   ├── exception/
│   │   │   ├── BusinessException.java        # 自定义业务异常
│   │   │   └── GlobalExceptionHandler.java   # 全局异常拦截
│   │   ├── result/
│   │   │   ├── Result.java                   # 统一返回封装<T>
│   │   │   └── ResultCode.java               # 状态码枚举
│   │   ├── enums/
│   │   │   ├── UserRole.java                 # 角色枚举
│   │   │   └── PackageStatus.java            # 包裹状态枚举
│   │   └── utils/
│   │       ├── Md5Utils.java                 # MD5 加盐加密
│   │       ├── TokenUtils.java               # UUID Token 生成
│   │       ├── UserContext.java              # ThreadLocal 用户上下文
│   │       └── PickupCodeGenerator.java      # 6位唯一取件码生成
│   │
│   ├── module/                               # ── 业务模块（按功能域分包）──
│   │   ├── user/                             # 用户模块
│   │   │   ├── controller/
│   │   │   │   ├── AuthController.java       #   登录/注册
│   │   │   │   └── UserController.java       #   个人信息/管理员操作
│   │   │   ├── service/
│   │   │   │   ├── UserService.java          #   接口
│   │   │   │   └── impl/UserServiceImpl.java #   实现（MD5加盐 + Token签发）
│   │   │   ├── mapper/
│   │   │   │   ├── UserMapper.java           #   用户 DAO
│   │   │   │   └── UserTokenMapper.java      #   令牌 DAO
│   │   │   └── entity/
│   │   │       ├── User.java
│   │   │       ├── UserToken.java
│   │   │       ├── CourierCompany.java
│   │   │       └── Feedback.java
│   │   │
│   │   ├── package/                          # 包裹模块（核心业务）✅
│   │   │   ├── controller/
│   │   │   │   └── PackageController.java    #   入库/出库/查询（6个接口）
│   │   │   ├── service/
│   │   │   │   ├── PackageService.java       #   接口
│   │   │   │   └── impl/PackageServiceImpl.java # 核心业务逻辑
│   │   │   ├── mapper/
│   │   │   │   ├── PackageMapper.java        #   自定义联表查询
│   │   │   │   └── TrackRecordMapper.java    #   操作轨迹 DAO
│   │   │   └── entity/
│   │   │       ├── PackageInfo.java
│   │   │       ├── CourierShelf.java
│   │   │       ├── AbnormalRecord.java
│   │   │       ├── TrackRecord.java
│   │   │       ├── Notification.java
│   │   │       └── dto/
│   │   │           ├── AbnormalReportDTO.java  #   异常件上报参数
│   │   │           ├── AbnormalQueryDTO.java   #   异常件查询条件
│   │   │           ├── InboundDTO.java         #   入库参数
│   │   │           ├── OutboundDTO.java        #   出库参数
│   │   │           ├── PackageQueryDTO.java    #   查询条件
│   │   │           └── PackageDetailVO.java    #   详情视图
│   │   │
│   │   └── statistics/                       # 统计模块 ✅
│   │       ├── controller/
│   │       │   └── StatisticsController.java #   5个看板API
│   │       ├── service/
│   │       │   ├── StatisticsService.java
│   │       │   └── impl/StatisticsServiceImpl.java
│   │       ├── mapper/
│   │       │   └── StatisticsMapper.java     #   MySQL聚合查询SQL
│   │       └── entity/vo/
│   │           ├── DashboardVO.java          #   首页概览
│   │           ├── TrendVO.java              #   7日趋势
│   │           └── CompanyPieVO.java         #   公司占比
│   │
│   └── task/                                 # ── 定时任务 ✅──
│       └── PackageScheduledTask.java         #   滞留件扫描（@Scheduled）
│
└── src/main/resources/
    ├── application.yml                       # 主配置
    ├── mapper/                               # MyBatis XML（待补全）
    └── db/
        └── init.sql                          # 建表 + 初始数据
```

### 分包原则

- **common/** —— 横切关注点，全局复用（配置、异常、结果封装、枚举）
- **module/** —— 按业务领域**垂直拆分**，模块内部再分 controller / service / mapper / entity 四层
- **task/** —— 定时任务独立存放，职责单一

---

## 四、数据库表关系

```
user ──1:N──> package (receiver_user_id)       # 住户 → 包裹
user ──1:N──> package (inbound_operator_id)     # 管理员 → 入库操作
user ──1:N──> package (outbound_operator_id)    # 管理员 → 出库操作
user ──1:N──> feedback                          # 住户 → 反馈
user ──1:N──> notification                      # 住户 → 通知

courier_company ──1:N──> user (courier)         # 快递公司 → 快递员
courier_company ──1:N──> package                # 快递公司 → 包裹

courier_shelf ──1:N──> package                  # 货架 → 包裹

package ──1:N──> abnormal_record                # 包裹 → 异常记录
package ──1:N──> track_record                   # 包裹 → 操作轨迹
package ──1:N──> notification                   # 包裹 → 通知
```

---

## 五、核心业务流程

1. **快递入库** → 选择收件 + 分配货架 → 自动生成取件码 → 通知住户
2. **取件出库** → 输入取件码校验 → 确认核销 → 更新出库状态
3. **滞留提醒** → 定时任务扫描 → 超3天标记滞留 → 超7天标记超期 → 通知退回
4. **异常处理** → 标记异常 + 拍照留证 → 快递员处理 → 退回/重派闭环
5. **数据统计** → 仪表盘：今日入库/出库/滞留数 + 趋势图 + 公司占比

---

## 六、快速启动

### 1. 初始化数据库
```sql
source src/main/resources/db/init.sql;
```

### 2. 修改数据库连接
编辑 `src/main/resources/application.yml`：
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/express_station?...
    username: root
    password: 你的密码
```

### 3. 启动项目
```bash
mvn clean install
mvn spring-boot:run
```

### 4. 访问
```
http://localhost:8080/express
```

---

## 七、已完成的类清单

| 文件 | 说明 | 状态 |
|------|------|------|
| `pom.xml` | Maven 依赖管理 | ✅ |
| `application.yml` | 项目配置 | ✅ |
| `ExpressStationApplication.java` | 启动类 | ✅ |
| `Result.java` / `ResultCode.java` | 统一返回封装 | ✅ |
| `BusinessException.java` | 业务异常 | ✅ |
| `GlobalExceptionHandler.java` | 全局异常处理 | ✅ |
| `MybatisPlusConfig.java` | MP 分页插件 | ✅ |
| `UserRole.java` / `PackageStatus.java` | 枚举类 | ✅ |
| 9 个 Entity 类 + 3 个 DTO | 数据库映射 + 请求参数 | ✅ |
| `UserMapper.java` / `UserTokenMapper.java` | Mapper 层 | ✅ |
| `UserService.java` / `UserServiceImpl.java` | 用户业务逻辑 | ✅ |
| `AuthController.java` / `UserController.java` | 用户接口层（5个接口） | ✅ |
| `Md5Utils.java` / `TokenUtils.java` | 加密 + Token 工具 | ✅ |
| `UserContext.java` | ThreadLocal 用户上下文 | ✅ |
| `RequireRole.java` / `AuthAspect.java` | 角色权限注解 + 切面 | ✅ |
| `LoginInterceptor.java` / `WebMvcConfig.java` | Token 拦截 + 路径配置 | ✅ |
| `init.sql` | 建表 + 初始数据（含 user_token 表） | ✅ |

## 八、API 接口清单

### 公开接口（无需 Token）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/auth/register` | 用户注册（快递员/住户） |
| POST | `/api/auth/login` | 用户登录，返回 Token |

### 需登录接口（Header 带 Authorization）

#### 用户模块
| 方法 | 路径 | 说明 | 权限 |
|------|------|------|------|
| GET | `/api/user/profile` | 获取当前用户信息 | 所有角色 |
| PUT | `/api/user/profile` | 修改个人信息 | 所有角色 |
| POST | `/api/user/courier` | 新增快递员 | 管理员 |
| PUT | `/api/user/courier/{id}/status` | 禁用/启用快递员 | 管理员 |

#### 包裹模块（核心）
| 方法 | 路径 | 说明 | 权限 |
|------|------|------|------|
| POST | `/api/package/inbound` | 快递入库 | 管理员/快递员 |
| POST | `/api/package/query-for-pickup` | 取件码查待取件（出库确认） | 管理员 |
| POST | `/api/package/outbound` | 出库核销（含代取登记） | 管理员 |
| GET | `/api/package/detail/{id}` | 按ID查详情 | 所有角色 |
| GET | `/api/package/page` | 多条件分页查询 | 管理员/快递员 |
| GET | `/api/package/my` | 住户查本人快递 | 所有角色 |

#### 异常件模块
| 方法 | 路径 | 说明 | 权限 |
|------|------|------|------|
| POST | `/api/abnormal/report` | 登记异常件 | 管理员 |
| PUT | `/api/abnormal/return/{packageId}` | 退回超期/异常件 | 管理员 |
| GET | `/api/abnormal/page` | 异常件列表分页查询 | 管理员/快递员 |

#### 统计模块
| 方法 | 路径 | 说明 | 权限 |
|------|------|------|------|
| GET | `/api/statistics/dashboard` | 首页概览 | 管理员 |
| GET | `/api/statistics/trend` | 7日出入库趋势 | 管理员 |
| GET | `/api/statistics/company-pie` | 快递公司占比 | 管理员 |
| GET | `/api/statistics/avg-pickup-hours` | 平均取件时长 | 管理员 |
| GET | `/api/statistics/full` | 看板全量数据（一次返回全部） | 管理员 |

## 九、待实现

- [ ] 快递公司管理 / 货架管理 CRUD 接口
- [ ] 反馈回复接口（管理员回复住户意见）
- [ ] 单元测试 + 接口测试

## 十、完整启动步骤

### 环境要求
- JDK 8+ | Maven 3.x | MySQL 8.0 | Node.js（可选，前端无需构建）

### Step 1：初始化数据库
```bash
# 打开 MySQL 客户端，执行建表脚本
mysql -u root -p < src/main/resources/db/init.sql
# 或在 Navicat / DataGrip 中直接运行 init.sql
```

### Step 2：修改数据库连接
编辑 `src/main/resources/application.yml`：
```yaml
spring:
  datasource:
    username: root        # 改成你的MySQL用户名
    password: root        # 改成你的MySQL密码
```

### Step 3：IDEA 导入项目
1. IDEA → File → Open → 选择 `express-station` 文件夹
2. 等待 Maven 自动下载依赖（右下角进度条）
3. 检查 Project Structure → SDK 设为 JDK 8

### Step 4：启动后端
```bash
# 方式A：IDEA 中右键 ExpressStationApplication → Run
# 方式B：命令行
mvn clean install -DskipTests
mvn spring-boot:run
```
看到控制台输出 "小区快递驿站代收管理系统 启动成功！" 即为成功。

### Step 5：打开前端
前端为纯静态页面，直接用浏览器打开即可：
- 打开 `frontend/login.html`（建议用 Chrome）

> ⚠️ **跨域问题**：后端已配置 CORS（开发环境），如前端文件不能直接打开，可用 VS Code Live Server 或：
> ```bash
> cd frontend && python -m http.server 3000
> # 浏览器访问 http://localhost:3000/login.html
> ```

## 十一、预置测试账号

| 角色 | 手机号 | 密码 | 说明 |
|------|--------|------|------|
| 管理员 | 13800000000 | admin123 | 后台预置，可新增快递员、操作出入库 |
| 快递员 | 13811112222 | 123456 | 需管理员先创建，可操作入库 |
| 住户 | 13812345678 | 123456 | 可注册新账号，查看本人快递 |

### 添加测试数据
登录管理端 → 快递入库页面 → 录入3-5条测试快递即可验证全流程。

## 十二、答辩演示流程建议

| 步骤 | 操作 | 展示要点 | 时长 |
|:--:|------|----------|:--:|
| 1 | 打开管理端登录 | 演示三种角色登录验证 | 30s |
| 2 | 看板页 | 数字卡片 + ECharts 折线图 + 饼图 | 40s |
| 3 | 快递入库 | 录入快递 → 弹出取件码 | 1min |
| 4 | 住户端查看 | 切换到住户端，查看"我的快递" | 30s |
| 5 | 出库核销 | 切回管理端，输入取件码 → 确认出库 | 40s |
| 6 | 异常件管理 | 标记异常件 → 退回处理 | 40s |
| 7 | 统计看板 | 展示入库量变化、公司占比 | 20s |
| 8 | 总结 | 项目亮点：状态机控制、取件码算法、3角色权限 | 30s |

**备选加分项**：
- 演示定时任务：手动调入库时间到48小时前 → 重启服务触发扫描 → 看板滞留数+1
- 演示并发控制：两个窗口同时出库同一个取件码 → 第二个报"已取件"

---

> **维护规则：** 每次新增或修改代码后同步更新本文档的对应章节，确保 README 始终反映项目最新状态。
