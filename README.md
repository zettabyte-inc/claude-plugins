# Zettabyte Claude Code 插件

Claude Code 的插件 marketplace。目前一个插件:`ops-report`。

## ops-report —— GPU 运营报表

接上之后可以直接用中文提问,或让它导出 Excel:

- 按租户查 GPU 用量、闲置率、Token 消耗
- 导出工作簿(可含每日明细)
- 追问某个指标是怎么定义的、排除了什么

**只读。** 数据来自只读备库,这个服务没有写权限。

### 安装

```
/plugin marketplace add zettabyte-inc/claude-plugins
/plugin install ops-report@zettabyte
```

启用时会提示两个字段:

| 字段 | 说明 |
|---|---|
| **访问令牌** | 向服务维护者索取。输入打码,存进系统钥匙串,不落明文配置文件 |
| **服务地址** | 已预填,一般不用改 |

如果你的机器没有配 GitHub SSH key,第一条命令改用完整 HTTPS 地址:

```
/plugin marketplace add https://github.com/zettabyte-inc/claude-plugins.git
```

`owner/repo` 简写默认走 SSH,没有 key 会失败。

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
| 装完 `/mcp` 里没有 | 重开一个会话;插件在会话启动时连接 |
| 提示未授权 / 401 | 令牌错或粘贴时带了首尾空白。Claude Code 会提示 `Leading or trailing whitespace`,但不会自动去掉 |
| 能连上但调用超时 | 先问维护者服务是否正常;导出大窗口本身较慢 |
| `marketplace add` 失败 | 没有 SSH key 就用上面的完整 HTTPS 地址 |
| **插件功能整体不可用** | 若同时出现 skills / connectors 也加载失败,可能是网络代理的出口 IP 被 Cloudflare 拦在 `claude.ai` 上。查 `~/Library/Logs/Claude/main.log`,搜 `403`;若见到 `likely proxy/captive-portal interception`,让 `claude.ai` 走另一条出口 |

其他问题找服务维护者。
