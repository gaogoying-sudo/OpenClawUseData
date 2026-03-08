# 飞书长连接（Python + macOS）部署、调试与自启动经验手册

**创建时间：** 2026-03-08  
**版本：** v1.0  
**作者：** ClawOps + 高严  
**仓库：** https://github.com/gaogoying-sudo/OpenClawUseData

---

## 一、这次要实现的目标

目标分成三步：

1. ✅ 在 Mac 上运行飞书 Python SDK，建立 WebSocket 长连接
2. ✅ 让飞书开放平台后台能够检测到该连接，从而允许保存"使用长连接接收事件"
3. ✅ 让这段 Python 程序不依赖 VS Code，在 Mac 登录后自动启动并常驻运行

**这次最终已经实现：**
- Python SDK 安装成功
- 飞书长连接建立成功
- 飞书后台可切换为"长连接"
- macOS 通过 launchd 自动拉起脚本
- 不打开 VS Code 也能维持长连接

---

## 二、问题从哪里开始

### 最早遇到的问题：pip 不能正常安装包

最开始执行：
```bash
pip install lark-oapi -U
```

报错：
```
zsh: command not found: pip
```

说明当前环境没有 pip 这个命令别名。

随后执行：
```bash
pip3 install lark-oapi -U
```

又报：
```
externally-managed-environment
```

### 这意味着什么

这不是 Mac 坏了，也不是 pip 坏了。

这是因为当前 Python 是 Homebrew 安装的 Python，属于 **externally managed environment**（外部管理环境）。

这类环境默认不允许直接把第三方包装进系统级 Python 目录里，目的是避免：
- 破坏 Homebrew 管理的 Python
- 依赖冲突
- 以后升级出问题

### 这一步的经验

> 在 Homebrew Python 环境里，不要执着于全局 pip install。
> 
> **正确思路是：**
> - 给项目创建虚拟环境 venv
> - 在虚拟环境里安装依赖

---

## 三、确认 Python 环境类型

后面执行了：
```bash
which python3
python3 --version
which pip3
python3 -m pip --version
```

输出显示：
- python3 在 `/opt/homebrew/bin/python3`
- pip3 在 `/opt/homebrew/bin/pip3`

### 这一步说明了什么

这直接确认了当前 Python 是 **Homebrew 版 Python**。

所以 `externally-managed-environment` 是正常行为，不是异常。

### 这一步的经验

> 以后只要看到：
> - `/opt/homebrew/bin/python3`
> - 再加上 `externally-managed-environment`
> 
> 就可以直接判断：
> **这是 Homebrew Python，应该用虚拟环境，不应该硬装到全局。**

---

## 四、正确安装飞书 Python SDK 的做法

**正确方案是创建虚拟环境：**

```bash
mkdir -p ~/venvs
python3 -m venv ~/venvs/lark-oapi-env
source ~/venvs/lark-oapi-env/bin/activate
python3 -m pip install -U pip
python3 -m pip install -U lark-oapi
```

### 为什么这样做

因为虚拟环境会创建一套独立的 Python 运行空间：
- 不污染系统 Python
- 不影响 Homebrew
- 每个项目依赖互不干扰

### 这一步的经验

> 以后在 Mac 上装 Python 库，优先记住这个原则：
> **不要先想 pip，先想 venv。**

---

## 五、飞书后台报"未检测到应用连接信息"的真正含义

在飞书开放平台配置事件订阅时，选择"使用长连接接收事件"，后台提示：

> 未检测到应用连接信息，请确保长连接建立成功后再保存配置

### 这个报错具体是什么意思

这不是"你不会点后台"。

也不是"飞书文档配错了"。

它真正的意思是：
> 飞书后台此刻没有检测到你的应用已经通过 SDK 成功连上飞书的 WebSocket。

飞书的长连接模式工作方式是：
1. 你的本地程序先运行
2. 你的程序用 App ID / App Secret 主动连接飞书
3. 飞书检测到应用在线
4. 后台才允许保存"使用长连接接收事件"

### 这一步的经验

> 以后看到这个报错，不要先去怀疑后台页面。
> 
> **优先排查的是：**
> - 代码是否真的跑起来
> - App ID / Secret 是否正确
> - 网络是否可用
> - 长连接是否已建立

---

## 六、澄清一个概念：个人开发者也能用长连接

当时有个疑问：
> 我是个人，不是企业，是不是不能用长连接？

**答案是：可以。**

这里"企业自建应用"说的是 **应用类型**，不是说你必须是企业员工。

个人开发者也可以创建自建应用。

### 这个概念必须记清

不要混淆这两个东西：
- **个人开发者：** 你是谁
- **企业自建应用：** 你创建的应用类型

长连接的限制是：
- ✅ 支持 企业自建应用
- ❌ 不支持 商店应用

