# FastAPI 微服务规范参考

本文档定义了 code-check skill 检查的规范依据。

## 分层架构规范

### Route 层职责

Route 是薄层，只做：接收参数 → 调用 Service → 返回响应。

**允许的依赖：**
- Pydantic Schema
- Service（通过 Depends()）
- 路径参数（如 `wallet_id: str`）

**禁止的行为：**
- ❌ NEVER 注入 `db: AsyncSession`
- ❌ NEVER 使用 Repository 类
- ❌ NEVER 出现 `db.execute()`、`select()`、`session.query()`
- ❌ NEVER 包含业务逻辑判断（余额检查、状态校验等）

**正确示例：**
```python
@router.post("/wallets", status_code=201)
async def create_wallet(
    body: WalletCreate,
    service: WalletService = Depends(),
):
    result = await service.create(body)
    return {"success": True, "data": result, "message": "创建成功"}
```

**错误示例：**
```python
@router.post("/wallets")
async def create_wallet(
    body: WalletCreate,
    db: AsyncSession = Depends(get_db),  # ❌ NEVER 注入 db
):
    repo = WalletRepository(db)  # ❌ NEVER 手动构造 Repository
    wallet = await repo.create(body)  # ❌ 这是 Service 的职责
    return wallet
```

---

### Service 层职责

Service 通过 Depends() 注入 Repository 和 Client，NEVER 接收 db/AsyncSession。

**正确示例：**
```python
class PaymentService:
    def __init__(
        self,
        repo: PaymentRepository = Depends(),
        stripe: StripeClient = Depends(),
    ):
        self._repo = repo
        self._stripe = stripe
```

**错误示例：**
```python
class PaymentService:
    def __init__(self, db: AsyncSession):  # ❌ NEVER 注入 db
        self._db = db
        self._repo = PaymentRepository(db)  # ❌ NEVER 手动构造
```

---

## 禁止占位符

提交的代码中 NEVER 出现以下占位符：
- `pass`（除了抽象类定义）
- `...`
- `TODO`、`FIXME` 注释
- `NotImplementedError`

**原因：**占位符表示功能未完成，不应该提交到代码库。

---

## 命名规范

### 通用约定

| 类型 | 规范 | 示例 |
|---|---|---|
| 布尔变量 | `is_`/`has_`/`can_` 前缀 | `is_active` ✅ `active` ❌ |
| 金额字段 | `BIGINT`（微单位） | USD/6，1 cent = 10,000 units |
| ID 字段 | UUID v7 | 统一使用 UUID v7 |
| 时间戳 | `TIMESTAMPTZ`（带时区） | 时区 UTC |

---

## 数据库设计规范

### 表设计

| 规范 | 说明 | 示例 |
|---|---|---|
| 表名 | 复数 snake_case | `wallets`, `order_items` ✅ |
| 主键 | 统一命名 `id` | UUID v7 类型 |
| 时间字段 | 后缀 `_at` | `created_at`, `updated_at` |
| 外键字段 | `{关联表单数}_id` | `user_id`, `wallet_id` |
| 字段注释 | MUST 有 `comment` | 中文说明字段用途 |
| 枚举值 | 用 `VARCHAR` | NEVER 用数据库 ENUM |

**金额字段特别说明：**
- MUST 用 `BIGINT` 存储最小货币单位
- NEVER 用 `Float` 或 `Decimal`
- 原因：避免浮点数精度问题

### 基础字段要求

每张业务表 MUST 包含以下基础字段：

```python
class Example(Base):
    __tablename__ = "examples"

    id: Mapped[str] = mapped_column(String(36), primary_key=True, default=uuid7_default, comment="主键")
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), nullable=False, default=now_utc, comment="创建时间")
    updated_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True), nullable=True, onupdate=now_utc, comment="更新时间")
    deleted_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True), nullable=True, comment="软删除时间")
```

**说明：**
- `id`: UUID v7 主键，全局唯一
- `created_at`: 记录创建时间，不可为空
- `updated_at`: 记录最后更新时间，自动更新
- `deleted_at`: 软删除标记，NULL 表示未删除

