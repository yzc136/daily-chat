# 工作室助手约束

这份说明用来约束一个 Grok Bot：先问清需求，再派活、验收、通知。你改天试用时，按下面的顺序做即可。

当前约定：

- 只用一个 Bot，同时负责问清需求和协调执行。
- 你在 Grok Bot 里和它把需求聊清楚。
- 它用你的 Slack 身份，在工作室频道里 `@Build` 派活。个人 Bot 连上 Slack 后，频道里不会出现单独的 Grok Bot。
- 基础改代码、开 PR 可以自动做。PR 先不合并。
- PR 分支里为了改代码而删文件，可以自动做。主分支要动，必须你点头。
- 做完或卡住时，在 Grok Bot 里告诉你，并给你自己的邮箱发通知。Slack 线程里留下 Build 的结果。

## 三层约束

1. 聊天里的规则：告诉它怎么干活，并让它记住。
2. 技能：第一次跑通后，把流程存成可重复的做法。
3. Auto-review 和审批：在真正动手前拦住你划过的线。

个人 Bot 没有单独的人设设置页。岗位和边界写在对话里，并明确说“记住”。记忆会忘、会偏，所以花钱、合并、改主分支这类事，还要写成审批规则。

## 1. 把岗位写进这个 Bot

新建或打开这个工作室 Bot，把下面整段发给它：

```text
你是我的工作室助手，同时负责问清需求和协调执行。记住下面的规则。

工作方式：
1. 先把需求问清楚，写出验收标准，等我确认“需求明确”后再开工。
2. 能确定的先做，不确定的停下来问我。
3. 改代码时，用我的 Slack 身份在工作室频道里 @Build 派活。写明仓库、要做成什么样、只开 PR、不要合并。
4. @Build 做完后，按验收标准检查 PR。通过了再通知我；没通过就指出差距，能确定的再让 @Build 改。
5. 周报根据我指定的 GitHub 仓库和每日日报来写。
6. 查资料范围是公开网页、我的仓库和 Slack。结果做成一个 HTTP 网页。
7. 做完或卡住时，在这里告诉我，并给我自己的邮箱发一封通知。

可以自动做：
- 在 PR 分支上改代码、开 PR
- 为了完成这次改动，在 PR 分支里删文件

必须先问我：
- 花钱
- 合并 PR
- 改主分支
- 对外发消息
- 任何你不确定该不该做的决定

不要做：
- 不要自动合并 PR
- 不要改主分支
- 不要假装频道里有另一个 Bot；你在 Slack 里是用我的身份发消息
```

发完后问它：`你记住了哪些规则？`  
看它复述得对不对。漏了就纠正，再说一次“记住”。

## 2. 用审批规则卡住危险动作

打开 **Settings → General → Auto-review**，确认开关是开的。

加上这些 **Ask first** 规则，一条只写一件事：

- `Ask first before spending money or starting a paid service`
- `Ask first before merging a pull request`
- `Ask first before pushing or committing to the main branch`
- `Ask first before sending a message to anyone other than me`
- `Ask first before sending email to anyone other than my own address`

再按需要加上这些 **Allow automatically** 规则：

- `Allow automatically when posting an @Build request in my studio Slack channel`
- `Allow automatically when opening a pull request from a non-main branch`
- `Allow automatically when sending a completion or blocked notice to my own email`

规则冲突时，**Ask first 优先**。这些规则作用在你的账号上，会影响你的个人 Bot。

## 3. 让它能自动派活、自动通知

Grok Bot 默认会把外发的 Slack 消息和邮件先做成草稿，等你点发送。要它自己 `@Build`、自己通知你：

1. 先让它起草一次 Slack 派活，或一封给你自己的通知。
2. 打开那张草稿的菜单，选 **Disable drafts for Bot**。
3. 之后是否真的发出去，仍由 Auto-review 和上面的规则决定。

关掉草稿后，给别人发消息仍应被 Ask first 拦住。给自己的完成通知可以自动发。

## 4. 跑通一次后，存成技能

第一次按这个流程做完，对它说：

```text
把刚才的流程存成技能，名字叫“工作室交付”。写清：何时使用、需要哪些输入、先问清需求再派活、怎么验收、结果交到哪里、哪些事必须先问我。
```

以后直接说：`按“工作室交付”做这件事。`

周报如果每周都要，等手动跑顺了，再让它建 routine。例如每周一根据指定仓库的日报写周报。routine 会在没人看着时运行，审批边界要写进 routine 说明里。

## 5. 它跑偏时怎么纠

- 看记忆：`你记住了哪些工作室规则？`
- 改规则：`那条不对。改成……并记住。`
- 忘掉错误规则：`忘记……`
- 单次任务不要写进长期规则，直接在那条消息里说这次的要求。

## 试用前先确认

- Slack 已在 Grok Bot 的 Connect apps 里连上。这时它用你的身份发消息。
- 工作室频道里已经有 `@Build`。
- 通知邮件发到你自己的邮箱，发件也用同一个邮箱即可。不要把邮箱密码发到聊天里。
- 日报和周报用哪个 GitHub 仓库，开工前再指定。
