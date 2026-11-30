# Google 网页端路线 A（Antigravity 常驻远控）V15.1 实机验收回执

- 日期：2026-11-30（Asia/Shanghai）
- 任务号：`BRIDGE-V151-AGY-WEB-20261130`
- 目标主机：`DESKTOP-4A1EGTM`（Windows 10，`agy.exe 1.5.20`）
- 基线版本核对：发布前核查 `cuiqinggang/codex-private-skills` `main` 分支最新为 V15（提交 `d5a09f7e1326`，Blob SHA `c3fe43bc9885a1b850f412bd5206c8b4373d6036`），本机 `.codex\skills` 与 `.gemini\config\skills` 此前停留在 `V13.0.6`。本轮正式升级并发布为 **V15.1**。

## 部署组件（不修改 Windows 系统代理、FlClash、DNS 或防火墙）

1. **隔离私有线路守护脚本**：`C:\Users\A\AppData\Local\Antigravity-PrivateRoute\launch-remote-control.pyw`
   - 复用已验证的 `Antigravity-PrivateRoute\launch.pyw` 中的 `config_for(port)` 与 `mihomo.exe`，仅对 `agy.exe remote-control serve` 子进程注入本机隔离代理环境变量，并绑定 Windows Job Object（`KILL_ON_JOB_CLOSE`）防止孤儿进程。
   - 单实例互斥锁 `Local\AntigravityRemoteControlDaemon-<USERNAME>`，崩溃自动退避重启（3s → 20s）。
2. **统一运维脚本**：`C:\Users\A\AppData\Local\Antigravity-PrivateRoute\manage-remote-control.py`（支持 `status` / `start` / `stop` / `restart`）。
3. **持久化自启与自愈**：
   - Windows 计划任务：`Antigravity-Web-RemoteControl-RouteA`（`LogonTrigger` 延迟 15 秒 + `TimeTrigger` 每 2 分钟重复检查，`InteractiveToken` / `LeastPrivilege` / `Hidden=true` / `ExecutionTimeLimit=PT0S`）。
   - 注册表双保险：`HKCU\Software\Microsoft\Windows\CurrentVersion\Run\AntigravityCliDaemon` 指向 `pythonw.exe "C:\Users\A\AppData\Local\Antigravity-PrivateRoute\launch-remote-control.pyw"`。
4. **固定网页直达入口**：`https://antigravity.google.com/r/424e387f-c2d7-448e-b4b6-92407d997bb7-v2`

## 实机验收证据

| 验收项 | 结果 | 可核对证据 |
| --- | --- | --- |
| 脱离终端存活 | PASS | `manage-remote-control.py start` 退出后等待 10 秒独立复查 `status` 返回 `healthy: true`（`supervisor_pid=11784`、`agy_pid=25900`、`relay_pid=14032`、`restarts=0`） |
| 官方远控建链 | PASS | `cli-20261130_190402.log` 实录 `Connection status: Connected` 与 `TransportMultiplexer upgraded to authenticated WebRTC DataChannel` |
| 网页免挂载直连执行 | PASS | 在专用浏览器打开 `https://antigravity.google.com/r/424e387f-c2d7-448e-b4b6-92407d997bb7-v2`（会话 `11b83669-39b8-4167-91b5-5db6a0163be8`），零手动上传、零 `@` 挂载、零弹窗点击，47 秒自动完成本地读写与 `hostname.exe` 并回复 `ROUTE_A_WEB_PASS` |
| 独立磁盘回读 | PASS | `C:\Users\A\Documents\DSH-Workspace\antigravity-web-route-a-uat-20261130\receipt-web-direct.txt` 实读 `50 bytes`，内容 `ROUTE_A_WEB_DIRECT_UAT_20261130_OK\|DESKTOP-4A1EGTM`，SHA-256 `d73347183b3cef90099b9f9355bd89cc4b45af85b85881e2540f9c1285cbff11` |
| 真实整机冷重启自愈 | NOT_MEASURED | 计划任务与注册表自启已就位并完成无终端存活验证；整机物理重启后的首次自动建链留待下次自然重启后补记 |
