# ezBookkeeping Android - 任务清单

## Phase 1: 项目骨架 [0/8]
| # | 任务 | 状态 | 文件 |
|---|------|------|------|
| 1.1 | app/build.gradle.kts | ⬜ | app/build.gradle.kts |
| 1.2 | Gradle wrapper | ⬜ | gradle/wrapper/gradle-wrapper.properties |
| 1.3 | Gradlew 脚本 | ⬜ | gradlew, gradlew.bat |
| 1.4 | AndroidManifest | ⬜ | app/src/main/AndroidManifest.xml |
| 1.5 | 基础 strings | ⬜ | app/src/main/res/values/strings.xml |
| 1.6 | 主题资源 | ⬜ | app/src/main/res/values/themes.xml |
| 1.7 | Application 类 | ⬜ | EzBookkeepingApp.kt |
| 1.8 | MainActivity | ⬜ | MainActivity.kt |

## Phase 2: 数据层 [0/30]
| # | 任务 | 状态 | 文件 |
|---|------|------|------|
| 2.1 | UserEntity | ⬜ | entity/UserEntity.kt |
| 2.2 | AccountEntity | ⬜ | entity/AccountEntity.kt |
| 2.3 | TransactionEntity | ⬜ | entity/TransactionEntity.kt |
| 2.4 | CategoryEntity | ⬜ | entity/CategoryEntity.kt |
| 2.5 | TagEntity | ⬜ | entity/TagEntity.kt |
| 2.6 | TagGroupEntity | ⬜ | entity/TagGroupEntity.kt |
| 2.7 | TemplateEntity | ⬜ | entity/TemplateEntity.kt |
| 2.8 | PictureEntity | ⬜ | entity/PictureEntity.kt |
| 2.9 | ExchangeRateEntity | ⬜ | entity/ExchangeRateEntity.kt |
| 2.10 | TokenEntity | ⬜ | entity/TokenEntity.kt |
| 2.11 | ImportedTransactionEntity | ⬜ | entity/ImportedTransactionEntity.kt |
| 2.12 | ExternalAuthEntity | ⬜ | entity/ExternalAuthEntity.kt |
| 2.13 | CloudSettingEntity | ⬜ | entity/CloudSettingEntity.kt |
| 2.14 | BigDecimalConverter | ⬜ | converter/BigDecimalConverter.kt |
| 2.15 | ListConverter | ⬜ | converter/ListConverter.kt |
| 2.16 | EnumConverter | ⬜ | converter/EnumConverter.kt |
| 2.17 | UserDao | ⬜ | dao/UserDao.kt |
| 2.18 | AccountDao | ⬜ | dao/AccountDao.kt |
| 2.19 | TransactionDao | ⬜ | dao/TransactionDao.kt |
| 2.20 | CategoryDao | ⬜ | dao/CategoryDao.kt |
| 2.21 | TagDao | ⬜ | dao/TagDao.kt |
| 2.22 | TagGroupDao | ⬜ | dao/TagGroupDao.kt |
| 2.23 | TemplateDao | ⬜ | dao/TemplateDao.kt |
| 2.24 | ExchangeRateDao | ⬜ | dao/ExchangeRateDao.kt |
| 2.25 | ImportedTransactionDao | ⬜ | dao/ImportedTransactionDao.kt |
| 2.26 | AppDatabase | ⬜ | db/AppDatabase.kt |
| 2.27 | TransactionWithDetails | ⬜ | model/TransactionWithDetails.kt |
| 2.28 | CategoryWithSubCategories | ⬜ | model/CategoryWithSubCategories.kt |
| 2.29 | AccountWithBalance | ⬜ | model/AccountWithBalance.kt |
| 2.30 | StatisticsResult | ⬜ | model/StatisticsResult.kt |

