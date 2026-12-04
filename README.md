# Everyday AI Agent Guide / 普通人的 AI 智能体实用手册

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

> **English Overview**  
> **Everyday AI Agent Guide** is a plain-language, zero-code handbook and reusable template collection for everyday users—students, writers, researchers, and beginners—who want to work productively and safely with AI agents (such as Claude, ChatGPT, Gemini, and desktop/CLI coding agents) without needing a programming background.  
> Instead of framework source code, this repository focuses on the practical gaps beginners actually hit: scoping tasks clearly, setting safety guardrails so AI does not accidentally break or delete local files, fact-checking outputs against hallucinations, and verifying results honestly.

> **中文简介**  
> 一份写给**非程序员**的 AI 智能体（AI Agents）实用手册与通用模板库。不讲晦涩代码，只解决普通人日常用 AI 干活时最容易踩的真实问题：**怎么把需求说清楚、怎么防 AI 误删或乱改文件、怎么快速识破 AI 胡说八道、怎么客观验收 AI 交出来的东西。**

---

## 为什么做这个项目 / Why This Project Exists

GitHub 上绝大多数关于 AI 智能体的项目都是面向开发者的框架代码、SDK 或协议规范。但在现实里，越来越多几乎没有编程经验的普通人，已经开始用 AI 智能体帮忙整理本地文件、做资料调研、写学习笔记、搭小工具和处理日常任务。

新手真正卡住的地方，往往不是“看不懂代码”，而是这些高频痛点：

- **需求越聊越偏**：没有结构化地交代背景和边界，来回聊十几轮反而把原本正常的内容改坏。
- **缺少安全防线**：一不小心把重要文件直接覆盖或删除，事后发现没有备份也无法回退。
- **盲信 AI 输出**：AI 一本正经地给出过时规则、编造链接或错误数字，新手不知道如何快速复核。
- **误把“写完了”当“能用了”**：AI 说“已完美完成”，实际上连基本场景都没验证过。

本项目希望填补这个空白：用日常语言把核心概念讲透，并把经过实践检验的**避坑清单**与**拿来就能复制修改的纯文本模板**整理成开放、可持续演进的公共资料。

---

## 适合谁看 / Who This Is For

- 几乎没有编程经验，但想把 AI 当成靠谱学习/工作搭档的普通用户
- 在校学生、研究者、自由职业者与内容创作者
- 刚开始使用具备文件读写或联网能力的 AI 智能体、希望建立安全使用习惯的新手

---

## 内容导航 / What's Inside

### 1. 零基础实战指南 (`docs/`)

| 文件 | 主题 | 解决什么问题 |
|---|---|---|
| [01-concepts-in-plain-language.md](./docs/01-concepts-in-plain-language.md) | 零基础术语人话版 | 用生活类比讲清 Prompt、Context、Rules、Skills、Tools/MCP、Agent 与幻觉 |
| [02-common-pitfalls-and-safety.md](./docs/02-common-pitfalls-and-safety.md) | 新手最容易踩的 10 个坑与安全底线 | 防止误删文件、泄露隐私、额度暴雷、上下文污染与多 AI 互相覆盖 |
| [03-fact-checking-ai-outputs.md](./docs/03-fact-checking-ai-outputs.md) | 3 分钟防幻觉核验法 | 快速识别 AI 编造数据、过时条款与虚假引用，附实操追问句式 |

### 2. 复制即用的纯文本模板 (`templates/`)

| 文件 | 模板用途 | 怎么用 |
|---|---|---|
| [task-brief-template.md](./templates/task-brief-template.md) | 通用任务需求单模板 | 下达较复杂任务前填一遍再发给 AI，大幅减少返工 |
| [safety-rules-template.md](./templates/safety-rules-template.md) | 个人安全底线规则模板 | 直接粘贴到 AI 工具的自定义指令 / 系统规则中，守住数据安全 |
| [review-checklist.md](./templates/review-checklist.md) | AI 交活五级验收核查表 | 帮你在验收时分清“写完了”“测过了”和“真能用” |

---

## 快速上手（5 分钟路线） / Quick Start

1. **先读避坑**：如果你已经让 AI 帮你在电脑上处理文件，建议先花 3 分钟扫一遍 [新手 10 个坑与安全底线](./docs/02-common-pitfalls-and-safety.md)。
2. **加上护栏**：打开 [个人安全底线规则模板](./templates/safety-rules-template.md)，按你的实际情况微调后放进 AI 的自定义指令里。
3. **规范派活**：下次遇到需要多步完成的任务，用 [通用任务需求单模板](./templates/task-brief-template.md) 写清目标和边界，再对照 [五级验收核查表](./templates/review-checklist.md) 检查成品。

---

## 路线图 / Roadmap

- [x] 建立项目结构、开源协议（MIT）与新手友好贡献指南
- [x] 发布首批 3 篇零基础核心指南（术语、安全避坑、防幻觉核验）
- [ ] 发布首批 3 套可直接复用的纯文本模板（需求单、安全规则、验收清单）
- [ ] 补充英文精简版指南（`docs/en/`），方便更多国际新手直接阅读
- [ ] 整理“学生/研究者场景”与“本地文件整理场景”的真实前后对比案例
- [ ] 收集社区反馈的高频踩坑案例，持续更新避坑清单

---

## 编写原则 / Guiding Principles

1. **讲人话**：不假设读者懂编程，每个概念尽量配日常例子。
2. **重实操**：优先给能直接复制修改的模板与清单，少讲空洞大道理。
3. **守真实**：只记录真实会遇到的问题与可靠做法，不夸大效果，不编造案例。
4. **安全第一**：所有流程默认强调“可撤回、先备份、不外传隐私凭据”。

---

## 参与贡献 / Contributing

不需要会写代码也能参与开源！你可以提 Issue 分享踩坑经历、指出写得不够清楚的地方，或通过 GitHub 网页版直接提交文档改进与翻译。详情请看 [CONTRIBUTING.md](./CONTRIBUTING.md)。

---

## 开源协议 / License

本项目采用 [MIT License](./LICENSE) 开源。你可以自由阅读、复制、修改并分享给需要的人。
