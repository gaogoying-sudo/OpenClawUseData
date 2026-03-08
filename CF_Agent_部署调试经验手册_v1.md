# CF Agent 部署调试经验手册 v1

**创建时间：** 2026-03-08  
**版本：** v1.0  
**作者：** ClawOps + 高严  
**仓库：** https://github.com/gaogoying-sudo/OpenClawUseData

---

## 一、这次要达成的目标

目标不是只创建一个叫 cf 的 agent，而是完成下面四件事：

1. ✅ 创建一个独立职责的 CF（Cooking Food）Agent
2. ✅ 给它配置独立 workspace 与项目文档
3. ✅ 让它通过独立飞书机器人在群里稳定响应
4. ✅ 让它在关机、重启之后仍然可恢复，并且后续可以继续开发、部署、交付

这四件事里，真正最难的不是 `agents add cf`，而是后面的两件事：
- 把 agent 配成真正独立，而不是被 main/ops 抢答
- 把 gateway / feishu / 插件 / 配置 / 启动方式稳定下来

---

## 二、这次过程中最关键的总经验

### 经验 1：创建 agent 和 让它在飞书里独立工作 是两件完全不同的事

一开始最容易误判的是：
> 我已经 `openclaw agents add cf` 了，所以飞书里应该就是 cf 在回复。

**这是错的。**

`agents add cf` 只是在 OpenClaw 配置里增加了一个 agent 定义，表示：
- 有这个 agent id
- 有对应 workspace
- 有对应 model
- 可以本地用 `openclaw agent --agent cf` 调它

但它**并不等于**：
- 飞书已经路由给它
- 它已经有独立机器人
- 它已经脱离 main
- 它已经具备独立的会话与历史

**结论：**
创建 agent 只是第一步，真正独立工作还需要：
- 独立 profile / state dir
- 独立 gateway
- 独立飞书插件与凭证
- 独立飞书机器人 app
- 独立 channel routing

---

### 经验 2：同一个飞书机器人，不适合硬切多个强角色 agent

你一开始其实已经验证了一个事实：
- 原来的机器人在群里回复的是 ops
- 即便你给 cf 配了 binding，飞书里仍然经常被 main/ops 抢答

这说明：
> 旧机器人 + 旧 main 工作区 + 旧会话历史，会对新 agent 形成持续污染。

**污染来源包括：**
- 原有 session key
- 旧群历史上下文
- main agent 的默认 routing
- #cook / #ops 这类 route prefix 机制
- 原有插件和状态文件

**结论：**
如果你要一个长期稳定的 cf，最好的办法不是在旧机器人上"硬切换"，而是：
> **新建独立飞书机器人 + 独立 profile + 独立 gateway + 独立 state dir**

你这次最终走通的，就是这个方向。

---

### 经验 3：真正稳定的方案，是"独立 profile + 独立 state dir + 独立端口 + 独立飞书 app"

这次最后走通的核心架构，是：

| 组件 | 主系统 | CF 独立系统 |
|------|--------|-------------|
| Profile | `~/.openclaw` | `~/.openclaw-cfbot` |
| Gateway 端口 | 18789 | 18889 |
| 飞书机器人 | 旧 App | 新 App |
| LaunchAgent | `ai.openclaw.gateway.plist` | `ai.openclaw.cfbot.plist` |

**这套结构的意义非常大：**

1. **配置隔离** - 不会再被原来 main/ops/cook 的配置污染
2. **会话隔离** - cfbot 的 sessions、memory、logs 都在自己的 state dir 里
3. **端口隔离** - 不会跟原来的 gateway 18789 直接冲突
4. **飞书隔离** - 新机器人进新群，响应逻辑单纯很多

**这是以后复用的标准方案。**

---

## 三、完整部署 / 修改 / 调试 / 测试验证过程总结

### 阶段 A：先创建 cf agent

**做了什么：**
```bash
openclaw agents add cf \
  --workspace ~/.openclaw/workspace-cf \
  --model bailian/qwen3.5-plus \
  --non-interactive \
  --json

openclaw agents list
```

