---
name: gpt-windows-execution-bridge
description: 《Windows执行桥》V15.1。统一管理 GPT 网页端（固定 D 通道开机自动接续与 A/B/C 降级）与 Google 网页端路线 A（Antigravity 网页常驻远控直连 Windows，免上传、免挂载、免 60 秒超时），用于已授权 Windows 任务的连接检查、开机自动接续验收、备用通道选择与网页直连执行。
---

# 《Windows执行桥》V15.1

维护修订：V15.1（2026-11-30，Asia/Shanghai）。在 GitHub V15（提交 `d5a09f7e1326`）全部 GPT 通道规则与《D通道开机自动接续》V1.3 基础上，正式合入已实机验收的 **Google 网页端路线 A（Antigravity 网页常驻远控直连 Windows）**，并同步至本机 Codex 与 Antigravity 技能库。

## 一、GPT 网页端：使用已配置的入口（保留 V15 完整规则）

Windows 登录后由原开机任务接续固定入口 **Windows D 20261110-02**。用户发起 Windows 任务时优先直接使用这个入口，并复用该入口返回的工作区。通过各入口已有的正常授权流程访问用户指定的设备和工作区。具体文件、命令和写入操作均受当前任务授权和工具权限约束。

| 顺序 | 已配置入口 |
| --- | --- |
| D | Windows D 20261110-02（固定 `ngrok` HTTPS + OAuth Remote MCP，本机 `127.0.0.1:17677`） |
| A | Remote Desktop Commander |
| B | GPT-Windows-MCP-Bridge |
| C | GitHub Actions 的既有 Windows 自托管 Runner |

D 超过 3 秒未返回时记为软超时。仅在有必要时做一次只读复验。确认连接故障或入口不可用后，按 A、B、C 顺序检查已配置的入口，首个通过只读验证的入口用于接续。命令执行中的错误按业务错误处理。授权、范围或工具安全校验明确拒绝时，保留回执并停止该操作，由用户通过原入口处理。禁止为完成同一操作换通道规避拒绝。

已经受理或结果未知的写入、启动或提交先只读核对状态。确认未执行后，才在原授权范围内从未完成处接续。

## 二、Google 网页端路线 A：Antigravity 常驻远控直连 Windows（V15.1 新增）

在 Google 网页端需要“免手动上传文件、免每次 `@` 挂载、无 60 秒 HTTP 网关超时、直接读写本机硬盘并执行本地任务”时，默认采用 **路线 A（Antigravity 官方网页远控）**：

- **固定网页直达入口**：`https://antigravity.google.com/r/424e387f-c2d7-448e-b4b6-92407d997bb7-v2`（实例名：`DESKTOP-4A1EGTM`；同账号 Google 登录，经认证 WebRTC DataChannel 直连本机）。
- **本机常驻守护（零黑窗、关终端不断连、开机自启）**：
  - Windows 计划任务：`Antigravity-Web-RemoteControl-RouteA`（登录后 15 秒自启 + 每 2 分钟自愈检查，LeastPrivilege InteractiveToken，无管理员弹窗）并保留 `HKCU\...\Run\AntigravityCliDaemon` 双保险。
  - 守护进程：`C:\Users\A\AppData\Local\Antigravity-PrivateRoute\launch-remote-control.pyw`，复用已验 `Antigravity-PrivateRoute\launch.pyw` 的 `config_for(port)` 与 `mihomo.exe`，仅为 `agy.exe remote-control serve` 子进程提供隔离本机代理端口，**严禁改动 Windows 系统代理、FlClash、DNS 或防火墙**。
  - 运维管理命令：
    - 查状态：`python C:\Users\A\AppData\Local\Antigravity-PrivateRoute\manage-remote-control.py status`
    - 启动/自愈：`python C:\Users\A\AppData\Local\Antigravity-PrivateRoute\manage-remote-control.py start`
    - 重启：`python C:\Users\A\AppData\Local\Antigravity-PrivateRoute\manage-remote-control.py restart`
    - 停止：`python C:\Users\A\AppData\Local\Antigravity-PrivateRoute\manage-remote-control.py stop`
