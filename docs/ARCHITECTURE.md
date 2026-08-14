# ezBookkeeping Android - 技术架构文档

## 架构总览

采用 MVVM + Clean Architecture 模式：

```
UI Layer (Compose)
    │
    ▼
ViewModel (StateFlow/SharedFlow)
    │
    ▼
Domain Layer (UseCase)
    │
    ▼
Data Layer
    ├── Repository (单数据源抽象)
    │       │
    │       ▼
    │   Room DAO (本地 SQLite)
    │
    └── Remote (可选，对接 Web 后端)
            │
            ▼
        Retrofit API
```

## 技术栈

| 层级 | 技术 | 版本 |
|------|------|------|
| 语言 | Kotlin | 2.1.0 |
| UI | Jetpack Compose + Material 3 | BOM 2024.12 |
| DI | Hilt | 2.51.1 |
| 数据库 | Room | 2.6.1 |
| 网络 | Retrofit + OkHttp | 2.11/4.12 |
| 异步 | Coroutines + Flow | 1.9.0 |
| 导航 | Compose Navigation | 2.8.5 |
| 后台任务 | WorkManager | 2.10.0 |
| 图表 | Vico | 2.0.1 |
| 序列化 | Kotlinx Serialization | 1.7.3 |
| 图片 | Coil | 3.0 |
| 2FA | OTP (Kotlin) | 自实现 |
| 构建工具 | Gradle KSP | 8.7.3 |
| 最低 API | Android 8.0 (API 26) | - |
| 目标 API | Android 15 (API 35) | - |

## 模块结构

```
com.ezbookkeeping.android/
├── EzBookkeepingApp.kt          # Application 类 (Hilt 入口)
├── MainActivity.kt             # 单 Activity
│
├── data/
│   ├── db/
│   │   ├── AppDatabase.kt      # Room Database
│   │   ├── converter/          # TypeConverter (List, Enum, BigDecimal 等)
│   │   │   ├── BigDecimalConverter.kt
│   │   │   ├── ListConverter.kt
│   │   │   └── EnumConverter.kt
│   │   ├── dao/
│   │   │   ├── UserDao.kt
│   │   │   ├── AccountDao.kt
│   │   │   ├── TransactionDao.kt
│   │   │   ├── CategoryDao.kt
│   │   │   ├── TagDao.kt
│   │   │   ├── TagGroupDao.kt
│   │   │   ├── TemplateDao.kt
│   │   │   ├── ExchangeRateDao.kt
│   │   │   ├── TokenDao.kt
│   │   │   └── ImportedTransactionDao.kt
│   │   └── entity/
│   │       ├── UserEntity.kt
│   │       ├── AccountEntity.kt
│   │       ├── TransactionEntity.kt
│   │       ├── CategoryEntity.kt
│   │       ├── TagEntity.kt
│   │       ├── TagGroupEntity.kt
│   │       ├── TemplateEntity.kt
│   │       ├── PictureEntity.kt
│   │       ├── ExchangeRateEntity.kt
│   │       ├── TokenEntity.kt
│   │       ├── ImportedTransactionEntity.kt
│   │       ├── ExternalAuthEntity.kt
│   │       └── CloudSettingEntity.kt
│   ├── model/                   # UI 展示模型 (区分 Entity)
│   │   ├── TransactionWithDetails.kt
│   │   ├── CategoryWithSubCategories.kt
│   │   ├── AccountWithBalance.kt
│   │   └── StatisticsResult.kt
│   └── repository/
│       ├── UserRepository.kt
│       ├── AccountRepository.kt
│       ├── TransactionRepository.kt
│       ├── CategoryRepository.kt
│       ├── TagRepository.kt
│       ├── TemplateRepository.kt
│       ├── ExchangeRateRepository.kt
│       ├── ImportExportRepository.kt
│       └── AuthRepository.kt
│
├── di/
│   ├── DatabaseModule.kt       # Room + DAO 提供
│   ├── RepositoryModule.kt     # Repository 绑定
│   └── ServiceModule.kt        # 外部服务绑定
│
├── domain/usecase/
│   ├── CreateTransactionUseCase.kt
│   ├── GetTransactionsUseCase.kt
│   ├── GetStatisticsUseCase.kt
│   ├── ImportDataUseCase.kt
│   ├── ExportDataUseCase.kt
│   ├── UpdateExchangeRatesUseCase.kt
│   ├── VoiceBookkeepingUseCase.kt
│   └── VerifyTotpUseCase.kt
│
├── ui/
│   ├── navigation/
│   │   ├── NavGraph.kt
│   │   └── Routes.kt
│   ├── theme/
│   │   ├── Theme.kt
│   │   ├── Color.kt
│   │   ├── Type.kt
│   │   └── ThemeMode.kt
│   ├── component/
│   │   ├── AmountInput.kt
│   │   ├── CategoryPicker.kt
│   │   ├── TagPicker.kt
│   │   ├── AccountPicker.kt
│   │   ├── DatePicker.kt
│   │   ├── CurrencyPicker.kt
│   │   ├── TransactionItem.kt
│   │   ├── StatChart.kt
│   │   └── LoadingIndicator.kt
│   └── screen/
│       ├── home/HomeScreen.kt
│       ├── login/LoginScreen.kt
│       ├── login/SignupScreen.kt
│       ├── login/UnlockScreen.kt
│       ├── transaction/TransactionListScreen.kt
│       ├── transaction/TransactionEditScreen.kt
│       ├── account/AccountListScreen.kt
│       ├── account/AccountEditScreen.kt
│       ├── category/CategoryListScreen.kt
│       ├── category/CategoryEditScreen.kt
│       ├── tag/TagListScreen.kt
│       ├── tag/TagEditScreen.kt
│       ├── template/TemplateListScreen.kt
│       ├── statistics/StatisticsScreen.kt
│       ├── statistics/InsightExplorerScreen.kt
│       ├── exchange/ExchangeRateScreen.kt
│       ├── settings/SettingsScreen.kt
│       ├── about/AboutScreen.kt
│       └── about/ApplicationLockScreen.kt
│
├── service/
│   ├── ExchangeRateSyncService.kt    # WorkManager 汇率定时同步
│   ├── ScheduledTransactionService.kt # WorkManager 定时交易
│   ├── ImportService.kt              # 数据导入引擎
│   ├── ExportService.kt              # 数据导出引擎
│   ├── LlmService.kt                 # LLM API 调用
│   ├── TotpService.kt                # TOTP 生成/验证
│   ├── AuthService.kt                # 认证/Token 管理
│   └── AppLockService.kt             # 应用锁逻辑
│
└── util/
    ├── CurrencyHelper.kt
    ├── DateTimeHelper.kt
    ├── NumberHelper.kt
    ├── ExchangeRateHelper.kt
    ├── ImportExportHelper.kt
    └── Constants.kt
```

