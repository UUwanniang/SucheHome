# SucheHome

简洁、清新的移动端 Web 应用 — AI 聊天、记忆管理、个人中心、语音交互、视觉创作。

## 技术栈

- React 19 + TypeScript
- Vite 6
- Tailwind CSS 4
- React Router 7
- Zustand（状态持久化）

## 快速开始

```bash
npm install
npm run dev
```

访问 http://localhost:5173

## 项目结构

```
src/
├── components/       # UI 组件
│   ├── chat/         # 聊天相关
│   ├── home/         # 首页九宫格
│   └── layout/       # 布局与通用
├── config/           # 应用配置（九宫格入口等）
├── hooks/            # 自定义 Hooks（语音等）
├── lib/              # 工具函数
├── pages/            # 路由页面
├── services/         # API 服务层（聊天、记忆、生图）
├── store/            # Zustand 状态
└── types/            # TypeScript 类型
```

## 功能模块

| 模块 | 状态 | 说明 |
|------|------|------|
| 首页导航 | ✅ | 九宫格 APP 图标布局 |
| AI 聊天 | ✅ | 演示模式 + OpenAI 兼容 API |
| 系统设置 | ✅ | 主题切换、API 配置 |
| 记忆管理 | 🔜 | 服务占位已预留 |
| 个人中心 | 🔜 | 页面占位 |
| 语音交互 | 🔜 | useSpeech Hook 已预留 |
| 视觉创作 | 🔜 | creativeService 已预留 |

## 后续扩展

1. **记忆模块**：在 `memoryService.ts` 接入向量数据库
2. **语音模块**：基于 `useSpeech.ts` 完善 VoicePage
3. **生图模块**：在 `creativeService.ts` 接入生图 API
