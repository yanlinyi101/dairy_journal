---
name: daily-journal
description: Create and update daily journal entries with guided interactive prompts. Automatically scans Obsidian vault for today's notes and generates AI-powered work content summaries. Use when the user wants to write a daily journal, work report, or daily reflection. Supports customizable questions, dynamic question selection, AI-generated content review, and structured markdown output. Perfect for daily work logs, personal journals, and reflective writing.
---

# Daily Journal

Create structured daily journal entries through an interactive, step-by-step process.

## Overview

This skill helps users create daily journal entries by:
1. Setting up basic metadata (date, location, etc.)
2. **Automatically scanning and analyzing today's changed files across the Obsidian vault** to generate work content
3. Allowing users to select which questions to answer
4. Asking questions one at a time for focused responses
5. **Presenting AI-generated work content for user review and modification**
6. Generating a well-formatted markdown file
7. Optionally restructuring the content for better clarity and logic

## Configuration

### Default Settings

- **Obsidian Vault Path:** `D:\Obsidian note\笔记库\`
- **Save Location:** `D:\Obsidian note\笔记库\工作总结\日报\`
- **File Format:** One file per day (e.g., `2026-01-15.md`)
- **Questions:** See [references/questions.md](references/questions.md) for the default question list
- **Auto-scan enabled:** Yes (scans vault for today's notes before generating work content)

### Customization

Users can customize:
- Save location (via command line argument or prompt)
- Which questions to answer (selected interactively)
- Additional metadata fields (weather, mood, tags, etc.)

## Workflow

### Step 1: Determine Date and Location

Determine the target date and save location:

1. Use today's date by default (format: YYYY-MM-DD)
2. Use the default save location unless the user specifies otherwise
3. Generate the full file path: `{save_location}/{date}.md`

### Step 2: Check for Existing File

Read the target file if it exists:
- If the file exists, inform the user and ask whether to append or overwrite
- If appending, preserve existing content and add new content below

### Step 2.5: Scan Today's Vault Changes

**IMPORTANT**: This step should be executed automatically to provide AI-generated work content.

1. **Find today's modified/created files** across the entire Obsidian vault:
   ```bash
   # Use PowerShell on Windows to locate markdown files modified today
   # Obsidian vault location: D:\Obsidian note\笔记库\
   # Exclude the 日报 directory and .obsidian config directory
   # IMPORTANT: Use single quotes to prevent bash variable expansion of $_
   ```

2. **Read relevant files**:
   - Consider all files changed today under `D:\Obsidian note\笔记库\`
   - Prefer text-based files for reading (e.g., `.md`, `.txt`); skip binary files
   - Exclude files in `工作总结\日报\` directory (to avoid reading the target daily report)

3. **Store the content** for analysis in the next step

**Implementation notes:**
- On Windows, use PowerShell with single quotes to prevent bash variable expansion:
  ```bash
  powershell -Command '$OutputEncoding = [Console]::OutputEncoding = [System.Text.Encoding]::UTF8; Get-ChildItem -Path "D:\Obsidian note\笔记库" -Recurse -File -Filter "*.md" | Where-Object { $_.LastWriteTime.Date -eq (Get-Date).Date -and $_.FullName -notlike "*\.obsidian\*" -and $_.FullName -notlike "*工作总结\日报*" } | Select-Object FullName, LastWriteTime'
  ```
- **CRITICAL**: Use single quotes around the entire PowerShell command to prevent bash from interpreting `$_` variable
- The command filters to only `.md` files, excludes `.obsidian` config directory and `工作总结\日报` directory
- UTF-8 encoding ensures Chinese paths display correctly
- If no files found, skip to AI-generated summary indicating "no notes detected today"

### Step 2.6: AI Analysis of Today's Work

Analyze the collected Obsidian notes and generate a comprehensive "工作内容" section:

1. **Analyze the content** from all today's changed text files:
   - Identify main tasks and projects mentioned
   - Extract key achievements and progress
   - Categorize work into logical groups (e.g., 需求评审, 开发任务, 技术研究, etc.)
   - Note any specific tools, technologies, or methods used

2. **Generate structured work content**:
   - Create subsections based on work categories
   - Use bullet points with bold labels for clarity
   - Include specific details from the notes
   - Maintain professional tone consistent with previous daily reports

3. **Store the AI-generated content** for user review and modification in Step 5

**Output format example:**
```markdown
## 工作内容