- **权限与项目边界**：
  - 沿用 `%USERPROFILE%\.gemini\antigravity-cli\settings.json` 的 `toolPermission: always-proceed`、`allowNonWorkspaceAccess: true` 与 Windows 系统目录/代理拒绝红线。
  - 普通本机文件读写与终端执行在任意已授权工作区开箱可用；若需在网页端调用**项目级自定义 MCP 服务器**，须使用 `agy --new-project` 登记具名项目（避免 `default-cli-project` 限制）。
  - 多步骤交付或长流程任务仍统一通过 `orca_task_run.py` 接入 Orca（`http://127.0.0.1:18766/`）实时观察与独立签收。
- **2026-11-30 实机验收结果**：详见 [Google 网页端路线 A 实机验收回执](references/google-web-route-a-v15_1-20261130.md)（网页直发任务免挂载读写本地文件并执行 `hostname.exe`，47 秒内自动回复 `ROUTE_A_WEB_PASS`，独立磁盘回读一致；真实整机重启后的冷启自愈待首次整机重启后补记）。

## 三、开机后验收

1. **GPT 固定 D 通道验收**：用户登录后发来验收提示，直接用固定 D 打开既有探针工作区 `C:/AI/DevSpace-Benchmark-20261031/fixture`，读取 `channel-probe.txt`，运行只读命令 `hostname.exe`。首次探测读到 `D_CHANNEL_PROBE_R6_OK`、`DESKTOP-4A1EGTM` 和退出码 `0`，且全程无需手工重连、重新授权或启动服务，即登记自动接续通过。
2. **Google 网页路线 A 验收**：先核对 `manage-remote-control.py status` 返回 `healthy: true`（`supervisor_alive` / `agy_alive` / `relay_alive` 全为 `true`），打开 `https://antigravity.google.com/r/424e387f-c2d7-448e-b4b6-92407d997bb7-v2`，在隔离目录执行一次免上传、免 `@` 的只读/写入与 `hostname.exe` 探针，并从 Windows 磁盘独立回读哈希确认一致。
3. 用户要求验收某次整机重启时，另核对 Windows 启动时间和内核启动事件。用户明确要求先取调用前证据时，先记录该证据，再开始探测。

## 四、现有自动恢复与提醒

保留 V14 已部署的登录任务、每两分钟健康检查、`ngrok` 自动重连和持续故障声音提醒，并并行运行路线 A 的 `Antigravity-Web-RemoteControl-RouteA`（每两分钟健康拉起 + 子进程崩溃退避重启）。连接排查先读健康记录和任务回执。此技能的日常流程只使用既有入口，任何认证、权限、计划任务、系统或网络配置的变更都由相应的管理流程处理。

- GPT 固定 D 通道：2026-11-12 固定入口首次探测已通过（内核启动时间 2026-11-02 20:05:17，验收结果为自动接续可用）。
- Google 网页路线 A：2026-11-30 常驻守护存活、认证 WebRTC DataChannel 建链与网页免挂载执行验收 `PASS`。

开机接续配置的原始说明见 [《D通道开机自动接续》V1.3](https://chatgpt.com/skills?skill_id=6af2d7161e2881918ee244361faebe9d)。

## 原版资料与验收证据

- [V1.3 原文及配套文件](references/d-channel-boot-autoconnect-v1_3/SKILL.md)按原样存档，作为既有部署证据。执行本版日常流程时以上述授权与降级规则为准。
- [V14 提醒部署与验收](references/connection-alert-v1_5.md)
- [固定 D 断线与自动恢复记录](references/D-Fixed-Channel-Incident-20261110-2225.md)
- [Google 网页端路线 A（Antigravity 常驻远控）V15.1 实机验收回执](references/google-web-route-a-v15_1-20261130.md)
