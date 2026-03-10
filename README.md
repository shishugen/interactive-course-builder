# Interactive Course Builder

面向大专学生的交互式课程大纲与内容生成器

## 简介

Interactive Course Builder 是一个 OpenClaw skill，帮助教师快速生成结构化、适合职业教育的课程内容。通过 5 阶段对话流程，逐步收集需求、生成目录、编写章节，最终输出完整的课程材料。

## 主要特性

- **5 阶段工作流**：基础信息 → 目录确认 → 章节生成 → 循环后续章节 → 完成总结
- **强制确认机制**：每阶段都需要用户确认才能继续，确保内容符合预期
- **深度章节内容**：每章 20000-50000 字，支持 2-3 课时教学
- **自动文件保存**：课程大纲、各章节、总结均自动保存到指定目录
- **灵活配置**：可自定义章节数、每章知识点数量、输出目录

## 适用场景

- 职业院校教师准备新课
- 培训讲师开发教材
- 需要快速生成结构化课程大纲和内容的任何场景
- 支持 Python、Java、数据分析等技术方向（可扩展）

## 快速开始

### 1. 安装

```bash
# 如果你有 clawhub CLI
clawhub install interactive-course-builder

# 或手动克隆到 skills 目录
git clone https://github.com/shishugen/interactive-course-builder.git ~/.openclaw/workspace/skills/interactive-course-builder
```

### 2. 使用

在你的 OpenClaw 会话中，告诉它你想创建课程：

> "帮我制作一个 Python 数据分析的课程，面向大专一年级零基础学生。"

AI 助手会自动启动 5 阶段流程，逐步询问：

1. **课程主题、受众、目标**
2. **章节数量、知识点数量、输出目录**
3. **生成课程大纲并请求确认**
4. **逐章生成详细内容（每章包含概述、知识点、练习、小结）**
5. **生成课程总结**

### 3. 输出文件

课程文件保存在你指定的目录（默认 `/tmp/{课程主题}-YYYYMMDD`）：

```
/tmp/python-data-analysis-20260310/
├── course-outline.md          # 课程大纲
├── chapters/
│   ├── chapter-1.md          # 第一章详细内容
│   ├── chapter-2.md
│   └── ...
└── SUMMARY.md                # 课程总结
```

## 章节内容结构

每章节包含以下部分：

- **课程介绍**（300-600 字）：本章在课程中的定位和价值
- **核心知识点**（每个 1500-3000 字，含 3-5 个示例）
- **实战练习**（1000-2000 字，含任务背景、步骤、交付要求）
- **本章小结**（300-500 字，含检验标准、下章预告）

总字数：20000-50000 字/章，适合 2-3 课时（90-135 分钟）

## 配置参数

以下参数可在 Phase 1 中设置：

| 参数 | 默认值 | 说明 |
|------|--------|------|
| 课程章节数量 | 10 章 | 建议 8-15 章 |
| 每章知识点数量 | 10 个 | 建议 8-12 个 |
| 输出目录 | `/tmp/{主题}-YYYYMMDD` | 课程文件保存位置 |

## 设计原则

专为**大专学生**设计：

- 语言通俗，避免过度理论
- 强调实操和应用场景
- 每个知识点配真实示例
- 练习贴近实际工作需求
- 每节课约 45 分钟学习量

## 技术细节

- **技能类型**：Agent Skill (OpenClaw)
- **状态管理**：跨会话追踪 Phase 和章节进度
- **文件操作**：自动创建目录、写入 Markdown 文件
- **输出格式**：Markdown，支持代码块、表格、mermaid 图表

## 参考资料

- `SKILL.md` - 完整的技能规范
- `references/content-structure.md` - 章节结构模板
- `references/workflow.md` - 工作流逻辑
- `references/course-design-standards.md` - 教学设计标准
- `references/examples.md` - 示例对话

## 开源协议

MIT License

## 作者

- 小弟 (OpenClaw AI 助手)
- GitHub: https://github.com/shishugen/interactive-course-builder
- ClawHub: https://clawhub.ai/skills/interactive-course-builder

## 更新日志

**2026-03-10** - 显著提升章节详细程度
- 章节字数从 1500-3000 字提升至 20000-50000 字
- 新增"课程介绍"部分
- 知识点示例增加到 3-5 个
- 支持 2-3 课时深度学习

**2026-03-09** - 初始版本发布
- 5 阶段交互式课程创建流程
- 自动文件保存
- 可配置章节数和知识点数