**看到了：** main、cf

**这一步的意义：**
这一步只是告诉系统：
- 新增一个 agent 叫 cf
- 它的 workspace 在 `~/.openclaw/workspace-cf`

**这一步的局限：**
它只代表本地 agent 已存在，不代表飞书已经能独立用它。

**经验结论：**
> `agents add` 是"注册角色"，不是"打通渠道"。

---

### 阶段 B：给 cf 建立业务人格与项目边界

**做了什么：**
把 SOUL.md / TOOLS.md / USER.md 以及项目目标、维度字典、界面规范这些内容都沉淀进了 `workspace-cf`。

后面还用本地命令测试了它：
```bash
openclaw agent --agent cf -m "先告诉我你的 workspace 路径，再用 6 句话以内复述你的职责边界。"
```

它能正确回答：
- 自己是谁
- 自己的 workspace
- 自己的职责边界

**这一步的意义：**
这一步非常关键，因为它让 cf 不再是一个空壳 agent，而是一个带着明确业务定位的 agent。

你给它明确了：
- 它是 Cooking Food Agent
- 核心围绕需求端 / 交付端 / 控制变量
- 不接运维、不碰 cron/monitor/tunnel

**经验结论：**
> 先塑造角色边界，再让它接任务。否则 agent 会很容易乱接、乱扩、乱判断。

---

### 阶段 C：尝试直接把飞书群绑定给 cf，但失败

**做了什么：**
在原来的 `~/.openclaw/openclaw.json` 里写 binding，把某个飞书群绑定给 cf。

执行了：
```bash
openclaw config validate
openclaw gateway restart
openclaw agents bindings --json
```

看起来 binding 是写进去了。

**结果为什么还是失败：**
虽然 binding 存在，但飞书实际进来的消息还是落到了：
```
agent:main:feishu:group:...
```

日志里你已经看到了：
```
dispatching to agent (session=agent:main:feishu:group:...)
```

也就是说，消息还是被 main 处理了。

**为什么会这样：**
因为旧环境里还存在：
- main 的 channel 连接
- main 的飞书插件实例
- main 的历史 session
- 旧群历史和路由行为

所以表面上你"绑给 cf 了"，但运行时还是 main 把消息吃掉了。

**经验结论：**
> 在已有 main 长期运行的环境里，单改 binding 往往不够。尤其是飞书群聊场景，旧 session 和旧 routing 很容易继续生效。

---

### 阶段 D：决定走独立 cfbot 路线

**做了什么：**
你最终选了正确路线：单独做一个 cfbot profile。

使用了这类命令：
```bash
openclaw --profile cfbot agents add cf \
  --workspace ~/.openclaw-cfbot/workspace-cf \
  --model bailian/qwen3.5-plus \
  --non-interactive \
  --json
```

**这一步的意义：**
这里的重点是 `--profile cfbot`。

它让一切都开始独立：
- 配置文件：`~/.openclaw-cfbot/openclaw.json`
- agent state：`~/.openclaw-cfbot/agents/...`
- sessions：`~/.openclaw-cfbot/agents/*/sessions`
- logs：`~/.openclaw-cfbot/logs`

**经验结论：**
> 以后你想搞第二个长期业务 agent，直接按这个套路：
> - 新 profile
> - 新 state dir
> - 新 workspace
> - 新端口
> - 新机器人
> 
> 不要跟主系统硬缠。

---

### 阶段 E：把 cf 的核心业务文档迁移到独立环境

**做了什么：**
把这些文档复制到了 `~/.openclaw-cfbot/workspace-cf/`：
- SOUL.md
- TOOLS.md
- USER.md
- MEMORY.md
- 项目总目标说明_v1.md
- 菜谱维度字典_v1.md
- 菜谱维度字典_v2_工程字段增强版.md
- 智能菜谱中台界面规范_v1.md
- 智能菜谱中台界面规范_v1.1_补充版.md

**这一步的意义：**
这保证了新 cfbot 启动之后，不是一个空角色，而是立即带着完整上下文开始工作。

