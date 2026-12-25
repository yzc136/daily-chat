# 日常聊天归档

把需要留下的日常聊天，按日期写成 Markdown，放进本仓库。日期一律用 **Asia/Shanghai**。

## 目录

```
.
├── index.md                 # 按日期倒序的总索引
├── chats/
│   ├── README.md
│   └── YYYY/MM/YYYY-MM-DD.md
├── templates/day.md         # 单日记录模板
├── AGENTS.md                # 给 AI 的写入约定
└── README.md
```

示例路径：`chats/2026/12/2026-12-21.md`。

## 怎么归档

1. 用上海时区确定当天日期。
2. 若 `chats/YYYY/MM/YYYY-MM-DD.md` 不存在，按 `templates/day.md` 新建。
3. 同一天的后续对话追加到同一文件，不要另开一天。
4. 更新当天摘要，并改 `index.md`：新日期插到表格最上方；已有日期只改摘要和更新时间。

还没有任何记录时，`index.md` 保持空表即可。`chats/YYYY/` 目录在第一次写入对应日期时再创建。

## 本地使用

```bash
git clone https://github.com/yzc136/daily-chat.git
cd daily-chat
```

本仓库只有 Markdown 和约定文件，不需要安装依赖。

## 隐私

仓库当前为公开。不要写入密码、token、密钥、完整证件号、未脱敏的私人联系方式，或其他不适合公开的内容。密钥类文件已列入 `.gitignore`。

## 其他说明

- [OpenClaw 安装与 Slack 接入](docs/Slack接入OpenClaw.md)
- [Grok Bot 工作室助手说明](docs/Grok%20Bot工作室助手说明.md)
- [Skill 使用说明](docs/Skill使用说明.md)：Matt / pstack 的安装与调用手册
