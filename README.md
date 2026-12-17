# Articulate · 精准表达

你用日常语言描述工作，Articulate 帮你找到贴切的专业概念，用一句白话解释它在这里有什么用。也可以请它复述目标，或把零散想法改成可直接转发的需求。

> **你说**　需求改了一句，我想知道哪些测试用例也要改。  
> **回答示例**　这是**变更影响分析**。先找出关联用例，再判断哪些用例的步骤或预期结果会受这次改动影响。

## 在 Codex 中使用

[下载 ZIP](https://github.com/ParfoisMeng/Articulate/archive/refs/heads/main.zip) 并解压。打开 `skills` 目录，复制整个 `articulate` 文件夹。按使用范围选择一个位置。

- 个人使用，放到用户主目录下的 `.agents/skills/`。Windows 下最终路径为 `%USERPROFILE%\.agents\skills\articulate\SKILL.md`，macOS 和 Linux 下为 `~/.agents/skills/articulate/SKILL.md`。
- 团队项目，放到项目根目录下的 `.agents/skills/`，将 `.agents/skills/articulate/` 提交到该项目即可共享。

打开 Codex 的新对话。若技能未出现，重启 Codex。可在支持技能选择的界面选中 articulate，或在 Codex CLI 中输入下面这句。

```text
$articulate 把这句话改成可以直接发给同事的需求：把几个项目的进度放一起，开会时能看到哪里卡住了。
```

## 可选设置 · 日常对话也主动提示

技能可以按需调用。如果希望日常交流中也主动点出概念，把下面这段追加到个人 `~/.codex/AGENTS.md` 或项目根目录的 `AGENTS.md`，保留原有内容。重新打开会话后试用。

```markdown
## 主动术语校准与概念映射

- 用户描述的做法有准确对应的专业概念时，若有助于判断、沟通或检索，主动点明名称。原话准确就沿用。
- 默认用一句白话把含义和当前用途融入正文。会打断阅读时随文轻注，复杂且可跳读的背景才放在文末。
- 需要做概念映射、辨析易混术语、复述意图或专业化改写时，使用 `articulate`。日常校准随任务完成，尊重用户指定的输出格式。
```

这个技能只包含文本指令和界面描述，无需脚本、Hook 或额外服务。

[Codex 技能说明](https://learn.chatgpt.com/docs/build-skills) · [AGENTS.md 使用说明](https://learn.chatgpt.com/docs/agent-configuration/agents-md) · [MIT 许可证](LICENSE)