### 这一步的经验

> 以后判断能不能用长连接，不要问"我是不是个人"。
> 
> **要问的是：**
> **我的飞书应用是不是"企业自建应用"？**

---

## 七、第一次运行 Python 长连接脚本时的真实故障

运行脚本时，日志报错：
```
connect failed, err: connecting through a SOCKS proxy requires python-socks
```

### 这个报错什么意思

这说明程序在建立 WebSocket 连接时，检测到当前环境要走 SOCKS 代理，但 Python 环境里没有安装处理 SOCKS 代理所需的依赖 `python-socks`。

也就是说：
- 程序已经执行到了连接飞书这一步
- 失败原因不是飞书 SDK 本身
- 是代理环境缺少支持库

### 这一步背后的本质

不是"代码错了"，而是：
> 当前终端/系统环境中存在代理配置，而 WebSocket 连接被迫走 SOCKS 代理。

可能来源包括：
- 系统代理
- Clash / Surge / V2Ray 等网络工具
- shell 环境变量
- 终端继承到的代理设置

---

## 八、解决 SOCKS 代理问题

后来在虚拟环境里执行：
```bash
source /Users/mac/stuse/.venv/bin/activate
python3 -m pip install "python-socks[asyncio]"
```

安装成功后重新运行脚本，出现：
```
connected to wss://msg-frontier.feishu.cn/ws/v2...
```

### 这说明什么

说明**长连接终于建立成功了**。

飞书后台此前检测不到应用在线，就是因为这一步一直没成功。

### 这一步的经验

> 以后如果日志里出现类似：
> ```
> connecting through a SOCKS proxy requires python-socks
> ```
> 
> 就直接判断：
> - 环境里存在 SOCKS 代理
> - 当前 Python 环境缺少 python-socks
> 
> **处理方式二选一：**
> 1. 安装 python-socks
> 2. 或移除代理环境变量 / 关闭代理工具
> 
> **经验总结句：**
> 飞书长连接连不上，不一定是飞书问题，很多时候是本地网络代理链路问题。

---

## 九、飞书长连接一旦成功，程序是不是要一直运行

**答案是：要。**

长连接本质是你的程序和飞书之间一直保持一条 WebSocket 通道。

只要想持续接收事件，这个 Python 进程就必须持续存活。

### 关键理解

不是 VS Code 必须开着。

**真正必须活着的是：**
> 运行长连接的 Python 进程

也就是说：
- 关掉 VS Code 不一定有问题
- 但如果你是在 VS Code 终端里跑的，关掉终端通常就等于进程结束
- 进程结束，长连接就断

### 这一步的经验

> 以后不要把"编辑器"和"服务进程"混为一谈。
> 
> **要问的是：**
> **这段 Python 代码是不是还在运行？**

---

## 十、为什么要做 macOS 开机自动运行

因为如果只在 VS Code 终端里运行，会有这些问题：
- 关闭 VS Code，进程可能退出
- 关掉终端，进程退出
- 手动忘了启动，收不到消息
- 不适合长期接收事件

所以需要把脚本交给 macOS 的后台任务系统管理。

---

## 十一、正确的 macOS 自启动方案：LaunchAgent

这里选择的是 **LaunchAgent**，而不是 LaunchDaemon。

### 为什么选 LaunchAgent

因为当前脚本：
- 位于用户目录 `/Users/mac/stuse`
- 使用用户自己的虚拟环境 `.venv`
- 属于用户登录后运行的服务

LaunchAgent 适合这种"某个用户登录后自动运行"的任务。

### 它的效果是什么

设置完成后：
- 登录这个 Mac 用户后自动启动
- 不需要打开 VS Code
- 脚本退出后可以自动重启

---

## 十二、脚本文件重命名

原始文件名中带空格：
```
socketUse WithLCMAgent.py
```

后来改成：
```bash
mv "/Users/mac/stuse/socketUse WithLCMAgent.py" /Users/mac/stuse/lark_ws_agent.py
```

### 为什么要改名

文件名带空格虽然不一定绝对出错，但会增加很多不必要的麻烦：
- 命令行引用更麻烦
- 配置文件更容易写错
- 排查问题更不直观

### 这一步的经验

> 以后服务脚本文件名尽量：
> - 小写
> - 下划线分隔
> - 不要空格
> - 不要中文
> - 不要特殊字符

---

## 十三、创建 LaunchAgent 配置文件

创建路径：
```bash
~/Library/LaunchAgents/com.mac.larkws.plist
```

### 核心内容包括

