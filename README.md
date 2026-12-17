# 外文译中文 · Translate to Chinese

一个用于外文新译、译稿校订和译文审查的 Agent Skill。适用于从邮件、文章到报告和整本书的中文翻译任务。

## 安装

- **Codex** 将整个 `translate-to-chinese` 文件夹放到 `~/.agents/skills/`。
- **WorkBuddy** 打开「专家·技能·连接器 → 技能 → 添加技能 → 上传技能」，选择整个文件夹或包含该文件夹的 ZIP。[官方说明](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market#上传技能)
- **其他支持 Agent Skills 的应用** 按应用的说明导入整个文件夹，并保留 `SKILL.md` 和 `references/` 的相对位置。[Agent Skills 规范](https://agentskills.io/specification)

## 使用示例

- 用 `translate-to-chinese` 把这封邮件译成自然、礼貌的中文。
- 对照外文校订这份报告，保留表格和脚注，标出缺少原文的段落。
- 按本项目的书籍交付规范接续下一册，沿用已有批准记录。

翻译和校订规则在 [SKILL.md](SKILL.md)。书籍任务按需参考[书籍交付参考](references/book-delivery.md)。PDF 和 EPUB 的生成与核验需要应用提供相应的文件处理工具。