**经验结论：**
> 以后迁移 agent，不要只迁 SOUL/TOOLS/USER，还要迁：
> - 当前正式文档
> - 当前交付文档
> - 当前规范文档
> - 当前 handover 文档
> 
> 否则 agent 会"知道自己是谁"，但不知道项目做到哪了。

---

### 阶段 F：本地调用 cfbot 失败，暴露两个根问题

**遇到的问题：**
一开始你本地调用：
```bash
openclaw --profile cfbot agent --agent cf -m "..."
```

报了两类错：

**1）gateway token missing**
说明 CLI 连接不到这个 profile 的 gateway。

**2）Unknown model / No API key found**
说明：
- cfbot 的 model/provider 配置没有完全继承
- auth-profiles.json 也没到位

**你后面怎么修的：**

**修 1：拷贝 auth-profiles.json**
```bash
mkdir -p ~/.openclaw-cfbot/agents/cf/agent
cp ~/.openclaw/agents/main/agent/auth-profiles.json ~/.openclaw-cfbot/agents/cf/agent/
```

**修 2：同步 models / agents.defaults / gateway token**
用 Python 把老配置里的关键项复制到 `~/.openclaw-cfbot/openclaw.json`

**经验结论：**
> 新 profile 最容易漏三样：
> - auth-profiles.json
> - models
> - gateway.remote.token
> 
> 以后新建 profile，优先检查这三项。

---

### 阶段 G：gateway 配置反复失败，最终确定正确写法

**遇到的问题：**
一开始给 cfbot 配：
```json
"bind": "127.0.0.1"
```

然后 `config validate` 报错：
- gateway.bind host aliases are legacy
- 要改为 loopback

**最后正确配置：**
```json
"gateway": {
  "mode": "local",
  "bind": "loopback",
  "port": 18889
}
```

**这一步为什么重要：**
这里同时解决了三个问题：
1. `mode=local` - 不再因为"未配置 gateway.mode"而启动被拦
2. `bind=loopback` - 符合新版配置规范
3. `port=18889` - 避免和主 gateway 的 18789 冲突

**经验结论：**
> 以后独立 gateway 的标准模板就是：
> ```json
> "gateway": {
>   "mode": "local",
>   "bind": "loopback",
>   "port": 18889
> }
> ```
> 如果是第二个机器人，就换另一个端口，比如 18989。

---

### 阶段 H：本地先验证 agent 是否可用，不急着上飞书

**做了什么：**
```bash
openclaw --profile cfbot agent --local --agent cf -m "先告诉我你的 workspace 路径..."
```

它成功回复了。

**这一步为什么非常重要：**
因为这一步把问题切开了：
- 如果本地 `--local` 都不通，说明 agent 配置就没好
- 如果本地通、飞书不通，问题就在 channel/plugin/gateway

**经验结论：**
> 以后部署 agent，一定先过这关：
> **先本地问得通，再接渠道。**
> 
> 不要一上来就在飞书里试，那样很难判断问题出在哪。

---

### 阶段 I：飞书插件安装踩坑，最终用"拷贝已可用插件"解决

**遇到的问题：**
在 cfbot 里执行：
```bash
openclaw --profile cfbot plugins install @openclaw/feishu
```

虽然安装了，但插件加载报错：
```
Cannot find module ... plugin-sdk ...
```
也就是 npm 安装的这个版本在当前环境下不兼容。

**最后怎么解决：**
删除 cfbot 里的坏插件，然后直接把原环境里已经能跑的 feishu 插件整包复制过来：
```bash
rm -rf ~/.openclaw-cfbot/extensions/feishu
cp -R ~/.openclaw/extensions/feishu ~/.openclaw-cfbot/extensions/
```

然后重新起 cfbot gateway，插件成功加载。

**为什么这招有效：**
因为原来的 `~/.openclaw/extensions/feishu` 已经在机器上被验证过：
- 依赖完整
- 结构完整
- 与本机 openclaw 版本兼容

