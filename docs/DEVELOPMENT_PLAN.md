# ezBookkeeping Android - 开发计划

## 当前状态

- [x] 项目目录结构已创建
- [x] settings.gradle.kts 已写入
- [x] gradle.properties 已写入
- [x] build.gradle.kts (root) 已写入
- [x] 需求文档、架构文档已写入
- [ ] 以下为剩余开发任务

---

## Phase 1: 项目骨架 (预计文件: 8)

### 1.1 Gradle 配置
- [ ] app/build.gradle.kts — 应用模块构建配置（依赖声明、compose 配置、ksp 配置）
- [ ] gradle/wrapper/gradle-wrapper.properties — Gradle 8.11.1 wrapper
- [ ] gradlew / gradlew.bat — Gradle wrapper 脚本

### 1.2 Android 配置
- [ ] app/src/main/AndroidManifest.xml — 权限声明、Activity、Service 声明
- [ ] app/src/main/res/values/strings.xml — 基础英文字符串
- [ ] app/src/main/res/values/themes.xml — 主题资源
- [ ] app/src/main/res/values/colors.xml — 颜色资源

### 1.3 入口文件
- [ ] EzBookkeepingApp.kt — Application 类 (@HiltAndroidApp)
- [ ] MainActivity.kt — 单 Activity (@AndroidEntryPoint, setContent)

---

## Phase 2: 数据层 (预计文件: 30+)

### 2.1 Room Entity (13 文件)
- [ ] UserEntity.kt — 用户实体
- [ ] AccountEntity.kt — 账户实体 (type: ASSET/LIABILITY)
- [ ] TransactionEntity.kt — 交易实体 (type: EXPENSE/INCOME/TRANSFER)
- [ ] CategoryEntity.kt — 分类实体 (两级, parent_id)
- [ ] TagEntity.kt — 标签实体
- [ ] TagGroupEntity.kt — 标签组实体
- [ ] TemplateEntity.kt — 交易模板实体
- [ ] PictureEntity.kt — 交易图片实体
- [ ] ExchangeRateEntity.kt — 汇率实体
- [ ] TokenEntity.kt — Token 实体
- [ ] ImportedTransactionEntity.kt — 导入交易实体
- [ ] ExternalAuthEntity.kt — 外部认证实体
- [ ] CloudSettingEntity.kt — 云设置实体

### 2.2 TypeConverter (3 文件)
- [ ] BigDecimalConverter.kt — BigDecimal <-> String
- [ ] ListConverter.kt — List<Long> <-> JSON String
- [ ] EnumConverter.kt — Enum <-> String

### 2.3 DAO (9 文件)
- [ ] UserDao.kt — 用户 CRUD + 查询
- [ ] AccountDao.kt — 账户 CRUD + 余额查询 + 排序
- [ ] TransactionDao.kt — 交易 CRUD + 筛选 + 统计 + 分页
- [ ] CategoryDao.kt — 分类 CRUD + 树形查询
- [ ] TagDao.kt — 标签 CRUD
- [ ] TagGroupDao.kt — 标签组 CRUD
- [ ] TemplateDao.kt — 模板 CRUD
- [ ] ExchangeRateDao.kt — 汇率 CRUD + 按币种查询
- [ ] ImportedTransactionDao.kt — 导入交易 CRUD

### 2.4 Database
- [ ] AppDatabase.kt — RoomDatabase 定义 + 迁移策略

### 2.5 展示模型 (4 文件)
- [ ] TransactionWithDetails.kt — 交易+分类+账户+标签联合查询
- [ ] CategoryWithSubCategories.kt — 分类+子分类
- [ ] AccountWithBalance.kt — 账户+计算余额
- [ ] StatisticsResult.kt — 统计结果模型

---

## Phase 3: Repository + DI (预计文件: 15)

### 3.1 Repository (9 文件)
- [ ] UserRepository.kt
- [ ] AccountRepository.kt
- [ ] TransactionRepository.kt
- [ ] CategoryRepository.kt
- [ ] TagRepository.kt
- [ ] TemplateRepository.kt
- [ ] ExchangeRateRepository.kt
- [ ] ImportExportRepository.kt
- [ ] AuthRepository.kt

### 3.2 Hilt Module (3 文件)
- [ ] DatabaseModule.kt — 提供 AppDatabase, 各 DAO
- [ ] RepositoryModule.kt — 绑定 Repository 接口到实现
- [ ] ServiceModule.kt — 提供外部服务实例

---

## Phase 4: Domain UseCase (预计文件: 8)

- [ ] CreateTransactionUseCase.kt — 创建交易（含余额更新）
- [ ] GetTransactionsUseCase.kt — 获取交易列表（含筛选排序）
- [ ] GetStatisticsUseCase.kt — 统计计算（按维度聚合）
- [ ] ImportDataUseCase.kt — 数据导入（格式检测+解析+入库）
- [ ] ExportDataUseCase.kt — 数据导出
- [ ] UpdateExchangeRatesUseCase.kt — 汇率更新（多源）
- [ ] VoiceBookkeepingUseCase.kt — 语音->LLM->结构化交易
- [ ] VerifyTotpUseCase.kt — TOTP 验证

---

## Phase 5: Service 层 (预计文件: 8)

