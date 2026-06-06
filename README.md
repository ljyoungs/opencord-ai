# opencord-ai

> 💬 AI 智能客服系统 — 从零构建一个基于 LLM 的多渠道客服平台。

## 项目定位

这是一个**完整的 AI 客服系统**，对标真实产品。包含前端管理界面 + 后端 API + AI 对话引擎 + 知识库管理。

面试时你可以说：**"我独立开发了一套 AI 客服系统，从架构设计到前后端实现都是自己做的"**。

## 目录结构

```
opencord-ai/
├── README.md                   ← 本文件（系统架构 + 功能总览）
├── docs/                       ← 架构设计文档
│   ├── 01-系统设计/
│   ├── 02-对话引擎/
│   ├── 03-知识库管理/
│   ├── 04-多渠道接入/
│   └── 05-数据分析/
├── backend/                    ← FastAPI 后端
│   ├── app/
│   │   ├── api/                ← REST API
│   │   ├── core/               ← 配置 & 中间件
│   │   ├── models/             ← 数据模型
│   │   ├── services/           ← 业务逻辑
│   │   │   ├── chat_service.py     ← 对话引擎
│   │   │   ├── kb_service.py       ← 知识库服务
│   │   │   └── analytics.py        ← 数据分析
│   │   └── workers/            ← 后台任务
│   ├── main.py
│   └── requirements.txt
├── frontend/                   ← Vue 3 管理界面
│   ├── src/
│   │   ├── views/              ← 页面
│   │   ├── components/         ← 组件
│   │   └── api/                ← 接口调用
│   └── package.json
├── examples/                   ← 演示对话
├── tests/
├── docker-compose.yml
└── LICENSE
```

## 🏗️ 系统架构

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  管理后台     │     │  API 网关    │     │  LLM 引擎    │
│  (Vue 3)     │ ←→  │  (FastAPI)   │ ←→  │  (OpenAI)    │
└──────────────┘     └──────┬───────┘     └──────────────┘
                            │
                   ┌────────┴────────┐
                   │                 │
              ┌────┴────┐      ┌────┴────┐
              │ 知识库   │      │ 数据库   │
              │ (向量DB) │      │ (MySQL)  │
              └─────────┘      └─────────┘
```

## 📋 待填充功能模块

| # | 功能 | 状态 | 说明 |
|---|------|------|------|
| 01 | 项目骨架搭建 | ⏳ | FastAPI + Vue 3 基础框架 |
| 02 | 对话引擎 | ⏳ | OpenAI API 对接 + 流式输出 |
| 03 | 知识库管理 | ⏳ | 文档上传 → 分块 → 向量化 |
| 04 | 意图识别 | ⏳ | FAQ 匹配 + LLM 兜底 |
| 05 | 管理后台 | ⏳ | 对话记录、数据统计 |
| 06 | 多渠道接入 | ⏳ | 微信/网页/API 多端 |

## 🚀 快速开始

```bash
# 后端
cd backend
pip install -r requirements.txt
python main.py

# 前端
cd frontend
npm install
npm run dev
```

## 📦 技术栈

| 层级 | 技术 |
|------|------|
| **前端** | Vue 3 + TypeScript + Element Plus |
| **后端** | FastAPI + SQLAlchemy + Celery |
| **AI 引擎** | OpenAI API + LangChain |
| **知识库** | ChromaDB / FAISS |
| **数据库** | MySQL + Redis |

---

> 💡 **第一步填充建议**：先搭 FastAPI 骨架（`backend/main.py`），写一个 `/api/chat` 接口调用 OpenAI，让对话先跑起来。