### 外键与索引

**外键约束：**
- ❌ NEVER 添加数据库层面的外键约束
- ✅ 外键关系通过代码逻辑保障
- **原因：**避免跨服务依赖、提高灵活性

**索引规范：**
- 频繁用于 WHERE/ORDER BY/JOIN 的字段 MUST 创建索引
- 索引命名：`idx_{表名}_{字段名}`
- 唯一约束命名：`uq_{表名}_{字段名}`
- 检查约束命名：`ck_{表名}_{描述}`
- ❌ 避免在低基数字段（布尔、状态）上单独创建索引

**示例：**
```python
Index('idx_wallets_user_id', 'user_id')
Index('idx_wallets_created_at', 'created_at')
UniqueConstraint('user_id', 'currency', name='uq_wallets_user_currency')
```

### 迁移规范

**文件命名：**
- 格式：`{时间戳精确到秒}_{英文描述}.py`
- 示例：`20250129144810_create_users_table.py`

**迁移要求：**
- 每次迁移 MUST 可独立回滚
- 大表加索引 MUST 用 `CONCURRENTLY`（避免锁表）
- 生产环境禁止 `DROP COLUMN`，使用软废弃

**示例：**
```python
# 大表加索引
op.create_index('idx_orders_created_at', 'orders', ['created_at'], postgresql_concurrently=True)

# 软废弃字段（不删除）
op.alter_column('users', 'old_field', comment='已废弃，请使用 new_field')
```

### 安全规范

**参数化查询：**
- ✅ MUST 使用参数化查询
- ❌ NEVER 拼接 SQL 字符串

```python
# ✅ 正确
result = await db.execute(
    select(User).where(User.email == email)
)

# ❌ 错误 - SQL 注入风险
query = f"SELECT * FROM users WHERE email = '{email}'"
```

**密码存储：**
- MUST 使用 bcrypt 或 argon2 哈希
- NEVER 明文存储密码

**敏感数据：**
- 日志中 NEVER 打印密码、token、信用卡号等敏感数据
- 使用脱敏处理（如 `email: u***@example.com`）

---

## API 设计规范

### HTTP 方法

**只使用 3 种方法：**
- `GET` - 查询
- `POST` - 创建和更新
- `DELETE` - 删除

**NEVER 使用：**
- ❌ `PUT`
- ❌ `PATCH`

**说明：**POST 同时承担创建和更新职责（无 ID 创建，有 ID 更新）

### 路径规范

| 规范 | 说明 | 示例 |
|---|---|---|
| 全小写 | 多词用连字符 `-` | `/user-profiles` ✅ `/user_profiles` ❌ |
| 资源复数 | 资源名用复数 | `/wallets` ✅ `/wallet` ❌ |
| 路径格式 | `/api/v{major}/{resource}/{id}/{action}` | `/api/v1/wallets/123/freeze` |

### 统一响应结构

**成功响应：**
```python
{"success": True, "data": {...}, "message": "操作成功"}
```

**失败响应：**
```python
{"success": False, "data": None, "message": "错误描述", "code": "ERROR_CODE"}
```

---

## 代码复用原则

**写新代码前，先检查各层是否已有可复用的方法：**

- **Repository 层**：相同的查询/写入逻辑 MUST 抽为 Repository 方法
- **Service 层**：跨 Route 共享的业务流程 MUST 封装为 Service 方法
- **Schema 层**：相同结构的请求/响应 MUST 复用 Pydantic 模型
- **工具函数**：通用的数据转换、格式化等 MUST 放在 `utils/` 中

---

## 为什么要这样设计？

### 分层架构的好处

1. **职责清晰**：每层只做自己的事
2. **易于测试**：可以独立测试每一层
3. **易于维护**：修改一层不影响其他层
4. **代码复用**：Service 可以被多个 Route 复用

### 禁止占位符的原因

- 占位符表示功能未完成
- 提交未完成的代码会导致生产环境问题
- 应该完成功能后再提交

### 统一命名的好处

- 降低认知负担
- 提高代码可读性
- 减少命名冲突
