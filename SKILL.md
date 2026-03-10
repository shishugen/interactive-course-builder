---
name: interactive-course-builder
description: "Interactive multi-chapter course creation for vocational college students (大专学生), with ~45 minute lessons and phased user confirmations. Use when user requests to design curriculum, create structured course materials, or generate educational content with step-by-step validation. Supports full course workflows: outline → chapter-by-chapter content → completion summary. Each chapter includes overview, key concepts, practice exercises, and summary."
---

# Interactive Course Builder

## Overview

This skill enables step-by-step creation of complete courses through a 5-phase workflow with mandatory user confirmations between phases. Designed for vocational college teaching scenarios with 45-minute lesson constraints. Generates course outlines, detailed chapter content, and final summaries.

## Workflow Decision Tree

```
Start
  ↓
Phase 1: Collect basic info (topic, audience, goals)
  ↓ User confirms all 3 inputs
Phase 2: Generate full course outline + chapters
  ↓ User confirms outline ("确认目录")
Phase 3: Generate Chapter 1 detailed content
  ↓ User confirms ("确认章节")
Phase 4: Loop → next chapter (Ch2, Ch3...)
  ↓ Last chapter confirmed
Phase 5: Course completion summary
```

**Critical rule:** Never proceed to next phase without explicit user confirmation. State must be tracked across turns.

## Phase Specifications

### Phase 1: Collect Basic Info
Ask all 6 questions in one message:

1. **课程主题：** 你想制作的课程具体方向是什么？（例如：Python 基础编程、Python 数据分析）
2. **目标受众：** 课程面向谁？专业和基础如何？（例如：大专计算机应用技术一年级零基础学生）
3. **核心目标：** 学完这门课，学生能解决什么具体问题？（例如：能够独立编写数据处理脚本）
4. **课程章节数量：** 希望这门课包含几章？(默认 10 章)
5. **每章知识点数量：** 每章希望包含几个核心知识点？(默认 10 个)
6. **输出目录：** 课程文件保存到哪个目录？(默认 `/tmp/` 下创建课程相关子目录，例如 `/tmp/java-course-20260309`)

用户可能只回答部分问题，需持续追问直至全部获得。

保存到 state:
```python
state['basic_info'] = {
    'topic': ...,
    'audience': ...,
    'goal': ...,
    'chapter_count': int(用户回答 or 10),
    'knowledge_point_count': int(用户回答 or 10),
    'output_dir': 用户回答 or f"/tmp/{topic}-{YYYYMMDD}"
}
```

Mark state: `[等待基础信息]`

### Phase 2: Generate & Confirm Outline
Input: basic_info 包含 topic, audience, goal, chapter_count, output_dir

Generate:
- Course title suggestion
- One-sentence course description
- Exactly `chapter_count` chapter titles, numbered sequentially (第一章, 第二章, ...)

**文件保存：**
生成内容后，必须同时执行：
1. 创建目录：`mkdir -p {output_dir}`
2. 保存大纲到文件：`{output_dir}/course-outline.md`
3. 文件内容包含：课程名称、简介、完整目录（可复制用户看到的完整消息）

Prompt: "以上是为你生成的课程目录大纲（共 N 章）。请确认是否符合你的预期？如果满意，请回复'确认目录'；如果需要调整（例如增加、删除或重命名某章），请告诉我具体需求。

**💾 已保存课程大纲到：** `{output_dir}/course-outline.md`"

Mark state: `[等待目录确认]`

### Phase 3: Generate & Confirm Chapter 1
Structure content per chapter (DETAILED - 1500-3000 words per chapter):

1. **本章概述** (200-300 字)
   - 本章在课程中的位置（入门/进阶/综合）
   - 本章要解决的具体问题
   - 学完后能达成的可验证目标
   - 建议课时（如 2 课时 = 90 分钟）

2. **核心知识点** (exactly `knowledge_point_count` 个，每个 150-300 字)
   - 每个知识点使用 `####` 标题
   - 包含：概念定义、原理说明、2-3 个具体示例（代码/案例/图示）
   - 包含"常见错误"或"注意事项"（可选）
   - 包含"实际应用场景"描述
   - 知识点之间逻辑递进