## 数据库设计 (Room)

### 核心表

| 表名 | 主键 | 核心字段 | 对应 Go Model |
|------|------|---------|--------------|
| users | id (Long, auto) | username,email,password_hash,nickname,avatar,default_account_id,base_currency,timezone,date_format,currency_format,... | User |
| accounts | id (Long, auto) | user_id,type(ASSET/LIABILITY),name,icon,color,currency,balance,credit_limit,initial_balance,is_counting,sort_order | Account |
| transactions | id (Long, auto) | user_id,source_account_id,dest_account_id,source_amount,dest_amount,type(EXPENSE/INCOME/TRANSFER),category_id,tag_ids,template_id,comment,longitude,latitude,transaction_date,transaction_time | Transaction |
| categories | id (Long, auto) | user_id,type,parent_id,name,icon,color,sort_order,is_hidden | TransactionCategory |
| tag_groups | id (Long, auto) | user_id,name,sort_order | TransactionTagGroup |
| tags | id (Long, auto) | user_id,group_id,name | TransactionTag |
| templates | id (Long, auto) | user_id,name,amount,type,source_account_id,dest_account_id,category_id,tag_ids,comment,sort_order | TransactionTemplate |
| transaction_pictures | id (Long, auto) | transaction_id,original_name,mime_type,file_size,storage_path | TransactionPictureInfo |
| exchange_rates | id (Long, auto) | currency,rate,source,update_time | ExchangeRate |
| tokens | id (Long, auto) | user_id,token,type,expire_time | TokenRecord |
| imported_transactions | id (Long, auto) | user_id,source,original_data,parsed_data,status | ImportedTransaction |
| external_auths | id (Long, auto) | user_id,provider,provider_user_id,provider_username | UserExternalAuth |
| cloud_settings | id (Long, auto) | user_id,key,value | UserAppCloudSetting |

### 关系

- User 1:N Account (user_id)
- User 1:N Transaction (user_id)
- User 1:N Category (user_id)
- User 1:N TagGroup (user_id)
- TagGroup 1:N Tag (group_id)
- Transaction N:1 Account (source_account_id, dest_account_id)
- Transaction N:1 Category (category_id)
- Transaction N:N Tag (tag_ids, JSON Array)
- Transaction 1:N Picture (transaction_id)

## 导航设计

```
NavGraph:
├── login/{?mode}          # 登录/注册/忘记密码
├── unlock                 # 应用锁解锁
├── home                   # 主页（BottomNav）
│   ├── transactions       # 交易列表 Tab
│   ├── statistics         # 统计 Tab
│   ├── accounts           # 账户 Tab
│   └── settings           # 设置 Tab
├── transaction/edit/{id?} # 交易编辑
├── account/list           # 账户列表
├── account/edit/{id?}     # 账户编辑
├── category/list          # 分类列表
├── category/edit/{id?}    # 分类编辑
├── tag/list               # 标签列表
├── tag/edit/{id?}         # 标签编辑
├── template/list          # 模板列表
├── insight/explorer       # Insight Explorer
├── exchange/rates         # 汇率
├── import                 # 数据导入
├── export                 # 数据导出
└── about                  # 关于
```

## 安全设计

| 功能 | 实现方案 |
|------|---------|
| 密码存储 | bcrypt (via jBCrypt) |
| Token 认证 | JWT (本地签发) |
| 2FA | TOTP (RFC 6238, HMAC-SHA1, 30s step, 6 digits) |
| 应用锁 | BiometricPrompt + PIN (EncryptedSharedPreferences) |
| 登录限流 | 本地计数器 (5次失败锁定15分钟) |
| 敏感数据 | EncryptedSharedPreferences + SQLCipher (可选) |
