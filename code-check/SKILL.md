---
name: code-check
description: Use when reviewing code for architecture compliance, layer violations, naming conventions, and project-specific rules in Python backend projects
---

# Code Check

## Overview

代码审查 skill，基于严格的分层架构（Route → Service → Repository）和统一规范，检查分层架构、命名、数据库设计、API 设计等 6 大类问题。

**规范详情：**参见 rules-reference.md 了解详细说明和示例。

## When to Use

- 完成代码编写后，提交前
- 重构现有代码时
- Code review 阶段
- 发现代码质量问题时

## 检查清单

### 1. 分层架构检查

**Route 层 (`api/v1/routes/`)**

检查项：
- [ ] Route 函数参数只包含：Pydantic Schema、Service (Depends())、路径参数
- [ ] NEVER 出现 `db: AsyncSession` 参数
- [ ] NEVER 出现 Repository 类的使用
- [ ] NEVER 出现 `db.execute()`、`select()`、`session.query()`
- [ ] NEVER 出现业务逻辑判断（余额检查、状态校验等）
- [ ] 返回统一响应结构 `{"success": True/False, "data": ..., "message": ...}`

**Service 层 (`services/`)**

检查项：
- [ ] 构造函数通过 `Depends()` 注入 Repository 和 Client
- [ ] NEVER 接收 `db: AsyncSession` 参数
- [ ] NEVER 直接 `import sqlalchemy` 或操作 AsyncSession
- [ ] NEVER 抛出 `HTTPException`，只用 `AppException` 子类
- [ ] 所有数据库操作通过 Repository 完成

### 2. 禁止占位符

检查项：
- [ ] NEVER 出现 `pass` 语句（除了抽象类定义）
- [ ] NEVER 出现 `...` 占位符
- [ ] NEVER 出现 `TODO`、`FIXME` 注释
- [ ] NEVER 出现 `NotImplementedError`

### 3. 命名规范

检查项：
- [ ] 布尔变量 MUST 用 `is_`/`has_`/`can_` 前缀
- [ ] 金额字段 MUST 用 `BIGINT`（微单位），NEVER 用 `Float`/`Decimal`
- [ ] ID 字段统一用 UUID v7
- [ ] 时间戳字段用 `TIMESTAMPTZ`（带时区）

### 4. 数据库设计规范

**表设计 (`models/`)**

检查项：
- [ ] 表名用复数 snake_case（`wallets`、`order_items`）
- [ ] 主键统一命名为 `id`，类型 UUID v7
- [ ] 业务表 MUST 包含基础字段：`id`, `created_at`, `updated_at`, `deleted_at`
- [ ] 时间字段后缀 `_at`，类型 `TIMESTAMPTZ`（带时区）
- [ ] 外键字段格式 `{关联表单数}_id`（`user_id`、`wallet_id`）
- [ ] 所有字段 MUST 有 `comment` 参数（中文说明）
- [ ] 枚举值用 `VARCHAR`，NEVER 用数据库 ENUM 类型
- [ ] NEVER 添加数据库层面的外键约束（通过代码逻辑保障）

**索引规范**

检查项：
- [ ] 频繁用于 WHERE/ORDER BY/JOIN 的字段 MUST 创建索引
- [ ] 索引命名：`idx_{表名}_{字段名}`
- [ ] 唯一约束命名：`uq_{表名}_{字段名}`
- [ ] 避免在低基数字段（布尔、状态）上单独创建索引

**迁移规范 (`migrations/`)**

检查项：
- [ ] 迁移文件命名：`{时间戳}_{英文描述}.py`
- [ ] 每次迁移 MUST 可独立回滚
- [ ] 大表加索引 MUST 用 `CONCURRENTLY`
- [ ] 生产环境禁止 `DROP COLUMN`（使用软废弃）

**安全规范**

检查项：
- [ ] MUST 使用参数化查询，NEVER 拼接 SQL 字符串
- [ ] 密码 MUST 使用 bcrypt/argon2 哈希存储
- [ ] 日志中 NEVER 打印敏感数据

### 5. API 设计规范

**HTTP 方法**

检查项：
- [ ] 只使用 GET、POST、DELETE 三种方法
- [ ] NEVER 使用 PUT 或 PATCH（POST 同时承担创建和更新）

**路径规范**

检查项：
- [ ] 全小写，多词用连字符 `-` 分隔（`/user-profiles`）
- [ ] 资源用复数（`/wallets`）
- [ ] 路径格式：`/api/v{major}/{resource}/{id}/{sub-resource|action}`

**响应结构**

检查项：
- [ ] 成功响应：`{"success": True, "data": {...}, "message": "..."}`
- [ ] 失败响应：`{"success": False, "data": None, "message": "...", "code": "..."}`

### 6. 代码复用检查

检查项：
- [ ] 相同的查询/写入逻辑是否抽为 Repository 方法
- [ ] 跨 Route 共享的业务流程是否封装为 Service 方法
- [ ] 相同结构的请求/响应是否复用 Pydantic 模型
- [ ] 通用工具函数是否放在 `utils/` 中

## 执行流程

1. **扫描文件**：确定要 review 的文件范围
2. **逐项检查**：按照上述检查清单逐项检查
3. **记录问题**：发现违规项时记录文件路径和行号
4. **生成报告**：按类别汇总问题

## 报告格式

```markdown
## Code Review 报告

### ✅ 通过项
- 分层架构正确
- 命名规范符合要求

### ❌ 发现问题

#### 1. 分层架构违规
- `app/api/v1/routes/wallet.py:17` - Route 直接注入 db: AsyncSession
- `app/services/payment.py:10` - Service 接收 db 参数

#### 2. 禁止占位符
- `app/api/v1/routes/wallet.py:20` - 包含 TODO 注释

#### 3. 命名规范违规
- `app/models/wallet.py:11` - 表名用单数 "wallet"，应该用 "wallets"
- `app/models/wallet.py:16` - 布尔字段 "active" 缺少 is_ 前缀

### 📊 统计
- 检查类别：6 类
- 发现违规：N 项
```

## Common Mistakes

**误判 PUT/PATCH：**
- ❌ 错误：建议"用 PATCH 代替 PUT"
- ✅ 正确：项目只用 GET/POST/DELETE，NEVER 用 PUT 或 PATCH

**使用通用最佳实践而非本规范：**
- ❌ 错误：按通用 RESTful 最佳实践 review
- ✅ 正确：严格按照本 skill 定义的规范（参见 rules-reference.md）

**遗漏 comment 检查：**
- ❌ 错误：只检查字段类型和命名
- ✅ 正确：所有字段 MUST 有中文 comment