## Phase 3: Repository + DI [0/12]
| # | 任务 | 状态 | 文件 |
|---|------|------|------|
| 3.1 | UserRepository | ⬜ | repository/UserRepository.kt |
| 3.2 | AccountRepository | ⬜ | repository/AccountRepository.kt |
| 3.3 | TransactionRepository | ⬜ | repository/TransactionRepository.kt |
| 3.4 | CategoryRepository | ⬜ | repository/CategoryRepository.kt |
| 3.5 | TagRepository | ⬜ | repository/TagRepository.kt |
| 3.6 | TemplateRepository | ⬜ | repository/TemplateRepository.kt |
| 3.7 | ExchangeRateRepository | ⬜ | repository/ExchangeRateRepository.kt |
| 3.8 | ImportExportRepository | ⬜ | repository/ImportExportRepository.kt |
| 3.9 | AuthRepository | ⬜ | repository/AuthRepository.kt |
| 3.10 | DatabaseModule | ⬜ | di/DatabaseModule.kt |
| 3.11 | RepositoryModule | ⬜ | di/RepositoryModule.kt |
| 3.12 | ServiceModule | ⬜ | di/ServiceModule.kt |

## Phase 4: Domain UseCase [0/8]
| # | 任务 | 状态 | 文件 |
|---|------|------|------|
| 4.1 | CreateTransactionUseCase | ⬜ | usecase/CreateTransactionUseCase.kt |
| 4.2 | GetTransactionsUseCase | ⬜ | usecase/GetTransactionsUseCase.kt |
| 4.3 | GetStatisticsUseCase | ⬜ | usecase/GetStatisticsUseCase.kt |
| 4.4 | ImportDataUseCase | ⬜ | usecase/ImportDataUseCase.kt |
| 4.5 | ExportDataUseCase | ⬜ | usecase/ExportDataUseCase.kt |
| 4.6 | UpdateExchangeRatesUseCase | ⬜ | usecase/UpdateExchangeRatesUseCase.kt |
| 4.7 | VoiceBookkeepingUseCase | ⬜ | usecase/VoiceBookkeepingUseCase.kt |
| 4.8 | VerifyTotpUseCase | ⬜ | usecase/VerifyTotpUseCase.kt |

## Phase 5: Service 层 [0/8]
| # | 任务 | 状态 | 文件 |
|---|------|------|------|
| 5.1 | ExchangeRateSyncService | ⬜ | service/ExchangeRateSyncService.kt |
| 5.2 | ScheduledTransactionService | ⬜ | service/ScheduledTransactionService.kt |
| 5.3 | ImportService | ⬜ | service/ImportService.kt |
| 5.4 | ExportService | ⬜ | service/ExportService.kt |
| 5.5 | LlmService | ⬜ | service/LlmService.kt |
| 5.6 | TotpService | ⬜ | service/TotpService.kt |
| 5.7 | AuthService | ⬜ | service/AuthService.kt |
| 5.8 | AppLockService | ⬜ | service/AppLockService.kt |

## Phase 6: 主题+导航 [0/6]
| # | 任务 | 状态 | 文件 |
|---|------|------|------|
| 6.1 | Theme | ⬜ | theme/Theme.kt |
| 6.2 | Color | ⬜ | theme/Color.kt |
| 6.3 | Type | ⬜ | theme/Type.kt |
| 6.4 | Routes | ⬜ | navigation/Routes.kt |
| 6.5 | NavGraph | ⬜ | navigation/NavGraph.kt |
| 6.6 | ThemeMode | ⬜ | theme/ThemeMode.kt |

## Phase 7: 通用组件 [0/12]
| # | 任务 | 状态 | 文件 |
|---|------|------|------|
| 7.1 | AmountInput | ⬜ | component/AmountInput.kt |
| 7.2 | CategoryPicker | ⬜ | component/CategoryPicker.kt |
| 7.3 | TagPicker | ⬜ | component/TagPicker.kt |
| 7.4 | AccountPicker | ⬜ | component/AccountPicker.kt |
| 7.5 | DatePicker | ⬜ | component/DatePicker.kt |
| 7.6 | TimePicker | ⬜ | component/TimePicker.kt |
| 7.7 | CurrencyPicker | ⬜ | component/CurrencyPicker.kt |
| 7.8 | TransactionItem | ⬜ | component/TransactionItem.kt |
| 7.9 | StatChart | ⬜ | component/StatChart.kt |
| 7.10 | LoadingIndicator | ⬜ | component/LoadingIndicator.kt |
| 7.11 | ConfirmDialog | ⬜ | component/ConfirmDialog.kt |
| 7.12 | SearchBar | ⬜ | component/SearchBar.kt |