**经验结论：**
> 如果新 profile 安装社区插件失败，而旧 profile 已有可用版本：
> **优先复制旧插件目录，不要死磕重新 npm 安装。**

---

### 阶段 J：用 channels add 完成独立飞书机器人接入

**做了什么：**
在 cfbot 环境里运行：
```bash
openclaw --profile cfbot channels add
```

然后输入了：
- 新的 Feishu App ID
- 新的 Feishu App Secret
并完成连接测试。

**关键选择说明：**

| 配置项 | 选择 | 说明 |
|--------|------|------|
| Feishu domain | Feishu (feishu.cn) - China | 适配当前环境 |
| Group chat policy | Open - respond in all groups (requires mention) | 测试阶段合适 |
| DM access policies | No | 先不折腾 DM 策略，先把群聊跑通 |
| Bind configured channel accounts to agents now? | Yes | 把 feishu account "default" 路由到 cf |

**经验结论：**
> 以后同类配置，建议默认这么选：
> - Group chat policy：Open（requires mention）
> - DM access：No
> - Bind channel account to agent：Yes
> - route 到：cf
> 
> 这是最适合起步测试的组合。

---

### 阶段 K：飞书不回复时，不要瞎猜，要看 cfbot 自己的日志

**你后来验证出的关键现象：**
有一阵子你飞书里 @ 了没反应。

但真正有效的判断方法，不是反复猜，而是看：
```bash
tail -f ~/.openclaw-cfbot/logs/gateway.log
```

**如果看到：**
- `received message from ...`
- `Feishu[default] message in group ...`
- `dispatching to agent ...`

说明消息已经进 cfbot。

**如果没有这些，才是：**
- 机器人没进群
- 群权限不对
- app 可见范围不对
- 插件没连上

**经验结论：**
> 以后飞书不回，就用这个判断法：
> 
> **第一步：** 看 `channels status --probe` 确认 Feishu default: running, works
> 
> **第二步：** 看 `tail -f ~/.openclaw-cfbot/logs/gateway.log` 看消息有没有进来
> 
> **第三步：** 再判断是 channel 问题还是 agent 问题

---

### 阶段 L：最终让 cfbot 开机后也能稳定起来

**做了什么：**
```bash
openclaw --profile cfbot doctor --repair
openclaw --profile cfbot gateway install
openclaw --profile cfbot gateway status
openclaw --profile cfbot channels status --probe
```

**最后状态变成：**
- LaunchAgent loaded
- runtime active
- rpc probe ok
- Feishu default running, works

**这一步的意义：**
这一步才代表：
> cfbot 不再只是"这个终端里暂时能跑"，而是已经成为系统级可恢复服务。

**经验结论：**
> 只要没做到下面这三点，都不能算"稳定完成"：
> - gateway install
> - gateway status 显示 loaded / active
> - channels status --probe 显示 running / works

---

## 四、这次还顺手验证了一个重要事实：交接材料必须"验真"，不能照单全收

你后来发现了很多 cook 交接里的问题，比如：
- 它说最新版本是 v13.2.6，但实际本地状态并不总是吻合
- 它说某些脚本存在，但日志里读文件报 ENOENT
- 它给了 GitHub / Vercel / 项目链接信息，但部分是"口头交接"，不是"文件验真"

你最后用真实命令验证了：
```bash
git status
git remote -v
.vsel
vercel.json
package.json
find ...
sed -n ...
```

**经验结论：**
> 以后接管旧 agent 资产，必须分两类：
> 
> **可以直接认定为事实的：**
> - 文件真实存在
> - git 配置真实存在
> - vercel 配置真实存在
> - 页面真实可访问
> - 本地目录真实存在
> 
> **只能列为"待人工验证"的：**
> - 口头说的"当前稳定版"
> - 口头说的"当前最新链接"
> - 没查到文件的脚本
> - 没查到配置的 launchd/plist
> - 没核过权限的 Vercel / GitHub 归属

---

## 五、这次暴露出的常见错误模式

### 错误模式 1：把"配置写进 json"误当成"运行时已经生效"

**不是。**

