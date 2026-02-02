# Daily Journal Skill

A Claude Code skill for creating structured daily journal entries with guided interactive prompts and AI-powered content generation.

## Features

- **Interactive Question Flow**: Step-by-step guided prompts for focused responses
- **Automatic Content Generation**: Scans your Obsidian vault for today's notes and generates AI-powered work summaries
- **Customizable Metadata**: Add weather, mood, location, tags, and more
- **Flexible Question Selection**: Choose which questions to answer each time
- **Structured Content Rewriting**: Optional post-processing to improve content organization and clarity
- **Obsidian Integration**: Seamlessly works with Obsidian vault structure

## Installation

1. Copy this directory to your Claude Code skills folder:
   - Windows: `C:\Users\<YourUsername>\.config\claude\skills\daily-journal\`
   - macOS/Linux: `~/.config/claude/skills/daily-journal/`

2. The skill will be automatically loaded by Claude Code

## Usage

Simply ask Claude to create a daily journal:

```
写今天的日报
```

Or specify a custom location:

```
写今天的日报，保存到 C:\journals\daily.md
```

## Workflow

1. **Date and Location**: Determines today's date and target file location
2. **Vault Scanning**: Automatically scans Obsidian vault for today's modified notes
3. **AI Content Generation**: Analyzes your notes and generates work content summary
4. **Metadata Configuration**: Asks about basic information (weather, mood, etc.)
5. **Question Selection**: Choose which sections to include in your journal
6. **Interactive Q&A**: Answer selected questions one by one
7. **Content Review**: Review and modify AI-generated work content if needed
8. **File Generation**: Creates structured markdown file
9. **Optional Restructuring**: Improve content organization with structured rewrite

## Configuration

### Default Settings

Edit `SKILL.md` to customize:

- **Obsidian Vault Path**: `D:\Obsidian note\笔记库\`
- **Save Location**: `D:\Obsidian note\笔记库\工作总结\日报\`
- **File Format**: One file per day (YYYY-MM-DD.md)
- **Questions**: See `references/questions.md`

### Question Management

Default questions are defined in `references/questions.md`:

- 工作内容 (Work Content)
- 问题与解决 (Problems and Solutions)
- 学习收获 (Learning and Insights)
- 明日计划 (Tomorrow's Plans)

You can customize questions by editing this file or selecting different questions during each session.

### Structured Rewrite

The optional structured rewrite feature (Step 8) improves content organization:

- Categorizes work content by type (development, testing, deployment, etc.)
- Numbers problems with clear problem-solution format
- Organizes learning insights with hierarchical structure
- Creates categorized task lists for plans

See `references/structured-rewrite-guide.md` for detailed transformation rules and examples.

## File Structure

```
daily-journal/
├── SKILL.md                           # Main skill definition and workflow
├── README.md                          # This file
└── references/
    ├── questions.md                   # Default question list
    └── structured-rewrite-guide.md    # Content restructuring guidelines
```

## Example Output

```markdown
# 日报 - 2026-01-23

**日期:** 2026-01-23 星期四

---

## 工作内容

### 开发任务
- **用户认证模块**: 完成登录和注册功能开发
- **API 集成**: 对接第三方支付接口

### 部署准备
- **环境配置**: 完成生产环境 Redis 配置
- **冒烟测试**: 已跑通基本功能测试

## 问题与解决

### 1. 依赖包版本冲突
- **问题描述**: 升级框架后出现依赖包版本冲突
- **解决方案**: 使用 npm 的 overrides 特性锁定依赖版本
- **经验总结**: 重大升级前应先在测试环境验证依赖兼容性

## 学习收获

### 对 CI/CD 流程的理解
- **自动化价值**: 减少人工操作，提高部署效率
- **关键实践**:
  - 完善的单元测试覆盖
  - 渐进式灰度发布策略
- **核心启示**: 工具只是手段，流程规范更重要

## 明日计划

### 部署上线
- [ ] 完成生产环境部署（高优先级）

### 需求评审
- [ ] 参加新版本需求评审会

---

*Created with daily-journal skill*
```

## Tips

- Keep responses focused when answering questions one at a time
- Use structured rewrite for professional work reports
- The AI-generated work content provides a great starting point that you can refine
- Customize questions to fit your journaling style
- Regular daily journaling helps track progress and identify patterns

## Requirements

- Claude Code CLI
- (Optional) Obsidian vault for automatic content scanning

## Contributing

Feel free to customize this skill for your own needs. Contributions and suggestions are welcome!

## License

MIT License

## Author

Created for personal productivity and daily reflection.