## Phase 8: UI 页面 [0/37]
| # | 任务 | 状态 | 文件 |
|---|------|------|------|
| 8.1 | LoginScreen + VM | ⬜ | screen/login/ |
| 8.2 | SignupScreen + VM | ⬜ | screen/login/ |
| 8.3 | UnlockScreen + VM | ⬜ | screen/login/ |
| 8.4 | ForgotPasswordScreen + VM | ⬜ | screen/login/ |
| 8.5 | HomeScreen + VM | ⬜ | screen/home/ |
| 8.6 | TransactionListScreen + VM | ⬜ | screen/transaction/ |
| 8.7 | TransactionEditScreen + VM | ⬜ | screen/transaction/ |
| 8.8 | StatisticsScreen + VM | ⬜ | screen/statistics/ |
| 8.9 | AccountOverviewScreen + VM | ⬜ | screen/account/ |
| 8.10 | AccountListScreen + VM | ⬜ | screen/account/ |
| 8.11 | AccountEditScreen + VM | ⬜ | screen/account/ |
| 8.12 | CategoryListScreen + VM | ⬜ | screen/category/ |
| 8.13 | CategoryEditScreen + VM | ⬜ | screen/category/ |
| 8.14 | TagListScreen + VM | ⬜ | screen/tag/ |
| 8.15 | TagEditScreen + VM | ⬜ | screen/tag/ |
| 8.16 | TemplateListScreen + VM | ⬜ | screen/template/ |
| 8.17 | InsightExplorerScreen + VM | ⬜ | screen/statistics/ |
| 8.18 | ExchangeRateScreen + VM | ⬜ | screen/exchange/ |
| 8.19 | SettingsScreen + VM | ⬜ | screen/settings/ |
| 8.20 | AboutScreen | ⬜ | screen/about/ |
| 8.21 | ApplicationLockScreen + VM | ⬜ | screen/about/ |
| 8.22 | ImportScreen + VM | ⬜ | screen/transaction/ |
| 8.23 | ExportScreen + VM | ⬜ | screen/transaction/ |

## Phase 9: 国际化 [0/19]
| # | 任务 | 状态 | 语言 |
|---|------|------|------|
| 9.1 | strings.xml (en) | ⬜ | 英语 |
| 9.2 | strings.xml (zh) | ⬜ | 中文简体 |
| 9.3 | strings.xml (zh-TW) | ⬜ | 中文繁体 |
| 9.4 | strings.xml (ja) | ⬜ | 日语 |
| 9.5 | strings.xml (ko) | ⬜ | 韩语 |
| 9.6 | strings.xml (de) | ⬜ | 德语 |
| 9.7 | strings.xml (fr) | ⬜ | 法语 |
| 9.8 | strings.xml (es) | ⬜ | 西班牙语 |
| 9.9 | strings.xml (ru) | ⬜ | 俄语 |
| 9.10 | strings.xml (it) | ⬜ | 意大利语 |
| 9.11 | strings.xml (pt-BR) | ⬜ | 葡萄牙语(巴西) |
| 9.12 | strings.xml (nl) | ⬜ | 荷兰语 |
| 9.13 | strings.xml (tr) | ⬜ | 土耳其语 |
| 9.14 | strings.xml (th) | ⬜ | 泰语 |
| 9.15 | strings.xml (vi) | ⬜ | 越南语 |
| 9.16 | strings.xml (uk) | ⬜ | 乌克兰语 |
| 9.17 | strings.xml (sl) | ⬜ | 斯洛文尼亚语 |
| 9.18 | strings.xml (kn) | ⬜ | 卡纳达语 |
| 9.19 | strings.xml (ta) | ⬜ | 泰米尔语 |

## Phase 10: 构建+推送 [0/3]
| # | 任务 | 状态 |
|---|------|------|
| 10.1 | 本地构建验证 | ⬜ |
| 10.2 | git init + 初始提交 | ⬜ |
| 10.3 | 推送到 GitHub | ⬜ |

**总计: 143 任务 | 已完成: 0 | 剩余: 143**
