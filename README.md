<div align="center">

# ClaudeEnvKit · Claude 环境控制台 v3.0

**先免费做 9 项真实防封体检，再一键全绿上线 Claude**

支持 **macOS (Apple Silicon)** · **Windows 10/11 (免安装)** · **Agent 远程 MCP (全平台)**

[![官网与下载站](https://img.shields.io/badge/官网与极速下载站-点击访问-22c55e?style=for-the-badge)](http://3.26.99.84/claude-env/)
[![GitHub Release](https://img.shields.io/badge/Release-v3.0.0-38bdf8?style=for-the-badge)](https://github.com/myxsf/ClaudeEnvKit/releases/latest)
[![QQ群](https://img.shields.io/badge/官方交流与卡密QQ群-1042126832-f59e0b?style=for-the-badge)](#获取专属卡密一卡双通)

</div>

---

## 产品简介

**Claude 环境控制台（ClaudeEnvKit）** 是一套专为 Claude 用户打造的**出口防泄露体检与一键防封配置工具**，全面覆盖 **家庭 Wi-Fi、校园网、手机热点与有线网络**。

- **9 项真实底层体检永久免费**：直接探测本机网络栈、RFC 5389 UDP STUN、上游 DNS 溯源、WebRTC ICE 与 Clash Verge 6 项硬指标，不做假绿灯，且全程**绝不主动请求 `claude.ai` 或 `anthropic.com`**。
- **云端配方动态下发（卡密解锁）**：一键修复 Clash 防泄露规则、全物理网卡防 DNS 污染接管、macOS PF / Windows Defender 防火墙断线防直连保护（原子验收，失败自动回滚绝不锁网）。
- **一卡双通（三端通用）**：同一张 `cek_...` 卡密同时解锁 **macOS 桌面端 + Windows 桌面端 + Agent 远程 MCP 服务**。

---

## 官方下载网站与直链

> **产品官网（支持系统自动识别 + 图文教程）：** http://3.26.99.84/claude-env/

| 版本 | 适用平台 | 体积 | 官网极速下载 | GitHub Release 下载 |
|---|---|---:|---|---|
| **macOS 原生桌面版** | macOS Apple Silicon (M1–M4) | 70 KB | [官网下载](http://3.26.99.84/claude-env/download/ClaudeEnvKit-macOS.zip) | [GitHub 下载](https://github.com/myxsf/ClaudeEnvKit/releases/latest/download/ClaudeEnvKit-macOS.zip) |
| **Windows 免安装版** | Windows 10 / 11（免装 Python） | 28 KB | [官网下载](http://3.26.99.84/claude-env/download/ClaudeEnvKit-Windows.zip) | [GitHub 下载](https://github.com/myxsf/ClaudeEnvKit/releases/latest/download/ClaudeEnvKit-Windows.zip) |
| **Agent 远程 MCP 客户包** | Cursor / Claude Code / Codex / 全平台 | 6 KB | [官网下载](http://3.26.99.84/claude-env/download/claude-env-kit-Agent-MCP.zip) | [GitHub 下载](https://github.com/myxsf/ClaudeEnvKit/releases/latest/download/claude-env-kit-Agent-MCP.zip) |

*(也可以直接在本仓库的 [`downloads/`](./downloads/) 目录或 [Releases](https://github.com/myxsf/ClaudeEnvKit/releases) 页面获取全部压缩包。)*

---

## 快速使用教程

### 一、macOS 使用方法

1. 下载并解压 `ClaudeEnvKit-macOS.zip`，得到 `Claude环境控制台.app`（建议拖到桌面或应用程序目录）。
2. **首次打开未公证放行**（二选一即可）：
   - **方法 A（推荐）**：右键点击 `Claude环境控制台.app` → 选择「打开」→ 在系统弹窗中确认「打开」。
   - **方法 B（终端一行命令）**：
     ```bash
     xattr -cr ~/Downloads/Claude环境控制台.app
     ```
     *(若已拖到桌面，将 `~/Downloads` 改为 `~/Desktop`)*
3. **免费 9 项体检（无需卡密）**：打开 App 后直接点击 **「开始 9 项免费体检」**，约 10 秒即可定位所有泄露与 DNS 污染项。
4. **一键防封配置（卡密解锁）**：点击右上角 **「输入卡密」** 粘贴 `cek_...` 激活后，按提示点击「一键修复 Clash 配置」与「开启 Claude 保护模式（TUN + PF + DNS）」，弹窗输入 Mac 密码或触控 ID 即可全自动完成。

---

### 二、Windows 10 / 11 使用方法

1. 下载并解压 `ClaudeEnvKit-Windows.zip`（**完全免安装，无需 Python 或第三方运行库**）。
2. 双击目录中的 **`启动Claude环境控制台.vbs`**，将自动以独立桌面窗口启动（无黑框）；
   - 若杀毒软件拦截 `.vbs`，直接双击备用的 **`终端模式启动(排障用).bat`** 即可。
3. **免费 9 项体检（无需卡密）**：直接点击 **「开始 9 项免费体检」** 实测全链路环境。
4. **一键防封配置（卡密解锁）**：点击右上角 **「输入卡密」** 激活后，点击「一键开启保护模式」或「接管全网卡系统 DNS」，在 Windows UAC 管理员弹窗点击 **「是」** 即可自动执行（内置外网连通验收，失败自动回滚，绝不锁网）。

---

### 三、Agent 远程 MCP 接入方法（Cursor / Claude Code / Codex 等）

1. 下载并解压 `claude-env-kit-Agent-MCP.zip`。
2. 把解压后的文件夹喂给你的 AI Agent（或按压缩包内 `README.md` 将 MCP 地址 `http://3.26.99.84/claude-env-mcp` 与你的 `Bearer cek_...` 填入 MCP 配置）。
3. 同一张卡密即可在 Windows / macOS / Linux 下驱动 Agent 自动完成环境排查、架构选型与合规核验。

---

## 免费版 vs Pro 卡密版功能对照

| 功能项 | 免费体检版（永久免费） | Pro 卡密版（一卡双通） |
|---|:---:|:---:|
| 1. IPv4 出口与代理端口一致性探测 | ✅ | ✅ |
| 2. IPv6 阻断与核心/规则双栈核查 | ✅ | ✅ |
| 3. 全网卡防 DNS 污染与上游 DNS 泄露实测 | ✅ | ✅ |
| 4. 原生 RFC 5389 UDP / STUN 出口探测 | ✅ | ✅ |
| 5. 内置浏览器 WebRTC ICE 泄露实测 | ✅ | ✅ |
| 6. 系统/浏览器时区与出口所在地对齐检测 | ✅ | ✅ |
| 7. 外网直连连通性测试（Hugging Face / ChatGPT） | ✅ | ✅ |
| 8. Clash Verge 运行期 6 项硬指标审计 + 日志脱敏查看 | ✅ | ✅ |
| 9. 防直连防火墙状态 + 一键打开 `ip.net.coffee/claude/` 终验 | ✅ | ✅ |
| 紧急兜底：一键刷新 DNS 缓存 / 恢复自动 DHCP DNS / 回滚备份 | ✅ | ✅ |
| 云端动态一键修复 Clash 防泄露配置（Fake-IP + DoH + TCP/UDP53 + 防崩回滚） | 🔒 | ✅ |
| 一键接管全部物理网卡系统 DNS（家庭 Wi-Fi / 校园网 / 热点 / 有线通用） | 🔒 | ✅ |
| 一键开启系统级断线防直连防火墙（macOS PF / Windows 防火墙，失败自动回滚） | 🔒 | ✅ |
| 一键切换出口时区与纯英语环境 / 用完一键切回日常直连 | 🔒 | ✅ |
| 同卡解锁 Agent 远程 MCP 自动化配置服务（Win / Mac / Linux） | 🔒 | ✅ |

---

## 获取专属卡密（一卡双通）

- **官方交流与卡密获取 QQ 群**：**`1042126832`**
- **官方宣传与下载网站**：http://3.26.99.84/claude-env/

---

## 常见问题

- **Q：免费体检会不会偷连 `claude.ai` 导致触发风控？**  
  不会。所有探测仅访问公开中立检测端点，绝不触碰 `claude.ai` 或 `anthropic.com`。
- **Q：只在校园网有效吗？家里 Wi-Fi、手机热点、网线能用吗？**  
  全网络通用。工具会自动枚举本机当前活跃的物理网卡（Wi-Fi / 以太网 / USB 热点），统一接管 DNS 并下发防直连规则。
- **Q：开启 PF / Windows 防火墙后会不会把自己锁死断网？**  
  不会。保护模式采用原子化外网 HTTPS 验收，未通过会在数秒内自动撤销规则并恢复 DHCP DNS；软件内同时永久免费提供「恢复自动 DHCP DNS」急救按钮。
