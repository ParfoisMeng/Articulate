# Articulate · 精准表达

用自己的话描述一件事，Articulate 会帮你找到对应的专业说法，顺带解释它在这里是什么意思。也可以请它把口头需求整理成能直接发给同事的话。

> **你问**　需求改了一句，怎么知道哪些测试用例也得改？  
> **Codex**　这叫**变更影响分析**。先找出关联用例，再看哪些用例的操作步骤或预期结果会跟着变。

## 让 Codex 帮你配置

复制下面这段发给 Codex。第一句安装技能，第二句让它在日常对话中主动提示。只想按需使用，复制第一句就行。

```text
请帮我安装这个个人技能 https://github.com/ParfoisMeng/Articulate/tree/main/skills/articulate
请保留现有配置，在全局 AGENTS.md 中补充一条偏好：当我的描述有贴切的专业说法时，主动使用 articulate，用一句白话解释它和当前问题的关系，然后继续原任务。
```

[查看技能原文](skills/articulate/SKILL.md) · [MIT 许可证](LICENSE)
