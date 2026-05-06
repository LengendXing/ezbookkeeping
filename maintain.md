## v1.4.1 - 2026-05-06

### 变更内容
- 新增语音记账功能：用户可通过 Web Speech API 口述交易内容，由 LLM 后端解析为结构化交易数据
- 新增桌面端 `VoiceTransactionDialog.vue` 组件（Vuetify 3）
- 新增移动端 `VoiceTransactionSheet.vue` 组件（Framework7）
- 新增后端 `ParseVoiceTextHandler` API 处理语音文本解析（POST `/v1/llm/transactions/parse_voice_text.json`）
- 新增语音交易解析系统提示词模板 `prompt/voice_transaction_parsing.tmpl`
- 新增 `TransactionFromVoice` 配置项及相关服务端设置和前端特性标志

### 影响范围
- 后端：LLM API 模块、服务器设置 API、配置系统
- 前端：桌面端和移动端交易页面、Store/Service 层、i18n

### 功能列表
- 语音记账（桌面端 + 移动端）
- LLM 语音文本结构化解析
- Web Speech API 语音识别（浏览器内置）
