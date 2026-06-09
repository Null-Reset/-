# AI Companion - 专属AI伴侣

一款纯本地、轻量化、无后端、无账号的 AI Agent 情感陪伴聊天应用。

## ✨ 核心特性

### 🤖 多 Provider AI 接入
- 支持 DeepSeek / OpenAI / 通义千问 / 智谱GLM
- 用户自选 API 服务商，配置自己的 API Key
- 流式对话输出，打字机效果实时显示

### 🧠 语义记忆系统
- 基于向量嵌入的语义检索，精准匹配相关记忆
- 四维记忆分类：情感记忆 / 用户偏好 / 长期记忆 / 短期记忆
- 智能记忆筛选：自动评估重要度，清理过期低价值记忆
- 记忆可视化：直观查看 AI 记住了什么

### 🔄 深度自省机制
每轮对话后自动执行：
1. **对话摘要生成** — 理解对话核心内容
2. **用户情绪分析** — 感知你的情感状态
3. **需求识别** — 发现你的隐性需求
4. **回复质量评估** — 自我反思回复是否得当
5. **记忆筛选更新** — 沉淀值得记住的信息
6. **人格微调建议** — 持续优化交互风格

### 🎭 可配置人格系统
- 6 套内置人格模板（温柔恋人/阳光开朗/知性伴侣/甜蜜粘人/傲娇毒舌/知心好友）
- 支持自定义创建人格（名字/性格/说话风格/关系标签）
- 人格自省微调：AI 会根据对话自动调整语气和风格

### 💕 情感陪伴向
- 专注情感需求：虚拟恋人、暖心伴侣、知心好友
- 情感记忆优先：记住你的情绪变化和重要时刻
- 关系进展追踪：AI 会感知你们关系的亲密度变化

### 🎨 温暖治愈 UI
- 柔和珊瑚粉配色
- 圆角卡片 + 微动效
- 浅色/深色主题切换
- 打字机效果

### 🔒 极致隐私
- 所有数据本地存储（SQLite）
- 零云端服务器
- 无用户注册/登录
- API Key 本地加密存储

## 📦 技术栈

| 模块 | 技术 |
|------|------|
| 跨端框架 | Flutter 3.2+ |
| 状态管理 | Flutter Riverpod |
| 本地数据库 | sqflite (SQLite) |
| 网络请求 | Dio |
| 向量嵌入 | LLM API (text-embedding) |
| 动画 | flutter_animate |
| 字体 | Google Fonts (Noto Sans SC) |

## 🚀 快速开始

### 环境要求
- Flutter SDK 3.2+
- Dart SDK 3.2+
- Android Studio / VS Code
- Android SDK (API 21+)

### 安装步骤

```bash
# 1. 克隆项目
cd ai_companion

# 2. 获取依赖
flutter pub get

# 3. 创建字体目录（可选，不创建会使用默认字体）
mkdir -p assets/fonts
# 下载 Noto Sans SC 字体文件放入 assets/fonts/

# 4. 运行
flutter run

# 5. 构建 APK
flutter build apk --release
```

### 首次使用

1. 打开应用 → 进入设置
2. 选择 AI 服务商（推荐 DeepSeek）
3. 输入你的 API Key
4. 回到首页，选择你喜欢的人格
5. 点击 "+" 创建新对话
6. 开始聊天！

## 📁 项目结构

```
ai_companion/
├── lib/
│   ├── main.dart                    # 应用入口
│   ├── app.dart                     # 应用配置
│   ├── config/
│   │   ├── constants.dart           # 常量定义
│   │   └── theme.dart               # 主题配置
│   ├── models/
│   │   ├── message.dart             # 消息模型
│   │   ├── conversation.dart        # 会话模型
│   │   ├── persona.dart             # 人格模型
│   │   ├── memory.dart              # 记忆模型
│   │   └── reflection.dart          # 自省模型
│   ├── services/
│   │   ├── llm/
│   │   │   └── llm_service.dart     # LLM 服务（多Provider）
│   │   ├── memory/
│   │   │   └── memory_service.dart  # 记忆服务（语义检索）
│   │   ├── reflection/
│   │   │   └── reflection_service.dart  # 自省服务
│   │   └── storage/
│   │       ├── database.dart        # SQLite 数据库
│   │       └── preferences.dart     # 偏好设置
│   ├── providers/
│   │   └── chat_provider.dart       # 状态管理
│   ├── screens/
│   │   ├── home/home_screen.dart    # 首页
│   │   ├── chat/chat_screen.dart    # 聊天页
│   │   ├── settings/settings_screen.dart  # 设置页
│   │   ├── persona/persona_screen.dart    # 人格配置页
│   │   └── memory/memory_screen.dart      # 记忆可视化页
│   └── widgets/                     # 通用组件
├── pubspec.yaml
└── README.md
```

## 🔧 配置说明

### API Key 配置

| 服务商 | 获取地址 | 推荐模型 |
|--------|---------|---------|
| DeepSeek | platform.deepseek.com | deepseek-chat |
| OpenAI | platform.openai.com | gpt-4o-mini |
| 通义千问 | dashscope.console.aliyun.com | qwen-plus |
| 智谱GLM | open.bigmodel.cn | glm-4-flash |

### 嵌入模型说明

应用使用 LLM API 生成文本嵌入向量用于语义记忆检索：

| 服务商 | 嵌入模型 | 成本 |
|--------|---------|------|
| DeepSeek | deepseek-chat (兼容模式) | 极低 |
| OpenAI | text-embedding-3-small | ~$0.02/百万token |
| 通义千问 | text-embedding-v2 | 极低 |
| 智谱GLM | embedding-3 | 极低 |

> 嵌入 API 成本极低，日常使用几乎可忽略不计。

## 📋 后续迭代方向

- [ ] 多会话管理增强（搜索、排序、归档）
- [ ] 自省日志查看页面
- [ ] 记忆图谱可视化（关系网络图）
- [ ] 人格模板市场
- [ ] 语音输入/输出
- [ ] 图片发送支持
- [ ] 数据导出/备份
- [ ] iOS 端适配

## 📄 License

MIT License