3. **实战练习/思考题**
   - 任务背景（真实场景）
   - 具体任务步骤（numbered list）
   - 交付要求（提交什么）
   - 预计耗时（15-20 分钟）
   - 提示与引导（关键步骤、常见陷阱）
   - 包含"参考答案结构"（隐藏，仅在用户要求时提供）

4. **本章小结**
   - 3-5 个核心要点，每个要点 1-2 句话 + 解释重要性
   - "检验标准"：学完本章后应该能做什么
   - "下章预告"：介绍下一章的核心内容

End with: "以上是本章的详细内容。如果对本章内容满意，请回复'确认章节'以解锁下一章；如果需要修改（例如补充案例、增加详细程度），请告诉我具体需求。

**💾 已保存章节到：** `{output_dir}/chapters/chapter-{chapter_num}.md`"

Mark state: `[等待章节确认-第X章]`

### Phase 4: Loop Remaining Chapters
On "确认章节":
- Advance to next chapter number
- Repeat Phase 3 structure (including file save)
- Update state to `[等待章节确认-第N章]`
- After last chapter, user confirmation triggers Phase 5

### Phase 5: Completion
- Congratulate user
- Provide overall review outline or next-step suggestions
- Remind user can return to modify any chapter

**文件保存：**
生成总结后，必须同时执行：
1. 保存课程总结到文件：`{output_dir}/SUMMARY.md`
2. 文件内容包含：课程名称、章节总数、总复习大纲、下一步建议

并在对话末尾显示：**💾 已保存课程总结到：** `{output_dir}/SUMMARY.md`

## Content Guidelines for Vocational College Students

- Keep language accessible (大专学生水平)
- Each lesson ~45 minutes of study time
- Prioritize practical skills and hands-on applications
- Use concrete examples from real-world vocational contexts
- Avoid overly theoretical digressions

### Detail Level Expectations

**章节详细程度：**
- 本章概述：200-300 字，清晰说明本章在课程中的位置、解决的问题、学完后的具体成果
- 核心知识点：每个知识点 150-300 字的详细说明，包含：
  - 概念定义与原理
  - 2-3 个具体示例（代码/案例/图示）
  - 常见误区提醒
  - 实际应用场景描述
- 实战练习：提供完整任务描述、步骤分解、提示，必要时附参考答案结构
- 本章小结：3-5 个要点，每个要点可包含简短解释（1-2 句）
- 总章节字数建议：1500-3000 字，确保能支撑 45 分钟教学

**质量要求：**
- ✅ 知识点解释要透彻，避免一笔带过
- ✅ 示例要真实可运行、可操作
- ✅ 练习要具体到能直接布置给学生
- ✅ 使用代码块、mermaid 图表、表格等多种形式
- ✅ 针对大专学生，案例要贴近他们的专业场景和未来工作岗位

## State Management

**Required:** Track current phase and chapter number persistently across turns.

Implementation options:
- Store state in conversation context (mention current phase each turn)
- Use external memory/notes (memory/*.md) to persist phase across restarts
- No built-in state machine - Codex must maintain state through reasoning

State format examples:
- `Phase: 1` (waiting basic info)
- `Phase: 2` (waiting outline confirmation)
- `Phase: 3` (Chapter 1 content - awaiting chapter confirm)
- `Phase: 4` (Chapter N content - awaiting chapter confirm, current_chapter: 2)
- `Phase: 5` (completed)

Required state fields:
```python
state = {
    'phase': 1|2|3|4|5,
    'basic_info': {
        'topic': str,
        'audience': str,
        'goal': str,
        'chapter_count': int,
        'knowledge_point_count': int,
        'output_dir': str  # 课程文件保存路径，如 /tmp/java-course-20260309
    },
    'chapter_current': None|1|2|...,
    'chapter_total': N,
    'course_outline': {title, description, chapters[]} or None
}
```

## Resources

### references/
Detailed reference materials (loaded on-demand):
- `workflow.md` - Complete 5-phase workflow with decision logic
- `content-structure.md` - Chapter content templates and examples
- `examples.md` - Sample dialogues and edge cases
- `student-considerations.md` - Teaching guidelines for vocational students

### scripts/
Optional utilities:
- `state-tracker.py` - Proposed state persistence helper (not required)

### assets/
Not needed for this skill.