- [ ] ExchangeRateSyncService.kt — WorkManager 汇率定时同步
- [ ] ScheduledTransactionService.kt — WorkManager 定时交易创建
- [ ] ImportService.kt — 导入引擎（CSV/OFX/QIF/支付宝/微信等解析器注册）
- [ ] ExportService.kt — 导出引擎
- [ ] LlmService.kt — LLM API 封装（OpenAI/Google/Anthropic/Ollama）
- [ ] TotpService.kt — TOTP 生成/验证（RFC 6238）
- [ ] AuthService.kt — JWT 签发/验证/刷新
- [ ] AppLockService.kt — 应用锁逻辑（PIN/Biometric）

---

## Phase 6: UI 主题 + 导航 (预计文件: 6)

- [ ] Theme.kt — Material 3 主题 (亮色/暗色)
- [ ] Color.kt — 颜色定义
- [ ] Type.kt — 字体排版
- [ ] Routes.kt — 路由定义
- [ ] NavGraph.kt — 导航图
- [ ] ThemeMode.kt — 主题模式枚举

---

## Phase 7: UI 通用组件 (预计文件: 10+)

- [ ] AmountInput.kt — 金额输入（支持多币种格式）
- [ ] CategoryPicker.kt — 分类选择器（两级）
- [ ] TagPicker.kt — 标签选择器（多选）
- [ ] AccountPicker.kt — 账户选择器
- [ ] DatePicker.kt — 日期选择（自定义周起始日）
- [ ] TimePicker.kt — 时间选择
- [ ] CurrencyPicker.kt — 币种选择器
- [ ] TransactionItem.kt — 交易列表项组件
- [ ] StatChart.kt — 统计图表组件（Vico 封装）
- [ ] LoadingIndicator.kt — 加载指示器
- [ ] ConfirmDialog.kt — 确认对话框
- [ ] SearchBar.kt — 搜索栏

---

## Phase 8: UI 页面 (预计文件: 20+)

### 认证
- [ ] LoginScreen.kt — 登录页
- [ ] SignupScreen.kt — 注册页
- [ ] UnlockScreen.kt — 应用锁解锁页
- [ ] ForgotPasswordScreen.kt — 忘记密码页

### 主页
- [ ] HomeScreen.kt — 主页（BottomNavigation 4 Tab）
- [ ] TransactionListScreen.kt — 交易列表（筛选+搜索+分页）
- [ ] TransactionEditScreen.kt — 交易编辑/新增
- [ ] StatisticsScreen.kt — 统计概览
- [ ] AccountOverviewScreen.kt — 账户总览 Tab

### 管理
- [ ] AccountListScreen.kt — 账户列表
- [ ] AccountEditScreen.kt — 账户编辑
- [ ] CategoryListScreen.kt — 分类列表
- [ ] CategoryEditScreen.kt — 分类编辑
- [ ] TagListScreen.kt — 标签列表
- [ ] TagEditScreen.kt — 标签编辑
- [ ] TemplateListScreen.kt — 模板列表

### 分析
- [ ] InsightExplorerScreen.kt — 自定义维度查询
- [ ] ExchangeRateScreen.kt — 汇率页

### 设置
- [ ] SettingsScreen.kt — 设置页
- [ ] AboutScreen.kt — 关于页
- [ ] ApplicationLockScreen.kt — 应用锁设置

### 导入导出
- [ ] ImportScreen.kt — 数据导入
- [ ] ExportScreen.kt — 数据导出

### ViewModel (每个 Screen 配套)
- [ ] LoginViewModel.kt
- [ ] SignupViewModel.kt
- [ ] HomeViewModel.kt
- [ ] TransactionListViewModel.kt
- [ ] TransactionEditViewModel.kt
- [ ] AccountListViewModel.kt
- [ ] AccountEditViewModel.kt
- [ ] CategoryListViewModel.kt
- [ ] CategoryEditViewModel.kt
- [ ] TagListViewModel.kt
- [ ] TemplateListViewModel.kt
- [ ] StatisticsViewModel.kt
- [ ] InsightExplorerViewModel.kt
- [ ] ExchangeRateViewModel.kt
- [ ] SettingsViewModel.kt
- [ ] ImportViewModel.kt
- [ ] ExportViewModel.kt

---

## Phase 9: 国际化 (预计文件: 19)

- [ ] values/strings.xml — 英语 (基础)
- [ ] values-zh/strings.xml — 中文简体
- [ ] values-zh-rTW/strings.xml — 中文繁体
- [ ] values-ja/strings.xml — 日语
- [ ] values-ko/strings.xml — 韩语
- [ ] values-de/strings.xml — 德语
- [ ] values-fr/strings.xml — 法语
- [ ] values-es/strings.xml — 西班牙语
- [ ] values-ru/strings.xml — 俄语
- [ ] values-it/strings.xml — 意大利语
- [ ] values-pt-rBR/strings.xml — 葡萄牙语(巴西)
- [ ] values-nl/strings.xml — 荷兰语
- [ ] values-tr/strings.xml — 土耳其语
- [ ] values-th/strings.xml — 泰语
- [ ] values-vi/strings.xml — 越南语
- [ ] values-uk/strings.xml — 乌克兰语
- [ ] values-sl/strings.xml — 斯洛文尼亚语
- [ ] values-kn/strings.xml — 卡纳达语
- [ ] values-ta/strings.xml — 泰米尔语

---

## Phase 10: 构建 + 推送

- [ ] 本地构建验证
- [ ] git init + 初始提交
- [ ] 推送到 github.com/wodedajiba/ezbookkeeping-android

---

## 总计文件数: 约 120-140 个

## 执行顺序

Phase 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10

每个 Phase 内部可并行创建文件。Phase 2-4 为数据层核心，优先完成。