### 技术研究
- **进销存数据分析**: 基于笔记内容的具体描述

### 开发任务
- **AI 剪辑功能**: 基于笔记内容的具体描述

### 工具配置
- **MCP 服务器配置**: 基于笔记内容的具体描述
```

**Note**: If no relevant notes were found in Step 2.5, generate a placeholder message: "今日暂未检测到工作笔记，请手动输入工作内容"

### Step 3: Configure Basic Metadata

Ask the user about basic metadata fields:

```
Use AskUserQuestion to ask:
- Question: "需要添加哪些基础信息?"
- Header: "基础信息"
- Options: 天气, 心情, 地点, 标签
- multiSelect: true
```

Collect responses for each selected metadata field through follow-up questions.

### Step 4: Select Questions to Answer

Present the available questions from references/questions.md:

```
Use AskUserQuestion to ask:
- Question: "你想回答哪些问题?"
- Header: "选择问题"
- Options: [List questions from references/questions.md]
- multiSelect: true
```

### Step 5: Ask Questions One by One

For each selected question:

**Special handling for "工作内容" section:**

1. **If the question is about work content (工作内容)**:
   - Display the AI-generated work content from Step 2.6
   - Ask the user if they want to add or modify the content:
     ```
     Use AskUserQuestion to ask:
     - Question: "以下是基于你今日 Obsidian 笔记生成的工作内容，是否需要补充或修改？"
     - Header: "工作内容确认"
     - Options:
       - "直接使用"（description: "使用 AI 生成的内容，无需修改"）
       - "需要补充"（description: "在生成的内容基础上添加更多信息"）
       - "需要修改"（description: "修改或重写部分内容"）
     - multiSelect: false
     ```
   - If user selects "直接使用", use the AI-generated content as-is
   - If user selects "需要补充" or "需要修改", ask a follow-up question for their input:
     ```
     - Question: "请输入需要补充或修改的内容"
     - Header: "内容补充"
     - Options: [Skip options for free-form text input]
     - multiSelect: false
     ```
   - Merge the user's input with the AI-generated content appropriately

**For other questions:**

1. Ask the question using AskUserQuestion:
   ```
   - Question: [The question prompt from questions.md]
   - Header: [Short label, e.g., "问题与解决"]
   - Options: [Provide 2-3 example prompts if helpful, or skip options for free-form text]
   - multiSelect: false
   ```

2. Wait for the user's response
3. Move to the next question

**Important:** Ask only ONE question at a time. Do not batch multiple questions together.

### Step 6: Generate Markdown File

After collecting all responses, generate the markdown file with this structure:

```markdown
# 日报 - {YYYY-MM-DD}

**日期:** {YYYY-MM-DD} {星期X}
[Additional metadata fields if configured]

---

## {Section 1 Title}

