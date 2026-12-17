# ParfoisMeng 的 Skills

这里放我自己在用、觉得值得留下来的 Codex 技能。每个技能都能单独安装。选一个，把对应的代码块发给 Codex 即可。第一句负责安装，第二句是可选的日常使用偏好。

## [精准表达 · articulate](skills/articulate/SKILL.md)

有时知道自己想做什么，却不知道专业上叫什么。Articulate 会顺手点出这个概念，用一句白话说明它和当前问题的关系。也可以让它把口头需求整理成能直接转发的话。

> **你问**　需求改了一句，怎么知道哪些测试用例也得改？  
> **Codex**　这叫**变更影响分析**。先找出关联用例，再看哪些用例的操作步骤或预期结果会跟着变。

```text
请帮我安装个人技能 https://github.com/ParfoisMeng/Articulate/tree/main/skills/articulate
请保留全局 AGENTS.md 的现有内容，补充一条偏好：当我的描述有贴切的专业说法时，主动使用 articulate，用一句白话解释它和当前问题的关系，然后继续原任务。
```

## [本机负载管理 · manage-local-load](skills/manage-local-load/SKILL.md)

多个 Codex 会话同时跑构建、测试或渲染时，LocalTask 会根据机器负载分配 CPU。通过它启动的任务如果都标记了同一类重负载（大内存、GPU 或磁盘 I/O），就会依次运行。

例如，两个会话同时做 GPU 渲染，第二个会等第一个释放 GPU 名额。普通查询照常进行。调度器控制同类任务的并发数，单个任务的显存、内存和读写带宽仍由各自的工具控制。

**适用环境**　Windows x64、PowerShell 7 和 64 位 .NET Framework 编译器。[安装脚本](skills/manage-local-load/scripts/Install-LocalTask.ps1) 在本机编译 [LocalTask 源码](skills/manage-local-load/scripts/LocalTask.cs)，将调度器放到 Codex 主目录的 `scripts` 下。

```text
请在 Windows 上安装个人技能 https://github.com/ParfoisMeng/Articulate/tree/main/skills/manage-local-load ，按技能说明用 PowerShell 7 安装 LocalTask，并运行一条轻量命令验证。
请保留全局 AGENTS.md 的现有内容，补充一条偏好：在 Windows 上启动本地重任务前，主动使用 manage-local-load。
```

[MIT 许可证](LICENSE)
