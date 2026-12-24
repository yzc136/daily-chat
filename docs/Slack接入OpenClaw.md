# OpenClaw 安装与 Slack 接入

这份说明记录 2026-12-24 已经跑通的步骤：先在腾讯云 Ubuntu 服务器上安装 OpenClaw，再把 Slack 接进去，并在频道里用 `@OpenClaw` 得到回复。

当时的环境：

- 产品：腾讯云轻量应用服务器
- 系统：Ubuntu 24.04 LTS
- 登录用户：`ubuntu`
- 内存：2 GB
- OpenClaw：`2026.12.18`
- 默认模型：`tencent-tokenhub/hy4-flash`
- 接入方式：Slack Socket Mode
- 验证频道：`#dev`

Token、API Key、密码不要写进这份文档，也不要发到聊天里。

## 1. 准备服务器

购买时按下面选：

- 产品选轻量应用服务器
- 镜像选 Ubuntu 24.04 LTS
- 内存至少 2 GB，有 4 GB 更好
- 地域选北京、上海、广州或成都都可以

买好后用 SSH 登录。提示符类似：

```text
ubuntu@VM-0-6-ubuntu:~$
```

## 2. 先确认服务器能访问 Slack

接 Slack 之前，先在服务器上检查网络：

```bash
curl -I --max-time 15 https://api.slack.com
curl -I --max-time 15 https://wss-primary.slack.com
```

`api.slack.com` 返回跳转即可。`wss-primary.slack.com` 返回 `405` 也算连通。地址要写完整，末尾是 `.com`。

## 3. 安装 OpenClaw

在服务器上执行：

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

安装脚本会在需要时准备 Node，并启动配置向导。装完后检查版本：

```bash
openclaw --version
```

当时看到的版本是 `2026.12.18`。

如果向导已经打开，可以先走完基础设置。后台运行选是。模型这一步如果还没准备好 TokenHub Key，可以先跳过，下一节再接入。Key 只在服务器终端里粘贴。

向导如果已经退出，再执行：

```bash
openclaw onboard
```

## 4. 接入腾讯云 TokenHub

这次最终用的是腾讯云 TokenHub。先在控制台领取体验额度，并确认要用的模型没有打开按量付费。免费额度用完后，只要没开按量付费，服务会停，不会自动扣费。

创建 Key：