{User's response to question 1}

## {Section 2 Title}

{User's response to question 2}

...

---

*Created with daily-journal skill*
```

### Step 7: Save and Confirm

1. Write the generated content to the target file
2. Confirm success with the user: "日报已保存到 {file_path}"
3. Proceed to Step 8 for optional restructuring

### Step 8: Structured Rewrite (Optional)

After saving the initial journal entry, offer to restructure the content for better clarity:

1. **Ask the user** if they want to restructure the content:
   ```
   Use AskUserQuestion to ask:
   - Question: "是否需要对日报内容进行结构化改写，使其更有逻辑？"
   - Header: "结构化改写"
   - Options:
     - "是，进行结构化改写"（description: "添加层级结构、分类和要点，使内容更清晰"）
     - "不需要"（description: "保持当前格式"）
   - multiSelect: false
   ```

2. **If user chooses to restructure**, apply the following improvements:

   See [references/structured-rewrite-guide.md](references/structured-rewrite-guide.md) for detailed guidelines and examples.

   **For 工作内容 section:**
   - Add subsections to categorize different types of work (e.g., 需求评审, 开发任务, 部署准备, 测试工作)
   - Use bullet points with bold labels for key information
   - Add progress indicators where applicable
   - Use hierarchical structure for complex tasks

   **For 问题与解决 section:**
   - Number each problem (1, 2, 3...)
   - Structure each problem with:
     - **问题描述**: Clear description of the issue
     - **解决方案**: How it was resolved
     - **经验总结**: (optional but recommended) Lessons learned or insights for future reference

   **For 学习收获 section:**
   - Add a thematic title if the content has a clear theme (e.g., "对 AI 能力边界的认识")
   - Break down into hierarchical structure:
     - Main points as subsections (e.g., 技术能力, 实践局限, 核心启示)
     - Sub-points as bullet lists
     - Use bold text to highlight key concepts or terms
     - Expand abbreviations where helpful (e.g., HITL → Human-in-the-Loop)

   **For 明日计划 section:**
   - Categorize tasks by type or priority (e.g., 部署上线, 问题修复, 需求评审)
   - Use checkboxes `- [ ]` for actionable items
   - Add priority markers where needed (高优先级, 中优先级)
   - Be specific about task details when possible

3. **Apply the restructuring** using the Edit tool to update the file

4. **Confirm completion**: Inform the user that the restructured version has been saved

**Example transformations:**

Before:
```
## 工作内容
完成了A任务和B任务，还做了C准备工作
```

After:
```
## 工作内容

### 开发任务
- **A任务**: 完成情况描述

### 部署准备
- **B任务**: 完成情况描述
- **C准备工作**: 进度说明
```

## Example Usage

### Basic Usage with Auto-Generated Work Content

User: "写今天的日报"

1. Claude determines today's date (2026-01-23)
2. Scans Obsidian vault for today's modified/created notes
3. Analyzes the notes and generates work content summary
4. Asks about basic metadata
5. Presents question selection from references/questions.md
6. For "工作内容" question:
   - Displays the AI-generated work content
   - Asks if user wants to use directly, supplement, or modify
   - If supplement/modify is selected, collects user input
7. Asks other selected questions one by one
8. Generates and saves the markdown file
9. Asks if the user wants to restructure the content
10. If yes, applies structured formatting improvements

### Custom Location

User: "写今天的日报，保存到 C:\journals\daily.md"

Follow the same workflow but use the specified path.

### With Structured Rewrite

User: "写今天的日报"

After collecting all responses and saving the initial file, the skill will:
1. Ask: "是否需要对日报内容进行结构化改写，使其更有逻辑？"
2. If user confirms, restructure the content with:
   - Hierarchical subsections for work content
   - Numbered problems with structured problem-solution format
   - Thematic organization for learning insights
   - Categorized task lists for plans
3. Save the restructured version

## Tips

- Keep questions focused and one at a time for better responses
- Use the AskUserQuestion tool for structured input
- Provide clear section headers in the generated markdown
- Offer to add more content after the initial journal entry is created
- If the user seems rushed, offer a "quick mode" with fewer questions
- **Structured rewrite is recommended** for work reports and professional journals where clarity and organization matter
- The restructuring process should preserve all original content while improving its presentation
- When restructuring, identify natural groupings and themes in the user's responses

### Tips for Obsidian Notes Analysis

- **Read all today's modified files across the vault** to get comprehensive work context
- **Exclude the daily report directory** to avoid circular reference
- **Look for patterns** in note titles and content to categorize work types
- **Extract specific details** like tool names, version numbers, task progress indicators
- **Maintain consistency** with the user's previous daily report style
- If today's notes are sparse, inform the user and allow manual input
- **Cross-reference with yesterday's "明日计划"** to identify completed tasks
- When generating work content, prioritize completed tasks over in-progress items

## Question Management

Default questions are defined in [references/questions.md](references/questions.md). Users can:
- Use all default questions
- Select a subset of questions each time
- Request custom questions during the session

To add new questions, edit references/questions.md or ask the user to provide them during the session.
