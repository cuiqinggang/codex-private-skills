---
name: windows-cpu-resource-alert-and-cleanup
version: "1.7.0"
description: Windows 本机 CPU 与内存极速无人化自动维护技能包（V1.7.0 正式生产版，割接基线 win-v17-d9120f2b6b1b）。融合 V1.6.1 默认拒绝硬门禁、V1.5 复发归因与 RC3 N1–N4 Win32 连接件：内置 NtQuerySystemInformation(5) 单次内核快照（~6 ms、零句柄风暴）、approved_targets 防 TOCTOU 越界杀、零 psutil 真单柄 GetProcessTimes(hproc) 身份核验、按容器 ID 绑定清理（严禁全局批量清空全部已停止容器）、N1 动作账本断点恢复门禁（BLOCKED_PENDING_RECONCILE）、极低自耗哨兵（自身稳态 CPU < 0.5%、RAM < 50MB）与 SHA-256 双校验一键回滚（Rollback-WinV17-Worktree.ps1）。
---

# Windows CPU 与内存资源自动维护技能包（V1.7.0 正式生产版）

- **版本演进**：
  - V1.3（`Watch-ResourceAlert-V13.py` 95%/90% 红色常驻告警条 + 高开销观察者标记）
  - → V1.4（5 步穿透排障、高频计划任务断根禁用、超长单页面关闭减负准则）
  - → V1.5（`Watch-ResourceAlert-V15.py` 持久化复发记录、8 类根因智能归因与高频复发托盘提醒、Docker 僵尸清零、SearchIndexer 索引排除、取消 25% 静置硬门槛改为 15 秒实测前后对比）
  - → **V1.6.1（2026-12-02 误杀二次复盘收口 · 可执行租约与默认拒绝硬门禁）**：
    - 吸收 2026-12-02 `03:11:59` 清理误杀 `agy.exe (PID=20452)` 及二次交叉终审意见：**彻底废除“2 秒 CPU 增量近 0”和“窗口实例数量（1 个 vs ≥2 个）”等一切启发式猜测判据**；
    - 落地真实可执行硬门禁脚本 **`C:\AI\Windows-CPU-Alert\scripts\Test-ProcessKillGuard.ps1`** 与轻量本地租约目录 **`C:\AI\Active-Task-Leases\*.lease.json`**：
      1. **默认拒绝（Default-Deny）**：租约缺失、JSON 损坏、字段不明或未显式授权时，一律默认保护；
      2. **租约过期仅触发核查**：心跳过期返回 `HOLD_EXPIRED_LEASE_INSPECT_ONLY`（退出码 `3`），**绝不直接授权自动强杀**；
      3. **进程启动时间校验（防 PID 复用）**：强制比对 `CreationDate` 时间戳，防止旧 PID 复用误杀；
      4. **交互式 CLI 默认保护**：无论全机有几个 `agy.exe`/`codex.exe`/`claude.exe`，无当次明确授权与门禁放行严禁自动强杀；
    - 保留 V1.5 完整哨兵与原版文档备份 `SKILL.v1.5.backup-20261202.md`。
  - → **V1.7.0（2026-12-03 RC3 正式生产割接 · 基线 `win-v17-d9120f2b6b1b` · 极速内核采样 · N1–N4 连接件收口 · 可验证一键回滚）**：
    1. **毫秒级进程内硬门禁 & 防 TOCTOU 越界杀（`resource_guard_v17.py`）**：彻底封堵 V1.5 哨兵与脚本裸调 `proc.terminate()`/`taskkill /T /F` 漏洞；`evaluate_kill_guard` 输出锁定集合 `approved_targets`（默认 `kill_tree=False`），执行期如遇预检后新派生子进程必须重新预检，受保护子进程立即阻断（`DENY_DESCENDANT_PROTECTED`）；同步补齐 `ngrok.exe` 与 `Watch-ResourceAlert-V*.py` 白名单及原子审计落盘；
    2. **N1–N4 Win32 核心连接件套件（`C:\AI\Windows-CPU-Alert\v17_connectors\`）**：
       - **N1（`n1_durable_action_reconciler.py`）**：动作账本（`n1-action-journal.jsonl`）幂等对账器，使用 `OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION | SYNCHRONIZE)` + `WaitForSingleObject(h, 0)` 判死（含父句柄未释放的僵尸进程）+ `GetProcessTimes(h)['CreationTime']` 0.05 秒校验；已接入 `Maintain-Resources-V17.py` 入口与结单前双重门禁，若存在未消解 `PENDING` 强制返回 `BLOCKED_PENDING_RECONCILE`（退出码 `5`），禁止结单或重发；
       - **N2（`n2_job_object_sandbox.py`）**：Win32 Job Object（`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`，禁用 `BREAKAWAY`）隔离沙箱，通过正常退出、关句柄原子回收父子进程树、阻断 `CREATE_BREAKAWAY_FROM_JOB` 三路径实机核验；
       - **N3（`n3_single_handle_stop.py`）**：零 `psutil` 依赖的纯 Win32 单句柄停进程执行器；缺失 `expected_create_time` 直接 fail-closed 拒杀（`DENY_MISSING_EXPECTED_IDENTITY`），从同一操作句柄 `hproc` 读取 `GetProcessTimes(hproc)['CreationTime']` 做 0.05 秒严格校验，校验通过后 `TerminateProcess` + `WaitForSingleObject(WAIT_OBJECT_0)` 并记录 `PENDING -> COMPLETED_ACK`；
       - **N4（`n4_entry_convergence_manifest.json`）**：登记 7 个生产原文件与收口后 SHA-256、计划任务切换状态及备份目录 `C:\AI\Windows-CPU-Alert\backup_pre_v17_cutover_20261203`；
    3. **极速内核采样与按 ID 绑定维护引擎（`Maintain-Resources-V17.py`）**：用单次 Win32 系统调用 `ntdll.NtQuerySystemInformation(SystemProcessInformation=5)` 替代全机 `psutil.process_iter` 句柄风暴（单次全机快照约 6 ms，常规维护 ~610 ms / `--fast` ~400 ms / 自耗 CPU 15–47 ms，较旧基线提速 ~78%）；修复 `--fast` 高负载回退重扫倒挂；彻底废除全局无差别清理全部已停止容器的做法，改为 `docker inspect` 逐项核验后按单个容器 ID 执行 `docker rm -- <id>`；保留 `S1_SNAPSHOT → S2_REAP_COMPLETED_LEASES → S3_GUARDED_CLEANUP → S4_SYSTEM_HYGIENE → S5_VERIFY_AND_REPORT` 断点续跑（`--resume`）；
    4. **暴涨暴跌防抖 + 内存骤降感知 + 极低自耗哨兵（`Watch-ResourceAlert-V17.py`）**：现役计划任务 `DSH Windows CPU 90 Alert` 唯一入口；1 秒轻采样 + 10 秒滑窗计算 `cpu_ewma`、峰谷波动率与 5 秒内存骤降（`>= 1200 MiB`），四级状态机（`NORMAL → SPIKE_DAMPING → FAST_CLEAN → RED_ALERT`）2–3 秒响应并自动写入 `LATEST-ALERT-ADVISORY.md` 与 `recurrence-history.jsonl`；内置自耗预算护栏（`BELOW_NORMAL` 优先级 + 自身 CPU > 2% 自动退避采样间隔 + 无租约 O(1) 跳过），实测常驻稳态 CPU 约 **0.36%**、RAM 约 **39–42 MB**；
    5. **完工自动回收（Completed-Lease Reaper）**：每 15 秒无租约 O(1) 巡检 `C:\AI\Active-Task-Leases\*.lease.json`，仅对终态（`COMPLETED_SETTLED` / `CANCELLED_CLEAN` / `RETIRED_VERIFIED`）且指纹一致的残留进程经硬门禁 + N3 回收，并归档旧租约至 `archived/`；
    6. **可执行 SHA-256 双校验一键回滚（`Rollback-WinV17-Worktree.ps1`）**：配套备份包 `C:\AI\Windows-CPU-Alert\backup_pre_v17_cutover_20261203`（含 `rollback-manifest.json` 7 文件指纹与 `Task-pre-v17-backup.xml`），支持 `-DryRun` 预演与一键回切 V15，同时保留 `SKILL.v1.5.backup-20261202.md`、`SKILL.v1.6.1.backup-20261202.md` 与 `SKILL.v1.7-pre-cutover.backup-20261203.md`；
    7. **4 核主机复测与索引排除沿用 V1.5 成果**：保留高频目录 Windows Search COM 排除脚本（`Exclude-HighWriteDirsFromSearch.ps1`）、Startup 可逆备份 SOP 与 4 核共享 Temporal 减负规范；沿用“取消 15 秒背景 CPU ≤ 25% 硬门槛，改为强制执行 15 秒实测前后对比汇报”口径。
- **核心原则**：不盲杀、不断网、不误伤当前交互与核心底座、不原地篡改已冻结资产；先用证据穿透定位真凶，再做“进程 + 计划任务 + Startup + 索引/容器”分层治理并实测复核。

## 1. 安全红线白名单（清理全程绝对禁碰）
1. **Windows 系统核心进程**：`System`、`csrss`、`wininit`、`services`、`lsass`、`svchost`、`dwm`、`explorer` 等。
2. **网络代理生命线与自动维护（V2.3）**：`FlClash` / `FlClashCore` / `Mihomo`，以及《自动代理网络健康维护》V2.3 现役单实例进程：`proxy-report-candidate\gui-candidate\runner.py`（自启 `Startup\ProxyHealthRecovery.vbs`）与 `proxy-report-candidate\Show-Report.ps1`（自启 `Startup\ProxyHealthReport.vbs`）。
3. **本机连接桥与自愈任务**：DevSpace `17677`（`start-connector-fixed.cjs`）+ `ngrok`、`GPT-Windows-Bridge-B`（含 `Startup\GPT-Windows-MCP-Login-Recovery.silent.vbs`）、`GPT-DesktopCommander-Remote-Autostart.cmd.silent.vbs` 及计划任务 `GPT-DevSpace-D-AutoConnect-V13`、`GPT-Windows-Tunnel-Recovery-v1`。
4. **工作流持久化底座**：Docker（`Startup\Docker-Quiet-Autostart.vbs`）+ 运行中的核心容器（`per-temporal`、`per-temporal-postgres`、`per-litellm`、`per-temporal-ui`）+ `Temporal 7233`。
5. **唯一常驻资源哨兵**：`Watch-ResourceAlert-V17.py`（计划任务 `DSH Windows CPU 90 Alert`；已收敛无裸杀的 `Watch-ResourceAlert-V15.py` 与割接前原版备份留存于 `C:\AI\Windows-CPU-Alert\backup_pre_v17_cutover_20261203` 供一键回切）。
6. **用户前台会话、主控 CLI 与活跃任务（V1.6.1 租约 + 默认拒绝可执行硬门禁）**：
   - 个人日常 Chrome 窗口；排查 `9223`（`shared-mcp`）浏览器时严禁直接杀掉用户当前正在对话的渲染进程。
   - **禁止使用“2 秒 CPU 增量近 0”或“窗口实例数量（单实例 vs 多实例）”作为强杀判据**：多实例可能都在执行有效任务，单实例等待后台脱离任务时 CPU 增量本就接近 0。
   - **强制唯一可执行清理入口（禁止裸调 `taskkill` / `Stop-Process` / `.terminate()` / `.kill()`）**：
     - PowerShell / 外部脚本终止进程**必须统一通过 `C:\AI\Windows-CPU-Alert\scripts\Invoke-GuardedProcessStop.ps1 -TargetPid <PID> [-ExpectedCreateTimeEpoch <epoch>]`** 执行（内部硬编码调用 `Test-ProcessKillGuard.ps1`，放行后路由至 `v17_connectors\n3_single_handle_stop.py` 真单柄停止，无 `taskkill` 且不提供 `-Force`/`-SkipGuard`）；
     - Python 进程内终止**必须统一通过 `resource_guard_v17.guarded_stop_process(...)`**（默认 `kill_tree=False`，仅处置预检锁定集合 `approved_targets`，遇新增子进程强制复检并路由至 N3 单柄执行，记账至 `n1-action-journal.jsonl` 与 `kill-guard-audit.jsonl`）：
     1. 命中活跃租约（`C:\AI\Active-Task-Leases\*.lease.json`）→ `DENY_ACTIVE_LEASE`（禁止）；
     2. 租约心跳过期 → `HOLD_EXPIRED_LEASE_INSPECT_ONLY`（退出码 `3`，**仅触发核查，绝不自动强杀**）；
     3. 租约目录缺失、JSON 损坏或字段不明 → `DENY_*_DEFAULT_PROTECT`（默认保护）；
     4. 目标 PID 缺失预期身份或同一 `hproc` 句柄读取的 `GetProcessTimes(hproc)['CreationTime']` 偏差超过 0.05 秒 → `DENY_MISSING_EXPECTED_IDENTITY` / `DENY_PID_REUSE_MISMATCH`（防 PID 复用误杀）；
     5. `agy.exe` / `codex.exe` / `claude.exe` / `Antigravity.exe` 默认拒绝强杀，必须经当次显式确认且通过租约校验。

## 2. 穿透诊断步骤（抓出 100% CPU 与“幽灵 CPU”真凶）
1. **先读预警现场与复发台账**：
   - 直接读取 `C:\AI\Windows-CPU-Alert\latest.json`、`C:\AI\Windows-CPU-Alert\resource-diagnosis.json`、`C:\AI\Windows-CPU-Alert\LATEST-ALERT-ADVISORY.md` 与 `C:\AI\Windows-CPU-Alert\recurrence-history.jsonl`（最新 10 条），先确认是 **CPU 满载** 还是 **内存吃紧**，以及过去 24 小时内是否同一根因反复出现（`highFrequencyRecurrence`）。
2. **进程瞬时差分 + 整机总 CPU 对账**：
   - 对全机进程做 5~15 秒 `ΔCPU / 秒 / 逻辑核数 × 100` 采样，同步采集 `\Processor(_Total)\% Processor Time`。
   - 若 `整机总 CPU - 常驻进程累计 CPU > 15%`，必存在短命进程反复冷启动（“幽灵 CPU”）。
   - **短命进程实名抓拍法**：连续 5 次（间隔 1 秒）抓取 `CreationDate > Now - 25s` 的 `Win32_Process` 及完整 `CommandLine`，直接锁定每秒冷启动的子进程链（例如每单冷启 `temporal.exe server start-dev`、高频 `python.exe` / `conhost.exe`、或新开 `agy.exe` 头 20 秒的 14 个 MCP 冷启动）。
3. **长期高耗系统服务与容器排查**：
   - 按开机以来累计 CPU 秒数（`KernelModeTime + UserModeTime`）排序，重点核查：
     - `SearchIndexer.exe`：若累计达数小时，检查 Windows Search 索引范围是否包含了高频写入日志/测试目录；
     - `MsMpEng.exe`：高频新建短命进程与 SQLite 写入会触发 Defender 实时扫描飙升；
     - `vmmem` / `com.docker.backend.exe` / `Docker Desktop.exe`：检查 `docker ps -a --filter status=exited` 是否堆积了大量历史已退出容器（`Docker Desktop` 前端会周期性跑 `docker stats --all`，逐一轮询所有已退出容器）。
4. **浏览器高 CPU 内部归因（防误杀）**：
   - 对 `127.0.0.1:9223` 通过 CDP `/json/list` 与 `Performance.getMetrics` 锁定具体标签页。
5. **高频计划任务与 Startup 自启双层扫描**：
   - 扫描根路径 `\` 下 `State != Disabled` 且触发器为 `PT1M / PT2M / PT3M / PT5M` 的历史任务；
   - 同步核对 `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup` 下每个 `.vbs` / `.lnk` 的真实目标脚本（只移动已退役历史项，不动白名单）。

## 3. 分层治理 SOP（可逆、零误伤、可复现）
1. **第一层：禁用高频空转或旧基准历史计划任务（仅 `Disable-ScheduledTask`，不删定义）**：
   - 历史清单：`Hermes8642SilentHealthCheck`、`Polsia-Codex-Mother-Continue`、`OMP-Browser-Delivery-Resume-V1`、`OMP-Formal-MCP-Logon-V3`、`GSB-V13-Reconcile-3min`、`GSB-V13-Reconcile-AtLogon`、`GSB-V151-RELIABILITY-RECOVER`、`StrongBackup-V1.1-Reconcile`、`Antigravity-Web-RemoteControl-RouteA`、`AIORG-PublicWeb-Origin`、`AIORG-PublicWeb-Tunnel`、`ObscuraStableReleaseAck`。
2. **第二层：Startup 历史遗留项可逆移出 + 清理残留进程树**：
   - 将确认已退役的 Startup 项移入带日期的备份目录（如 `C:\AI\Startup-Disabled-Backup-YYYYMMDD\`），禁止直接永久删除：
     - 典型已退役项：`Polsia V5 全流程状态服务.lnk`、`Codex_SystemEvolution_24h.vbs`、`CodexBootCleanup.vbs`、`GPT-ChatGPT-Persistent-Browser.cmd.silent.vbs`、`ChatGPT-Continuity.cmd.silent.vbs`、`GPT-LTMVH-Recovery-Request-Watchdog.cmd.silent.vbs`、`GPT-LTMVH-Recovery-Watchdog.cmd.silent.vbs`。
   - 同步结束其对应常驻残留进程树（如 `LTMVH-Recovery\Recovery-Request-Watchdog.ps1`、`ChatGPT-Persistent-Browser-Watchdog.js`、`endurance_observer.py`）。
   - **可疑残留进程与 CLI 子树（强制统一走 `Invoke-GuardedProcessStop.ps1`）**：禁止直接裸调 `taskkill /T /F` 或 `Stop-Process`；必须统一调用 `Invoke-GuardedProcessStop.ps1 -TargetPid <pid> -ExpectedCreateTimeEpoch <epoch>`，由脚本内部强制经 `Test-ProcessKillGuard.ps1` 校验放行后才执行终止；若返回 `HOLD_INSPECT_ONLY`（rc=3）或 `BLOCKED_BY_GUARD`（rc=2）一律转只读核查。
   - 严禁在筛选进程命令行并结束时匹配到当前执行清理脚本的 `pwsh.exe` 自身（过滤 `$_.ProcessId -ne $PID`）。
3. **第三层：按容器 ID 绑定清理已核准的已退出一次性容器（严禁全局批量清理）**：
   - **绝对禁令**：严禁执行无容器 ID 绑定的全局批量清理命令（会无差别删除全部已停止但可能需要恢复或排查的容器）；
   - 先核对 `docker ps -q`（运行中）与 `docker ps -a --filter status=exited -q`（已退出）清单，再对候选容器执行 `docker inspect <id...>` 逐个核验：
     1. 状态确为 `exited` 且 `Running == false`；
     2. 名称与镜像均不含核心基础设施关键词（`temporal`、`postgres`/`postgresql`、`mysql`/`mariadb`、`redis`、`elastic`、`flclash`、`mihomo`、`ngrok`、`devspace`、`orca`、`openclaw`、`hermes`）；
     3. 未被 `C:\AI\Active-Task-Leases\*.lease.json` 活跃租约引用，且未标记 `com.dsh.needs_recovery=true`；
     4. 显式携带独占结算标签 `com.dsh.disposable=true` 与 `com.dsh.settled=true`（或经人工当次逐 ID 确认）；
   - 仅对逐一核准的容器 ID 执行 `docker rm -- <container_id>`，并复核全部运行中核心容器与未核准容器零变动。
4. **第四层：将高频写入日志/测试目录排除出 Windows Search 实时索引**：
   - 直接执行可复用脚本（通过官方 `ISearchCrawlScopeManager.AddUserScopeRule` COM API 生效，**无需管理员提权**）：
     ```powershell
     & "C:\Program Files\PowerShell\7\pwsh.exe" -NoLogo -NoProfile -File "C:\AI\Windows-CPU-Alert\scripts\Exclude-HighWriteDirsFromSearch.ps1"
     ```
   - 默认排除并验证以下三个高频写入目录均为 `afterIncluded=0`：
     - `C:\Users\A\Documents\DSH-Workspace\`
     - `C:\Users\A\Documents\Codex\`
     - `C:\AI\`

## 4. 4 核主机压测/浸泡与超长页面减负准则
1. **复用常驻 Temporal + 进程内执行 + 并发 1~2（消除每单冷启 100% 满载）**：
   - 在 4 逻辑核主机（如 `i5-3570`）上，严禁以高并发（`≥ 3`）对每单重复冷启动 `temporal.exe server start-dev`（每单 136MB + SQLite 初始化）或每 0.5 秒冷启子进程轮询 `status`。
   - **标准隔离复用入口**（只读加载 V4 冻结 `pi_durable.py` 与 `durable_pi_runtime.py`，零修改冻结资产）：
     - 单单包装器：`C:\Users\A\Documents\DSH-Workspace\enhanced-pi-v5.2.5-shared-temporal\scripts\pi_durable_shared_temporal.py`（默认连接常驻 `127.0.0.1:7233`，进程内直接运行 Temporal Client & Worker，0 次冷启 `temporal.exe` 与轮询子进程）。
     - 批量/浸泡驱动：`C:\Users\A\Documents\DSH-Workspace\enhanced-pi-v5.2.5-shared-temporal\scripts\driver_shared_temporal.py`（默认 `--concurrency 2`，4 核机自动安全钳制在 `1~2`，支持 `--concurrency 1` 更低负载）。
2. **超长单页面运行减负**：
   - 单个累积至 3 万~5 万+ DOM 节点的 AI 对话网页可单独吃掉 30%~37% 整机 CPU；启动重负载任务前关闭或最小化超长网页，验收时新开干净短窗口。

## 5. 清理后复测与验收标准（V1.7.0 正式生产口径）
1. **已取消旧限制**：原 V1.4 的“15 秒静置背景 CPU ≤ 25%”硬门槛**已由用户明确取消**，不再作为阻断/失败条件；**但清理与优化后必须执行真实复测并如实给出前后对比数据**。
2. **必查验收项**：
   - 经逐 ID 核准的可回收一次性容器已清理且核心/未结算容器零误删，目标退役残留进程数 `= 0`；
   - N1 动作账本（`C:\AI\Windows-CPU-Alert\n1-action-journal.jsonl`）未决 `PENDING` 条目数为 `0`（若存在未决条目，`Maintain-Resources-V17.py` 必须阻断返回 `BLOCKED_PENDING_RECONCILE` / 退出码 `5`）；
   - 高频写入目录（`DSH-Workspace`、`Codex`、`C:\AI`）Windows Search 索引状态全部验证为 `IncludedInCrawlScope = 0`；
   - 保护红线全在线：`FlClash`/`Mihomo` 在线、`proxy-report-candidate\gui-candidate\runner.py` 与 `Show-Report.ps1` 在线、`17677` 与 `ngrok` 在线、`7233` 监听正常、`Watch-ResourceAlert-V17.py` 唯一常驻在线（`latest.json` 中 `version == "1.7"`、`pid` 与运行中 `pythonw.exe` 一致、`monitor-error.log` 不存在且哨兵自身稳态 CPU `< 0.5%`、RAM `< 50 MB`）、Docker 运行中核心容器数不变；
   - 执行一次纯净的 **15 秒稳态复测**（优先使用 `Maintain-Resources-V17.py` 内置 `NtQuerySystemInformation(5)` 快照原语，确认无新开 `agy.exe` 头 20 秒冷启干扰），记录并汇报：15 秒 CPU 均值/最小/峰值、常驻归因 CPU、短命幽灵缺口、可用物理内存、哨兵自身 CPU/RAM 与 Top 进程清单；
   - 如涉及压测优化，额外实测 `ephemeral_temporal_dev_spawned = 0` 且所有测试订单 `PASS`、`failed = 0`。

## 6. 恢复参考（全部操作可逆）
- **一键回滚 V1.7.0 至割接前 V1.5（SHA-256 双校验 + 计划任务 XML 还原）**：
  - 备份包路径：`C:\AI\Windows-CPU-Alert\backup_pre_v17_cutover_20261203`（含 `rollback-manifest.json` 7 文件指纹与 `Task-pre-v17-backup.xml`）。
  - 零写入退路预演（校验备份完整性与 XML 合法性）：
    ```powershell
    & 'C:\Program Files\PowerShell\7\pwsh.exe' -NoLogo -NoProfile -ExecutionPolicy Bypass `
      -File 'C:\AI\Windows-CPU-Alert\Rollback-WinV17-Worktree.ps1' `
      -BackupDir 'C:\AI\Windows-CPU-Alert\backup_pre_v17_cutover_20261203' `
      -TargetDir 'C:\AI\Windows-CPU-Alert' `
      -DryRun
    ```
  - 异常时一键实弹回切 V15（原子恢复 7 个原文件、恢复后二次校验 SHA-256、重新注册并启动 V15 计划任务）：
    ```powershell
    & 'C:\Program Files\PowerShell\7\pwsh.exe' -NoLogo -NoProfile -ExecutionPolicy Bypass `
      -File 'C:\AI\Windows-CPU-Alert\Rollback-WinV17-Worktree.ps1' `
      -BackupDir 'C:\AI\Windows-CPU-Alert\backup_pre_v17_cutover_20261203' `
      -TargetDir 'C:\AI\Windows-CPU-Alert'
    ```
- 恢复已禁用计划任务：
  ```powershell
  Enable-ScheduledTask -TaskName '<任务名>'
  ```
- 恢复已移出 Startup 的自启项：将 `C:\AI\Startup-Disabled-Backup-<YYYYMMDD>\` 中对应文件移回 `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\` 即可。
- 恢复 Windows Search 某目录索引：通过“控制面板 → 索引选项 → 修改”重新勾选即可。
- 历史归档回滚至 V1.3：导入 `C:\AI\Windows-CPU-Alert\Task-before-v15-20261201.xml` 可恢复更早的 `Watch-ResourceAlert-V13.py` 计划任务；历史文档备份留存于 `SKILL.v1.5.backup-20261202.md`、`SKILL.v1.6.1.backup-20261202.md`、`SKILL.v1.7-pre-cutover.backup-20261203.md`。