1. 打开 [TokenHub API Key 管理](https://console.cloud.tencent.com/tokenhub/apikey)。
2. 地域选广州。
3. 创建 TokenHub API Key。不要用 Token Plan 的 Key，也不要用腾讯云账号的 SecretId / SecretKey。
4. 可访问范围至少勾上 `hy4-flash`。
5. 复制 Key，只保存在自己电脑上。

然后在服务器上安装提供商插件。如果出现确认提示，输入 `y`，并等命令结束。

```bash
openclaw plugins install @openclaw/tencent-provider
```

保存 Key。输入时屏幕不显示字符，粘贴后按回车：

```bash
read -s -p "TokenHub key: " TOKENHUB_API_KEY; echo
printf '%s\n' "$TOKENHUB_API_KEY" | openclaw models auth paste-api-key --provider tencent-tokenhub
unset TOKENHUB_API_KEY
openclaw models set tencent-tokenhub/hy4-flash
```

不要选 `hy4-preview`。当时腾讯文档已把它标成即将下线。

## 5. 让 Gateway 后台运行

Slack 要一直能回复，Gateway 必须在后台运行，并且退出 SSH 后也不能停。

先看服务是否已经装好：

```bash
openclaw gateway status --deep
```

如果提示服务还没安装：

```bash
openclaw gateway install
openclaw gateway start
```

如果服务已经安装、只是没在运行：

```bash
openclaw gateway start
```

这台服务器没有桌面登录。要让退出 SSH 后服务继续运行：

```bash
sudo loginctl enable-linger ubuntu
loginctl show-user ubuntu -p Linger
```

第二条应显示 `Linger=yes`。

如果 `openclaw gateway status` 提示 systemd 用户会话总线不可用，按这个顺序恢复：

```bash
sudo loginctl enable-linger ubuntu
sudo apt-get update
sudo apt-get install -y dbus-user-session
export XDG_RUNTIME_DIR=/run/user/$(id -u)
systemctl --user start dbus.socket
systemctl --user status
openclaw gateway start
```

`systemctl --user status` 要能列出服务，并且不能再报总线不可用。如果仍然失败，先退出 SSH，重新登录，再执行：

```bash
export XDG_RUNTIME_DIR=/run/user/$(id -u)
systemctl --user start dbus.socket
openclaw gateway start
```

不要只在当前终端里运行 `openclaw gateway`。那种前台方式按 `Ctrl+C` 或关掉窗口后就会停。

## 6. 确认安装成功

```bash
openclaw gateway status
openclaw models list --provider tencent-tokenhub
openclaw agent --message "用一句话介绍你自己"
```

期望结果：

- Gateway 显示 `Service: systemd (enabled)`
- Runtime 为 `running`
- 监听 `127.0.0.1:18789`
- 模型列表里有 `tencent-tokenhub/hy4-flash`，认证状态为 `yes`
- 最后一条命令返回一句介绍

如果模型列表是空的，或回复提示 Gateway 需要凭据，先看 Gateway 是否在运行。Key 已经保存成功时，空列表通常是 Gateway 没起来，还不能据此判断 TokenHub 调用失败。

到这里，OpenClaw 本身已经可用。下面开始接 Slack。

## 7. 安装 Slack 插件

在服务器上执行：

```bash
openclaw plugins install @openclaw/slack
```

如果出现确认提示，输入 `y`。之后屏幕可能暂时没有新输出，等它自己结束。装好后，插件会应用到正在运行的 Gateway。

## 8. 用清单创建 Slack 应用

1. 打开 [https://api.slack.com/apps](https://api.slack.com/apps)。
2. 点 **Create New App**。
3. 选 **From a manifest**。
4. 选择你的工作区，点下一步。
5. 点 **Paste a manifest**，删掉页面里原来的示例 JSON，贴上下面这份清单。
6. 核对摘要后创建应用。应用名是 `OpenClaw`。

```json
{
  "display_information": {
    "name": "OpenClaw",
    "description": "Slack app for OpenClaw"
  },
  "features": {
    "bot_user": {
      "display_name": "OpenClaw",
      "always_online": true
    },
    "app_home": {
      "home_tab_enabled": true,
      "messages_tab_enabled": true,
      "messages_tab_read_only_enabled": false
    },
    "agent_view": {
      "agent_description": "OpenClaw connects Slack Agent View conversations to OpenClaw agents.",
      "suggested_prompts": [
        {
          "title": "What can you do?",
          "message": "What can you help me with?"
        },
        {
          "title": "Summarize this channel",
          "message": "Summarize the recent activity in this channel."
        },
        {
          "title": "Draft a reply",
          "message": "Help me draft a reply."
        }
      ]
    },
    "slash_commands": [
      {
        "command": "/openclaw",
        "description": "Send a message to OpenClaw",
        "should_escape": false
      }
    ]
  },
  "oauth_config": {
    "scopes": {
      "bot": [
        "app_mentions:read",
        "assistant:write",
        "channels:history",
        "channels:read",
        "chat:write",
        "commands",
        "emoji:read",
        "files:read",
        "files:write",
        "groups:history",
        "groups:read",
        "im:history",
        "im:read",
        "im:write",
        "mpim:history",
        "mpim:read",
        "mpim:write",
        "pins:read",
        "pins:write",
        "reactions:read",
        "reactions:write",
        "usergroups:read",
        "users:read"
      ]
    }
  },
  "settings": {
    "socket_mode_enabled": true,
    "event_subscriptions": {
      "bot_events": [
        "app_home_opened",
        "app_mention",
        "app_context_changed",
        "agent_session_stopped",
        "agent_session_title_changed",
        "channel_rename",
        "member_joined_channel",
        "member_left_channel",
        "message.channels",
        "message.groups",
        "message.im",
        "message.mpim",
        "pin_added",
        "pin_removed",
        "reaction_added",
        "reaction_removed"
      ]
    }
  }
}
```

这份清单已经打开 Socket Mode。服务器用它主动连出 Slack，不需要给这台机器配公网回调地址。

## 9. 生成两个 Token

两个 Token 用途不同，不要对调。

| Token | 开头 | 用途 |
| --- | --- | --- |
| App-Level Token | `xapp-` | 让 OpenClaw 建立 Socket Mode 连接 |
| Bot User OAuth Token | `xoxb-` | 让机器人读消息、发回复 |

生成 App-Level Token：

1. 打开应用的 **Basic Information**。
2. 找到 **App-Level Tokens**，点 **Generate Token and Scopes**。
3. 名称可填 `socket`。
4. Scope 只加 `connections:write`。
5. 生成后先留在 Slack 页面上，下一步再写入服务器。

生成 Bot Token：

1. 打开 **Install App**。
2. 点 **Install to Workspace**，授权安装。
3. 复制 **Bot User OAuth Token**。

截图和聊天里都不要出现这两个 Token。

## 10. 把 Token 写进服务器

在服务器上执行。输入时屏幕不显示字符，粘贴后按回车即可。

```bash
mkdir -p ~/.openclaw
chmod 700 ~/.openclaw
read -s -p "App Token (xapp-): " SLACK_APP_TOKEN; echo
read -s -p "Bot Token (xoxb-): " SLACK_BOT_TOKEN; echo
touch ~/.openclaw/.env
chmod 600 ~/.openclaw/.env
grep -v -E '^(SLACK_APP_TOKEN|SLACK_BOT_TOKEN)=' ~/.openclaw/.env > ~/.openclaw/.env.tmp || true
printf 'SLACK_APP_TOKEN=%s\nSLACK_BOT_TOKEN=%s\n' "$SLACK_APP_TOKEN" "$SLACK_BOT_TOKEN" >> ~/.openclaw/.env.tmp
mv ~/.openclaw/.env.tmp ~/.openclaw/.env
chmod 600 ~/.openclaw/.env
unset SLACK_APP_TOKEN SLACK_BOT_TOKEN
grep -E '^SLACK_(APP|BOT)_TOKEN=' ~/.openclaw/.env | sed 's/=.*/=已写入/'
```

成功时只应看到：

```text
SLACK_APP_TOKEN=已写入
SLACK_BOT_TOKEN=已写入
```

Gateway 作为后台服务运行时，要从 `~/.openclaw/.env` 读取这两个变量。只在当前 SSH 窗口里 `export`，服务进程不一定看得到。

## 11. 写入 Socket Mode 配置

先预演，确认配置能通过校验：

```bash
cat > ~/slack.socket.patch.json5 <<'JSON5'
{
  channels: {
    slack: {
      enabled: true,
      mode: "socket",
      appToken: { source: "env", provider: "default", id: "SLACK_APP_TOKEN" },
      botToken: { source: "env", provider: "default", id: "SLACK_BOT_TOKEN" },
    },
  },
}
JSON5
openclaw config patch --file ~/slack.socket.patch.json5 --dry-run
```

预演成功后再正式写入：

```bash
openclaw config patch --file ~/slack.socket.patch.json5
```

当时这次写入提示不用重启 Gateway。如果之后状态仍是未配置，再执行 `openclaw gateway restart`。

## 12. 检查 Slack 是否连上

```bash
openclaw channels status --channel slack --probe
```

成功时应看到 Gateway 可达，并且 Slack 这一行包含：

```text
enabled, configured, running, connected, bot:config, app:config, works
```

这一步只说明 Socket Mode 已连上。频道消息还要再放行。

## 13. 把机器人拉进频道

打开要使用的 Slack 频道，发送：

```text
/invite @OpenClaw
```

看到“OpenClaw 已添加到频道”后，先不要发测试消息。OpenClaw 默认只处理白名单里的频道。只邀请、不加白名单时，它可能完全不回复。

## 14. 把频道加入白名单

1. 在 Slack 左侧右键该频道。
2. 选复制链接。
3. 链接末尾 `C` 开头的一段就是频道 ID，例如 `C1234567890`。

把下面的频道 ID 换成你自己的，先预演：

```bash
cat > ~/slack.channel.allow.patch.json5 <<'JSON5'
{
  channels: {
    slack: {
      groupPolicy: "allowlist",
      channels: {
        C1234567890: { enabled: true, requireMention: true },
      },
    },
  },
}
JSON5
openclaw config patch --file ~/slack.channel.allow.patch.json5 --dry-run
```

预演成功后再写入：

```bash
openclaw config patch --file ~/slack.channel.allow.patch.json5
```

这次补丁会和已有 Slack 配置合并，不会清掉 Token。`requireMention: true` 表示频道里要先 `@OpenClaw`，它才会回复。

如果还有其他频道，在 `channels` 里继续按频道 ID 追加，不要只写频道名。

## 15. 在频道里测一次回复

在已放行的频道发送：

```text
@OpenClaw 你好，请只回复：收到
```

输入 `@` 后，从列表里点选 `OpenClaw`，确认它变成蓝色提及再发送。

成功时，OpenClaw 会回复「收到」。2026-12-24 在 `#dev` 里就是这样通过的。

## 日常使用

- 关掉 SSH 窗口后，OpenClaw 仍在后台运行。前提是 `Linger=yes`，并且 `openclaw-gateway.service` 为 enabled。
- 服务器重启后，这个服务会自己起来。若 Slack 暂时不回复，先在服务器上执行 `openclaw gateway status` 和 `openclaw channels status --channel slack --probe`。
- 频道里继续用 `@OpenClaw` 叫它。
- 模型额度用完、服务器关机、或 Gateway 被停掉时，Slack 里会暂时没有回复。

## 常见问题

**安装后找不到 `openclaw` 命令**  
重新打开一个 SSH 窗口再试。如果仍然没有，检查 Node 和全局命令目录是否在 `PATH` 里：

```bash
node -v
npm prefix -g
echo "$PATH"
```

**模型列表是空的，或对话提示 Gateway 需要凭据**  
先确认 Gateway 正在运行。Key 保存成功但 Gateway 停着时，会出现这种情况。

**`openclaw gateway status` 提示用户会话总线不可用**  
先确认 `Linger=yes`，再按第 5 节的总线恢复命令处理。处理好之前，后台服务起不来。

**插件安装后屏幕不动**  
确认提示输入 `y` 之后，安装可能要等一会儿。等命令结束，再看有没有报错。

**两个 Slack Token 填反了**  
App Token 以 `xapp-` 开头，Bot Token 以 `xoxb-` 开头。填反后 Socket Mode 连不上。改回 `~/.openclaw/.env` 后再探测。

**探测显示 connected，但频道里不回复**  
先确认机器人已在频道里，频道 ID 已写入白名单，并且消息里确实 `@` 了 OpenClaw。

**服务器访问不了 `wss-primary.slack.com`**  
Socket Mode 需要服务器主动连出 Slack。先解决这台机器到 Slack 的网络，再继续后面的步骤。

## 这份说明没有覆盖的部分

- 私聊 OpenClaw。私聊默认要先完成配对批准。
- 让 OpenClaw 和其他 Slack 机器人互相说话。
- 取消频道里的 `@` 提及要求。
- 智谱模型。这次试过，但没有作为最终可用方案。
