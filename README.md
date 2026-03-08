# OpenClawUseData - OpenClaw 使用经验与文档仓库

**创建时间：** 2026-03-08  
**维护者：** ClawOps + 高严  
**用途：** 沉淀 OpenClaw 部署、调试、使用过程中的经验手册与排障文档

---

## 📚 文档清单

### 1️⃣ CF Agent 部署调试经验手册

**文件名：** `CF_Agent_部署调试经验手册_v1.md`

**内容概述：**
完整记录从 0 到 1 部署独立 CF（Cooking Food）Agent 的全过程，包括 profile 隔离、gateway 配置、飞书机器人接入、开机自启等关键步骤。

**适合场景：**
- ✅ 要创建独立职责的业务 Agent
- ✅ 需要独立飞书机器人响应
- ✅ 要求开机自启、稳定运行
- ✅ 避免被 main/ops 抢答

**核心经验：**
- 创建 agent ≠ 飞书独立工作
- 同一个飞书机器人不适合硬切多个强角色
- 真正稳定的方案：独立 profile + 独立 state dir + 独立端口 + 独立飞书 app

**部署路径（10 步）：**
1. 创建独立 profile 和 agent
2. 迁移 workspace 文档
3. 复制 auth / models / token 配置
4. 设置 gateway.mode=local, bind=loopback, port=独立端口
5. 本地 agent --local 验证
6. 接入飞书插件
7. 配置 channels add
8. 绑定 feishu default -> cf
9. 安装 gateway service
10. 验证 gateway status + channels status --probe + 飞书 @ 响应

**🔗 链接：** [查看文档](./CF_Agent_部署调试经验手册_v1.md)

---

### 2️⃣ 飞书长连接（Python + macOS）部署排障手册

**文件名：** `飞书长连接_Python_macOS_部署排障手册_v1.md`

**内容概述：**
详细记录在 macOS 上通过 Python SDK 建立飞书 WebSocket 长连接，并通过 launchd 实现登录后自动运行的完整过程。

**适合场景：**
- ✅ 要在 Mac 上运行飞书 Python SDK
- ✅ 需要飞书后台检测到长连接
- ✅ 要求不依赖 VS Code 自动运行
- ✅ 遇到 pip 安装/代理/长连接问题

**核心经验：**
- Homebrew Python 要用虚拟环境，不要全局 pip install
- 飞书后台"未检测到应用连接" = 本地程序没真正连上
- 长连接失败常见原因：SOCKS 代理缺少 python-socks 依赖
- VS Code 不是关键，关键是 Python 进程是否持续运行
- 想长期在线，交给 macOS launchd 托管

**部署路径（6 步）：**
1. 确认 Python 环境（判断是否 Homebrew Python）
2. 创建虚拟环境并安装依赖（lark-oapi + python-socks）
3. 单独运行脚本验证飞书能连上
4. 确认飞书后台能保存长连接配置
5. 配置 macOS LaunchAgent 自启动
6. 用 launchctl + 日志双重验证成功

**常见报错速查：**
| 报错 | 含义 | 处理 |
|------|------|------|
| `externally-managed-environment` | Homebrew Python 不允许全局安装 | 用虚拟环境 |
| `未检测到应用连接信息` | 本地程序没连上飞书 | 先运行脚本再保存配置 |
| `requires python-socks` | 缺少 SOCKS 代理支持 | 安装 `python-socks[asyncio]` |
| `gateway already running` | 服务已在运行 | 通常不用管，是重复启动 |

**🔗 链接：** [查看文档](./飞书长连接_Python_macOS_部署排障手册_v1.md)

---

## 🎯 如何使用这些文档

### 场景 1：你要部署新 Agent

直接打开 **CF Agent 部署调试经验手册**，按"10 步标准路径"执行。

如果遇到问题，把当前报错 + 执行到哪一步 发给我，我能快速定位。

### 场景 2：你要配置飞书长连接

直接打开 **飞书长连接部署排障手册**，按"6 步部署路径"执行。

如果卡住，用文档里的"快速求助模板"发给我，我能更快接手。

### 场景 3：你遇到报错但不确定是哪层问题

两份文档都有"常见报错速查表"，先对照看看能不能自己解决。

解决不了就把报错 + 相关日志发出来。

---

## 📋 文档更新记录

| 日期 | 文档 | 版本 | 更新内容 |
|------|------|------|----------|
| 2026-03-08 | CF Agent 部署调试经验手册 | v1 | 初始版本，包含 12 个阶段完整过程 |
| 2026-03-08 | 飞书长连接部署排障手册 | v1 | 初始版本，包含 23 节详细排障逻辑 |

---

## 🔧 快速命令参考

### CF Agent 相关

```bash
# 创建独立 profile + agent
openclaw --profile cfbot agents add cf \
  --workspace ~/.openclaw-cfbot/workspace-cf \
  --model bailian/qwen3.5-plus \
  --non-interactive \
  --json

# 本地验证
openclaw --profile cfbot agent --local --agent cf -m "测试消息"

# 检查状态
openclaw --profile cfbot gateway status
openclaw --profile cfbot channels status --probe
```

### 飞书长连接相关

```bash
# 创建虚拟环境
python3 -m venv ~/venvs/lark-oapi-env
source ~/venvs/lark-oapi-env/bin/activate

# 安装依赖
python3 -m pip install -U pip
python3 -m pip install -U lark-oapi
python3 -m pip install "python-socks[asyncio]"

# 运行脚本
/Users/mac/stuse/.venv/bin/python /Users/mac/stuse/lark_ws_agent.py

# 检查 LaunchAgent 状态
launchctl print gui/$(id -u)/com.mac.larkws

# 查看日志
tail -n 50 /Users/mac/stuse/logs/larkws.out.log
tail -n 50 /Users/mac/stuse/logs/larkws.err.log
```

---

## 💡 贡献指南

如果你在使用过程中有新的经验或排障案例，欢迎：

1. 在 GitHub 提 Issue 描述场景
2. 或直接 PR 补充到对应文档
3. 或把经验发给 ClawOps 整理入库

**原则：**
- 记录真实踩坑过程
- 提炼可复用的判断逻辑
- 给出明确的下一步行动

---

## 📞 遇到问题？

把以下信息发给我，我能更快帮你：

1. **你在做什么？**（部署 Agent / 配置长连接 / 其他）
2. **卡在哪一步？**（具体步骤 + 报错）
3. **已经试过什么？**（避免重复建议）
4. **相关日志/截图**（有的话）

---

**仓库地址：** https://github.com/gaogoying-sudo/OpenClawUseData  
**最后更新：** 2026-03-08
