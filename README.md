# Zettabyte Claude Code 插件

Claude Code 的插件 marketplace。目前一个插件:`ops-report`。

## ops-report —— GPU 运营报表

接上之后可以直接用中文提问,或让它导出 Excel:

- 按租户查 GPU 用量、闲置率、Token 消耗
- 导出工作簿(可含每日明细)
- 追问某个指标是怎么定义的、排除了什么

**只读。** 数据来自只读备库,这个服务没有写权限。

### 先确认你要在哪里用 —— 这决定用哪种装法

| 你用的界面 | 能用吗 | 怎么接 |
|---|---|---|
| **Claude Desktop 的 Chat / Cowork** | ❌ 这个插件不行 | 需要**管理员**在组织级加一个自定义连接器。找 Chris 要配置单 |
| **Claude Code**（CLI 或桌面版 Code 标签页） | ✅ | 见下面的安装 |

**为什么 Chat 里不行**（实测确认，非推测）：这个插件提供的是一个**远程 MCP 服务器**，而
按 Claude 的扩展模型，远程 MCP 不能由普通成员自行添加 —— 只能由管理员通过组织级连接器或组织插件下发。
表现是：插件能装上、开关能打开，但插件详情页显示「没有任何 skills 或 agents」，
在 Chat 里问 Claude 也会说找不到 `ops-report`。这不是装错了，是这条路对远程 MCP 不通。

### 安装（Claude Code）

**斜杠命令只在终端里的 Claude Code CLI 可用。** 桌面版 Code 标签页不认 `/plugin`，
会回 `isn't available in this environment` —— 那类"打开面板"的命令在 Code 标签页里不提供。

**终端（Claude Code CLI）**

```
/plugin marketplace add zettabyte-inc/claude-plugins
/plugin install ops-report@zettabyte
```

启用时提示两个字段：**访问令牌**（向服务维护者索取，输入打码，存进系统钥匙串）和
**服务地址**（已预填）。

没配 GitHub SSH key 的话，第一条改用完整 HTTPS 地址 ——
`owner/repo` 简写默认走 SSH：

```
/plugin marketplace add https://github.com/zettabyte-inc/claude-plugins.git
```

**桌面版 Code 标签页**

用输入框旁的 **`+` → Plugins → Add plugin**，不要用斜杠命令。

**不想装插件？一条命令也行**

```
claude mcp add --transport http ops-report \
  https://ops-report.zettabyte.space/mcp \
  --header "Authorization: Bearer <令牌>" --scope user
```

写进 `~/.claude.json`，终端和桌面版 Code 标签页都读它。代价：令牌以**明文**存在那个文件里，
而插件方式会放进系统钥匙串。

### 装完确认

```
/mcp
```

列表里应有 `ops-report`。然后试一句:

> 用 ops-report 看一下上个月各租户的 GPU 用量和闲置率

### 用之前值得知道的几件事

- **默认时区是 UTC,不是北京时间。** 要本地视角就明确说「按 UTC+8」。换时区数字会变,因为窗口边界真的移动了
- **闲置不可加。** 逐日闲置之和 ≥ 整窗口闲置,这不是 bug:逐日会把每天的闲置重新清零计算
- **租户名单和信用额度是「此刻」的**,不按时间窗过滤;用量才按窗口。手工对账时这里最容易搞混
- **每日明细上限 366 天。** 超过就拆窗口,或要求只出汇总
- **数字有争议时**先让它跑 `diagnose_sources`。未识别的 GPU 资源类型、没有调度时间戳的 Pod 都会被当成零计入 —— 表现出来是一个看着合理的闲置率,而不是报错

## 排障

| 症状 | 处理 |
|---|---|
| **在 Chat / Cowork 里 Claude 说找不到 ops-report** | 这条路对远程 MCP 不通，见上面的表。需要管理员配组织级连接器 |
| 装完 `/mcp` 里没有 | 重开一个会话;插件在会话启动时连接。注意 `/mcp` 在桌面版 Code 标签页里也可能不可用，直接提问验证更可靠 |
| 提示未授权 / 401 | 令牌错或粘贴时带了首尾空白。Claude Code 会提示 `Leading or trailing whitespace`,但不会自动去掉 |
| 能连上但调用超时 | 先问维护者服务是否正常;导出大窗口本身较慢 |
| `marketplace add` 失败 | 没有 SSH key 就用上面的完整 HTTPS 地址 |
| **插件功能整体不可用** | 若同时出现 skills / connectors 也加载失败,可能是网络代理的出口 IP 被 Cloudflare 拦在 `claude.ai` 上。查 `~/Library/Logs/Claude/main.log`,搜 `403`;若见到 `likely proxy/captive-portal interception`,让 `claude.ai` 走另一条出口 |

其他问题找服务维护者。