| 配置项 | 作用 |
|--------|------|
| Label | 系统内部识别这个任务的唯一名字 |
| ProgramArguments | 告诉系统该运行什么命令 |
| WorkingDirectory | 指定程序运行目录 |
| RunAtLoad | 这个任务被加载后立刻启动 |
| KeepAlive | 如果进程退出，系统会尝试重新拉起它 |
| StandardOutPath | 记录标准输出日志 |
| StandardErrorPath | 记录错误输出日志 |

### 每一项的作用

**1. Label**
系统内部识别这个任务的唯一名字。

例子：
```xml
<string>com.mac.larkws</string>
```

以后 `launchctl` 启停这个任务，就靠这个名字。

**2. ProgramArguments**
告诉系统该运行什么命令。

这里写的是：
- 虚拟环境里的 Python
- 你的脚本路径

这一步非常关键，因为它确保运行的是项目自己的 Python，而不是系统 Python。

**3. WorkingDirectory**
指定程序运行目录。

作用是避免程序里如果用了相对路径，会找不到文件。

**4. RunAtLoad**
表示这个任务被加载后立刻启动。

**5. KeepAlive**
表示如果进程退出，系统会尝试重新拉起它。

这是长连接服务很需要的能力。

**6. StandardOutPath 与 StandardErrorPath**
分别记录：
- 标准输出日志
- 错误输出日志

这样以后排障时不用猜，直接看日志文件。

### 这一步的经验

> 以后凡是做 macOS 上的 Python 常驻服务，几乎都建议带上：
> - RunAtLoad
> - KeepAlive
> - 日志路径
> 
> 不然出了问题很难查。

---

## 十四、第一次保存 plist 失败的插曲

第一次 nano 编辑后，文件没有成功保存。后来检查时发现：
```bash
cat ~/Library/LaunchAgents/com.mac.larkws.plist
```

提示文件不存在。

### 这一步说明什么

说明编辑器打开了，不等于文件真的落盘保存了。

### 这一步的经验

> 以后写完 plist 后，不要马上假设成功。
> 
> **要马上执行：**
> ```bash
> ls -l ~/Library/LaunchAgents/com.mac.larkws.plist
> cat ~/Library/LaunchAgents/com.mac.larkws.plist
> ```
> 
> 确认：
> - 文件存在
> - 内容正确

---

## 十五、LaunchAgent 加载与启动过程

执行了：
```bash
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/com.mac.larkws.plist 2>/dev/null
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.mac.larkws.plist
launchctl kickstart -k gui/$(id -u)/com.mac.larkws
```

### 每个命令的含义

| 命令 | 作用 |
|------|------|
| `bootout` | 先卸载已有的旧任务，避免重复加载 |
| `bootstrap` | 把 plist 注册到当前登录用户的 launchd 管理域中 |
| `kickstart -k` | 立即重启/启动这个任务 |

### 这一步的经验

> 以后修改了 plist 或 Python 代码后，常用套路就是：
> - 更新文件
> - `kickstart -k` 重启服务

---

## 十六、如何判断 LaunchAgent 是否真的运行成功

执行：
```bash
launchctl print gui/$(id -u)/com.mac.larkws
```

结果里出现：
- `state = running`
- `type = LaunchAgent`
- `program = /Users/mac/stuse/.venv/bin/python`

并且日志里出现：
```
connected to wss://msg-frontier.feishu.cn/ws/v2...
```

### 这意味着什么

这已经是非常完整的成功证据：
1. ✅ 系统任务加载成功
2. ✅ Python 进程真的在跑
3. ✅ 飞书长连接真的建立成功

### 这一步的经验

> 以后判断"是否成功"，不要靠感觉。
> 
> **看这两类证据：**
> 
> **A. 系统侧**
> `launchctl print ...` 是否显示 `state = running`
> 
> **B. 应用侧**
> 日志里是否出现 `connected to wss://...`
> 
> **两边都成立，才算真正跑通。**

---

## 十七、tail -f 为什么会一直挂着

执行了：
```bash
tail -f /Users/mac/stuse/logs/larkws.out.log
```

这个命令会持续监听日志文件更新，所以终端不会自动结束。

### 这不是故障

只是"实时看日志"的正常行为。

按 `Ctrl + C` 即可退出日志查看，而不会停止后台服务。

### 这一步的经验

> 以后别把"终端一直不返回"直接理解成程序卡死。
> 
> **先看自己是不是用了：**
> - `tail -f`
> - `watch`
> - 长连接进程本身
> - 阻塞型服务

---

## 十八、现在系统已经达到什么状态

**当前状态是：**
- 不需要打开 VS Code
- 登录当前 Mac 账号后，系统会自动启动脚本
- 关闭查看日志的终端不会影响服务
- 关闭 VS Code 不会影响服务
- 只要 Mac 处于开机并登录状态，长连接就能保持

### 但要注意两个限制

**1. 这是"登录后自启动"，不是"开机未登录就运行"**
LaunchAgent 依赖当前用户登录。

