# Skill 使用说明

这份说明对应视频 [BV1vfyczoE7U](https://www.bilibili.com/video/BV1vfyczoE7U/) 里推荐的两套 Skill：Matt Pocock 的 [mattpocock/skills](https://github.com/mattpocock/skills)，以及土豆姐 Lauren Tan 的 pstack（Cursor 插件源在 [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack)）。

视频里的中文叫法和实际技能名不完全一样。调用时用下表里的技能名。

多数技能带了禁止自动调用。你不点名，Agent 不会自己用，也不会因此占上下文。只说「帮我对齐一下需求」通常叫不起来，要写出技能名。

更新日期：2026-12-25（Asia/Shanghai）。

## 在 Windows 上安装 Matt 的 skill

最新的 `skills` 安装器要求 Node.js `>= 22.20.0`。本机如果还在用 Node 18，先用 nvm 另装 Node 22，再安装技能。装完后可以切回原来的 Node 版本，Cursor 读的是技能文件，不依赖安装时用的 Node。

在 PowerShell 里按顺序执行：

```powershell
nvm list
nvm install 22.24.0
nvm use 22.24.0
node -v
```

`node -v` 应显示 `v22.24.0` 或更高。`nvm use` 如果提示没有权限，用管理员身份重新打开 PowerShell 再执行。

如果直接运行 `npm` 或 `npx` 时，PowerShell 提示无法加载 `npm.ps1`，改用：

```powershell
npm.cmd -v
npx.cmd --version
```

然后安装 Matt 的正式技能。下面这条会装到当前用户目录 `~\.agents\skills`，Cursor 可以全局读取：

```powershell
npx.cmd --yes skills@latest add mattpocock/skills -g -a cursor --copy -y --skill ask-matt code-review codebase-design diagnosing-bugs domain-modeling grill-with-docs implement implement-spec improve-codebase-architecture pr prototype research retro setup-matt-pocock-skills tdd to-spec to-tickets triage wayfinder wizard grill-me grilling handoff teach to-questionnaire wait-what writing-for-agents
```

装完后核对：

```powershell
npx.cmd --yes skills@latest ls -g -a cursor
```

列表里应能看到 `grill-me`、`grill-with-docs`、`to-spec`、`to-tickets`、`tdd`、`handoff`、`retro`、`improve-codebase-architecture`。然后完全退出并重新打开 Cursor，在 Agent 对话里输入 `/grill-me`。

如果其他项目还要 Node 18：

```powershell
nvm use 18.20.8
```

这次安装的是 Matt 仓库里的正式技能，不含仍在打磨的技能，也不含杂项技能。两套 `tdd` 同时存在时，调用前先确认列表里选中的是 Matt 的还是 pstack 的。

## 怎么调用

先确认技能装在哪个工具里。同一个技能，在 Cursor 和 Codex 里的写法不同。

| 你在用的工具 | 手动调用 | 怎么确认已经装上 |
| --- | --- | --- |
| Cursor / Grok Build 的 Agent 对话 | 输入 `/`，选技能名，再写任务。例如 `/grill-me 我想做一个离家提醒` | 侧边栏 Customize → Skills |
| Codex CLI 或 IDE | 输入 `$技能名`，或先输入 `$` 再选。插件技能有时要写成 `$插件名:技能名`。`/skills` 只用来浏览和开关技能 | 运行 `/skills` |
| Claude Code | 输入 `/技能名`。pstack 在 Claude Code 里要加前缀，例如 `/pstack:reframe` | 运行 `/plugin`，或看技能列表 |

在 Cursor 里，`/` 选中的技能默认只作用于这一条消息。若要整段对话都按某个技能做，选中后按 Alt+Enter（Windows）或 Option+Enter（Mac），它会变成 Custom Mode。

技能没出现在列表里时，先看安装位置。Cursor 会读取项目里的 `.cursor/skills/`、`.agents/skills/`，以及本机的 `~/.cursor/skills/`、`~/.agents/skills/`。Cloud Agent 默认读不到你电脑上的个人技能，除非打开了 Sync Skills for Cloud Agents。

## 第一次先跑设置

每个要用 Matt 工程技能的仓库，先跑一次：

```text
/setup-matt-pocock-skills
```

它会问 issue 记在 GitHub、本地文件还是别处，以及规格和术语表放哪里。没跑过的话，`/to-spec` 和 `/to-tickets` 会停下来让你先设置。

pstack 先跑一次：

```text
/setup-pstack
```

它用来选各角色用哪个模型、推理预算多大。之后不确定该用哪个技能时，问：

```text
/poteto-help 我现在该用哪个技能？
```

## 视频里的技能怎么叫

### 开工前：对齐需求

| 视频里的叫法 | 实际技能名 | 什么时候用 | 调用示例 |
| --- | --- | --- | --- |
| In Your Own Words | `in-your-own-words` | 你刚说完想法，想先听 Agent 用自己的话复述目标、问题和做法 | `/in-your-own-words` 后面跟上你的想法 |
| Grill Me | `grill-me` | 想法还模糊，需要被追问到能动手。不依赖代码仓库 | `/grill-me 我想做一个离家提醒 App` |
| Grill with docs | `grill-with-docs` | 已经有代码库，拷问的同时还要沉淀术语和决策记录 | `/grill-with-docs 给这个仓库加导出功能` |
| Reframe | `reframe` | 说不清自己要做什么，需要先学会这个领域的词，再用这些词重写需求 | `/reframe` 后面贴上你的描述 |
| Sharpen | `sharpen` | 提示词要更深，不要更大。它只改写提示词，不直接开工 | `/sharpen` 后面贴上准备发给 Agent 的任务 |

`grill-me` 只负责启动拷问，真正的追问规则在 `grilling` 里。你手动输入 `/grill-me` 即可。有代码库时用 `/grill-with-docs`。

推荐顺序：

1. `/in-your-own-words`，看它有没有理解错。
2. 理解错了就纠正；还说不清，就 `/reframe`。
3. 方案还没定，就 `/grill-me` 或 `/grill-with-docs`。
4. 准备把任务交给 Agent 前，用 `/sharpen` 改写提示词。

### 对齐之后：写成规格和任务

| 视频里的叫法 | 实际技能名 | 什么时候用 | 调用示例 |
| --- | --- | --- | --- |
| 2Spec | `to-spec` | 对话里已经谈妥，要把背景、用户故事、边界和验收标准收成一份规格。它不再采访你 | `/to-spec` |
| 2Tickets | `to-tickets` | 规格或计划已经有了，要拆成可单独完成的任务，并标出谁依赖谁 | `/to-tickets` |

先 `/to-spec`，确认规格后再 `/to-tickets`。拆出来的任务会先给你看，你同意后才写入 GitHub Issues 或本地文件。

### 动手时：先能验证

| 视频里的叫法 | 实际技能名 | 什么时候用 | 调用示例 |
| --- | --- | --- | --- |
| Create Verification | `create-verification-skill` | 这个项目还没有一套可重复的办法，证明页面、命令或接口真的能用 | `/create-verification-skill` |
| TDD（Matt） | `tdd` | 要先写会失败的测试，再写实现。测的是外部行为 | `/tdd 实现导出功能` |
| TDD（pstack） | `tdd` | 修 bug，而且能很快写出一个本地失败测试 | `/tdd` 后面写清要修的 bug |

两套仓库都有名叫 `tdd` 的技能，侧重点不同。Matt 的 `tdd` 覆盖做功能和修 bug；pstack 的 `tdd` 偏修 bug。如果两个都装了，调用时看列表里实际出现的是哪一个，必要时写明「用 Matt 的 tdd」或「用 pstack 的 tdd」。

`create-verification-skill` 会在项目里生成一个验证技能，例如 `.cursor/skills/verify-<应用名>/`。以后验证这个应用，就调用生成出来的那个技能。功能变了、验证步骤对不上时，用 `/maintain-verification-skill`。

### 交接、复盘、收紧约束

| 视频里的叫法 | 实际技能名 | 什么时候用 | 调用示例 |
| --- | --- | --- | --- |
| Handoff | `handoff` | 这段对话要交给新的 Agent 接着做。已有规格或 issue 只给路径，不整段重贴 | `/handoff 下一轮继续做导出功能` |
| Bro | `bro` | 上一条回复术语太多，要改成大白话 | `/bro` |
| Retro | `retro` | 一轮做完后，看环境哪里拖慢了 Agent：找文件、缺检查、说明太长 | `/retro` |
| Correct | `correct` | 同一类错误反复出现，要把错误变成架构、类型、检查或测试，最后才写文档 | `/correct` |
| No Pros | `no-prose` | 给 Agent 看的说明越堆越多，要删掉能被代码、类型、检查或测试代替的文字 | `/no-prose` |
| Improve Codebase Architecture | `improve-codebase-architecture` | 代码难改、难懂、难测，要先出一份带图的架构报告，再挑一项深入讨论 | `/improve-codebase-architecture` |

`handoff` 会把交接文档写到系统临时目录，Windows 上是 `%TEMP%`，不会写进当前仓库。

`retro`、`correct`、`no-prose` 都会改仓库里的约定或检查。看完它的建议再让它动手。

## 一条常用路线

一个新功能可以按这个顺序叫：

```text
/in-your-own-words 我想做……
/grill-with-docs
/to-spec
/to-tickets
/create-verification-skill
/tdd 按第一张 ticket 实现
/retro
```

中间某一步已经清楚，就跳过它。不确定下一步叫哪个时，用 `/poteto-help`，或 Matt 仓库里的 `/ask-matt`。

## 叫不起来时先看这几处

- 列表里没有这个名字：技能没装到当前工具，或装在了另一个工具里。Cursor 装过，不代表 Codex 里也有。
- 你说了中文名，Agent 却当普通聊天：改用上表的技能名，并加上 `/` 或 `$`。
- Codex 里输入 `/grill-me` 提示无法识别：改成 `$grill-me`。
- `/to-spec` 或 `/to-tickets` 让你先设置：先跑 `/setup-matt-pocock-skills`。
- 两个 `tdd` 同时出现：看清来源后再选。
- 当前是 Cloud Agent，列表里没有你本机装的技能：到 Settings → Agents 打开 Sync Skills for Cloud Agents，或把技能放进项目的 `.cursor/skills/`。
- `npx skills@latest` 报 `styleText` 或 `EBADENGINE`：当前 Node 低于 22.20。先 `nvm use` 到 Node 22，再重新安装。
- PowerShell 提示无法加载 `npm.ps1` 或 `npx.ps1`：改用 `npm.cmd` 和 `npx.cmd`。
- 刚装完 Cursor 里看不到技能：完全退出 Cursor 再打开。