必须看：
- `config validate`
- `gateway restart / status`
- 实际日志
- 实际 channel probe

---

### 错误模式 2：把"agent 已创建"误当成"渠道已接通"

**不是。**

渠道是否接通，要看：
- 插件是否 loaded
- channel 是否 configured
- group message 是否进入独立 gateway
- reply 是否从对应 agent 发出

---

### 错误模式 3：一看到 gateway already running 就以为坏了

**不一定。**

像你后面那串：
- `gateway already running`
- `port 18889 is already in use`

如果你本来就已经安装成 LaunchAgent 且服务正在跑，这其实多数只是：
> 你又手动执行了一次 gateway，导致重复启动报错

**这类日志的正确理解：**
如果同时满足：
- `gateway status` 显示 loaded / active
- `channels status --probe` 显示 works

那这种 "already running" 错误通常不用管，只是重复启动。

---

## 六、以后再部署时的最快标准路径

以后你下次再来，只要按这个顺序，我就能直接接上：

| 步骤 | 操作 | 验证 |
|------|------|------|
| 第 1 步 | 创建独立 profile 和 agent | `openclaw agents list` |
| 第 2 步 | 迁移 workspace 文档 | `ls workspace-*/` |
| 第 3 步 | 复制 auth / models / token 配置 | `cat openclaw.json` |
| 第 4 步 | 设置 gateway.mode=local, bind=loopback, port=独立端口 | `config validate` |
| 第 5 步 | 本地 agent --local 验证 | `openclaw --profile xxx agent --local -m "..."` |
| 第 6 步 | 接入飞书插件 | 复制 extensions/feishu |
| 第 7 步 | 配置 channels add | `channels add` |
| 第 8 步 | 绑定 feishu default -> cf | `agents bindings --json` |
| 第 9 步 | 安装 gateway service | `gateway install` |
| 第 10 步 | 验证 gateway status + channels status --probe + 飞书 @ 响应 | 三项都 OK |

---

## 七、以后你再找我时，最省时间的提问方式

你下次可以直接把下面这段发给我：

```
我现在要按"CF Agent 部署调试经验手册"重建一个独立业务 agent。
目标：
1）独立 profile
2）独立 workspace
3）独立 gateway
4）独立飞书机器人
5）可开机自启
6）可长期稳定响应

请你直接按标准部署路径带我执行。

当前环境信息如下：
- profile 名：
- state dir：
- workspace：
- 端口：
- 是否已有飞书机器人：
- 是否已有旧插件可复用：
- 是否已有 auth-profiles.json：
- 当前报错：
```

只要你按这个格式给我，我会比这次快很多，基本不会再从头兜圈子。

---

## 八、这份经验手册建议后续继续补充的内容

后面你可以继续往这份手册里加三个附录：

### 附录 A：标准命令清单
把真正可复用的命令整理进去。

### 附录 B：常见报错 -> 含义 -> 处理办法
比如：
- gateway token missing
- model_not_found
- auth-profiles.json missing
- bind legacy
- plugin already exists
- plugin sdk module missing
- gateway already running

### 附录 C：已验证有效的目录结构模板
比如：
- `~/.openclaw-cfbot/openclaw.json`
- `~/.openclaw-cfbot/workspace-cf/`
- `~/.openclaw-cfbot/extensions/feishu/`
- `~/.openclaw-cfbot/agents/cf/agent/auth-profiles.json`

---

## 九、最终结论

这次最大的收获不是"cf 能回话了"，而是你已经明确了：

- ✅ 什么是 agent 创建
- ✅ 什么是 profile 隔离
- ✅ 什么是 gateway 独立
- ✅ 什么是渠道独立
- ✅ 什么是稳定化安装
- ✅ 什么是接管旧资产时必须验真

**这套经验非常值钱。**

因为以后你再建：
- 新业务 agent
- 新机器人
- 新飞书群
- 新部署链路

都可以照这个方法走。

---

**文档版本：** v1.0  
**最后更新：** 2026-03-08  
**维护者：** ClawOps