**2. Mac 睡眠、断网、关机会影响连接**
这不是飞书问题，是本机常驻方案的天然限制。

---

## 十九、这次过程中非常重要的安全经验

你在对话里把 **App Secret 明文贴出来了**。

这属于敏感凭证，不应继续使用。

### 正确做法是

1. 立即去飞书开放平台重置 Secret
2. 把代码里的旧 Secret 替换成新的
3. 重启服务

### 这一步的经验

> 以后凡是涉及这些内容，**不要明文发出来**：
> - App Secret
> - Access Token
> - Refresh Token
> - API Key
> - 数据库密码
> - SSH 私钥
> 
> **如果已经暴露，处理原则不是"删消息就行"，而是：**
> **立刻轮换凭证。**

---

## 二十、这次完整排障链路的核心经验总结

下面是本次最值得记住的判断链：

| 问题现象 | 真正原因 | 解决方案 |
|----------|----------|----------|
| 安装失败 | Homebrew Python 的外部管理机制 | 用虚拟环境 |
| 飞书后台检测不到长连接 | 本地程序没有真正建立 WebSocket 连接 | 先运行脚本再保存配置 |
| 长连接建立失败 | 本机 SOCKS 代理依赖缺失 | 安装 python-socks |
| VS Code 关了服务就停 | 依赖手动终端运行 | 用 launchd 托管 |
| 不确定是否成功 | 没有双重验证 | 看 launchctl + 日志 |

---

## 二十一、下次如果重新部署，建议直接按这个顺序来

### A. 先确认 Python 环境

```bash
which python3
python3 --version
which pip3
python3 -m pip --version
```

**目的：** 判断是不是 Homebrew Python。

---

### B. 创建虚拟环境并安装依赖

```bash
python3 -m venv /Users/mac/stuse/.venv
source /Users/mac/stuse/.venv/bin/activate
python3 -m pip install -U pip
python3 -m pip install -U lark-oapi
```

如果涉及代理，再补：
```bash
python3 -m pip install "python-socks[asyncio]"
```

---

### C. 单独运行脚本，先验证飞书能连上

```bash
/Users/mac/stuse/.venv/bin/python /Users/mac/stuse/lark_ws_agent.py
```

**目标是看到：**
```
connected to wss://...
```

---

### D. 确认飞书后台能保存长连接

只有本地程序先连上了，飞书后台才可能保存成功。

---

### E. 再配置 macOS 自启动

创建：
```bash
~/Library/LaunchAgents/com.mac.larkws.plist
```

然后执行：
```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.mac.larkws.plist
launchctl kickstart -k gui/$(id -u)/com.mac.larkws
```

---

### F. 用状态和日志双重验证

```bash
launchctl print gui/$(id -u)/com.mac.larkws
tail -n 50 /Users/mac/stuse/logs/larkws.out.log
tail -n 50 /Users/mac/stuse/logs/larkws.err.log
```

---

## 二十二、下次可以直接发给我的"快速求助模板"

你下次直接把下面这段贴给我，我就能很快接手：

```
【飞书长连接部署求助】

我的目标是：
在 macOS 上通过 Python SDK 建立飞书长连接，并通过 launchd 实现登录后自动运行。

当前环境信息：
which python3
python3 --version
which pip3
python3 -m pip --version

当前项目路径：
/Users/mac/stuse

当前虚拟环境路径：
/Users/mac/stuse/.venv

当前脚本路径：
/Users/mac/stuse/lark_ws_agent.py

当前 LaunchAgent 路径：
~/Library/LaunchAgents/com.mac.larkws.plist

我已经做过这些步骤：
1. 创建虚拟环境
2. 安装 lark-oapi
3. 如果有代理则安装 python-socks[asyncio]
4. 单独运行脚本验证飞书连接
5. 创建 LaunchAgent
6. 用 launchctl bootstrap 和 kickstart 启动

请你优先帮我判断我现在卡在哪一层：
- Python 环境层
- pip / 依赖层
- 代理层
- 飞书连接层
- macOS launchd 层
- 事件接收层

我会贴给你以下输出：
launchctl print gui/$(id -u)/com.mac.larkws
tail -n 50 /Users/mac/stuse/logs/larkws.out.log
tail -n 50 /Users/mac/stuse/logs/larkws.err.log
env | grep -i proxy
```

---

## 二十三、最后给你的建议

这份经验文本值得保存，而且下次非常有用。

因为它已经不是单纯"命令记录"，而是一套 **排障逻辑**：

1. 先判断环境
2. 再判断依赖
3. 再判断网络代理
4. 再判断飞书连接
5. 再判断系统托管
6. 最后判断事件是否真的收到

---

**文档版本：** v1.0  
**最后更新：** 2026-03-08  
**维护者：** ClawOps
