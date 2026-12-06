# AGENTS.md — ESP32 Web Flasher 接手指引

给下一个接手的 AI/工程师：**先读 `PROGRESS.md`**（进度总览）与 **`docs/progress/decisions.md`**（关键决策与坑），本文只讲纪律和入口。需求与设计的原文以 `docs/REQUIREMENTS.md` / `docs/docs/DESIGN.md` 为准，不要凭记忆重写。

## 快速入口

> 文档组织：`docs/` 现行文档 · `docs/archive/` 开发过程历史 · `docs/research/` 专题调研 · 根目录仅 README/AGENTS/PROGRESS。

| 要做什么 | 入口 |
|---|---|
| 了解当前进度 / 下一步 | `PROGRESS.md`（总览） |
| 变更日志 / 决策坑 / 代码结构 | `docs/progress/`（changelog · decisions · structure） |
| **方案总览 / 快速开始** | `README.md` |
| **使用手册（操作者）** | `docs/USER-GUIDE.md` |
| 验收标准（F-xx） | `docs/REQUIREMENTS.md` §2 |
| 架构与状态机定义 | `docs/docs/DESIGN.md` §3–§4 |
| v1.5 固件库设计 | `docs/FIRMWARE-REGISTRY.md` |
| **OTA 三端契约 / 独立页** | `docs/ota.md`（契约）· `public/ota/`（页面）· `/OTA`（线上，描述符 `/ota.json`） |
| **设备端接入（设备在另一台电脑）** | `docs/DEVICE-OTA.md`（设备端唯一入口）· `tools/device-sim/`（模拟器，无硬件可联调） |
| **余额网关（MiMo 控制台 → /summary）** | `tools/balance_gateway/README.md`（自包含，未挂公网；`config.json`/`session.json` 已 gitignore） |
| 部署 / 运维 | `docs/DEPLOY.md`（含本机快速路径）+ `docs/docs/SERVER.md` |
| **个人 AI 资产目录（submodule）** | `vendor/agent-assets/`（私有仓库 `OULIHONG1999/agent-assets`，README 是使用入口 / DEVELOP.md 是开发手册；**私有子模块需授权才能克隆**） |
| 为什么选这条路线 | `docs/research/esp32-web-flash/REPORT.md` |
| 历史路线/选型存档 | `docs/archive/README.md`（EXECUTION-PLAN 等） |

## 命令（本机 Node 不在 PATH）

```powershell
& $env:MIMO_NODE $env:MIMO_NPM install
& $env:MIMO_NODE $env:MIMO_NPM test          # Vitest，提交前必须全绿
& $env:MIMO_NODE $env:MIMO_NPM run build     # vue-tsc --noEmit + vite build，必须过
& $env:MIMO_NODE $env:MIMO_NPM run dev      # 简单场景可用；完整启动配方（MIMO_ELECTRON_NODE_HOST 坑）见 PROGRESS.md「关键决策 4」
```

## 硬性纪律

1. **esptool-js 只升不改**：锁 `0.7.0`；`typescript` 锁 `5.9`（TS7 会砸 vue-tsc，见 PROGRESS 坑1）。
2. **分层**：`esptool-js` 的 import 只允许出现在 `src/glue/`；`src/core/` 不得引用任何浏览器 API 或 esptool（这是可单测性的根基）。
3. **改状态机迁移表**（`src/core/device.ts` 的 `TRANSITIONS`/`ALLOWED`，方向1 设备常驻模型）必须同步：`docs/DESIGN.md` §4.1 + `tests/device.test.ts`。
4. **改错误文案/分类**同步 `docs/DESIGN.md` §4.4 与 `tests/errors.test.ts`。
5. 提交信息用中文，正文引用对应 `F-xx` 验收项。
6. 实机相关改动（T4+）不能只靠单测：在 `PROGRESS.md` 记录人工清单执行结果。
7. 不做的事（见 REQUIREMENTS）：读取备份、ELF 转换、espefuse/espsecure、多用户鉴权、Safari 支持。（串口监视已入 v1：F-16，**2026-10-02 起默认关闭、手动 ▶ 开始**；独立日志窗口已移除。）
8. **日志渲染纪律**（实测洪峰卡页教训）：LogEntry 必须带 `seq` 作稳定 key；批量 flush（120ms）后才推视图；显示上限 500；不得恢复"每行一次响应式更新/索引 key 全量 diff"的写法。
9. **自动发布（2026-10-02 授权，2026-12-05 改为容器部署）**：`test` + `run build` 全绿并提交后，**直接发布云端，不再询问**。
   - **当前流程（Docker）**：`npm run build` → `scp -r server dist deploy@IP:~/fw-container/` → `ssh: cd ~/fw-container && docker compose up -d --build` → 核对 `docker logs` 无报错、`/api/status` 的 `revision`/`builtAt` 已刷新、**外网入口 bundle 名匹配**，失败必须报告。真实地址仅存本机 `.fw-deploy.local`（gitignored），严禁写入仓库/远端。
   - **旧流程已废弃**：`tools/package-deploy.ps1` 打 zip → `scp` → `unzip -o` → `systemctl restart` → 核对 `ExecMainStartTimestamp`（systemd 单元已 disable，仅作回退保留）。脚本留档但不再用于常规发布。
   - **2026-12-05 例外**：容器化切换只改部署形态、未改代码，故未跑 `test`/`build`；后续代码变更仍必须走完整流程。详见 `docs/SERVER.md` §2/§5。
10. **font-cloud 自动上线（2026-10-04 用户授权）**：`font-cloud-server/` 改动同步部署，**不再询问**。`powershell -File font-cloud-server/deploy/deploy.ps1` → 核对 `font-cloud-server` 的 `ExecMainStartTimestamp` 与 `/font-cloud`、`/api/subset`。与 firmware-server 共存（8788），勿抢 `/llms.txt`。详见 docs/SERVER.md §5.5。
11. **烧录进度与 esptool tracing 纪律（2026-10-06「卡住到一半」教训）**：① esptool 的 `reportProgress(fileIndex, written, total)` 报的是**压缩后**字节（`compress:true`），整体进度的分母是**未压缩**总量——跨压缩必须走段内比例换算（`core/progress.ts` 的 `overallWritten`），且烧录结束必须 `clearProgress()`，否则进度条停在半途就是"卡住"的假象；② `new Transport(port, ...)` 第二参**必须 false**（tracing）：开启后每次读写都 hex dump 进 console 并往无界字符串累积，2MB 固件足以把主线程拖死。

12. **新服务挂靠一律走 `sitectl`（2026-12-06）**：要在本机 nginx 上再挂一个新网站/新服务时，**不要手工重做那 8 步**（选端口→选前缀→写 compose→写 Dockerfile→改 nginx→reload→签证书→验收）。用资源库 `sitectl` 条目里的脚本（服务器 `~/sitectl.py`，软链 `~/bin/sitectl`）：`sitectl add <名> --prefix <前缀>` → 上传代码到 `~/sitectl/sites/<名>/` → `sitectl deploy <名>`；`sitectl doctor` 体检、`sitectl remove <名>` 摘除。幂等可重复执行。**关键坑：容器内服务必须监听 `0.0.0.0`**，听 `127.0.0.1` 会让 docker 端口映射整体失效（容器日志正常但宿主连不上）。详见 `docs/SERVER.md` §5.6 与资源库 `sitectl` 条目。

## 子模块：vendor/agent-assets（2026-12-05 加入）

- **是什么**：个人 AI 资产目录（文档/约定/模板/工具），独立私有仓库 `OULIHONG1999/agent-assets`，
  以 Git submodule 挂在本仓库 `vendor/agent-assets/`。智能体单链接入口 **`https://qianbaii.cn/assets/llms.txt`**（Let's Encrypt 正式证书，免 `--insecure`；IP 入口自签仅回退）。
- **私有仓库的坑**：`git clone` 后 `git submodule update --init` 会因**无权限**失败（私有）。
  本机已有授权可正常用；换电脑/他人需先在 GitHub 接受仓库协作邀请，或改 submodule URL 为 SSH：
  `git config submodule.vendor/agent-assets.url git@github.com:OULIHONG1999/agent-assets.git`。
- **更新子模块**：`cd vendor/agent-assets && git pull` → 回到主仓库 `git add vendor/agent-assets && git commit`。
- **不要改子模块里的东西再当主仓库改提交**——它有自己的仓库与提交链；改完推它自己的 origin，再在主仓库更新指针。
- 详见 `docs/SERVER.md` §5.6 与子模块内 `README.md` / `DEVELOP.md`。

## 目录约定

```
src/core/     纯逻辑（状态机/日志/错误）— 零依赖，改这里必配测试
src/glue/     esptool-js 粘合层 — 唯一允许 import esptool-js 的地方
src/env/      环境自检
src/api/      外部数据客户端（registry=v1.5 自含服务；dev 中间件 buildArtifacts 已移除）
src/components/  Vue UI（ide/=五区骨架组件：活动栏/侧栏树/标签/底部面板/状态栏）
public/       静态资源（build 拷入 dist）：ota/=OTA 独立页 · docs/=公网文档 · llms.txt · ota.json
server/       v1.5 自含服务（纯 JS 零依赖 node:http）— registry/发布/静态托管（serveStatic 含 /OTA 归一）
              devices.js = OTA 设备与命令存储（纯函数 + 原子写 devices.json）；四个端点接在 app.js
tools/publish/  发布 CLI（纯 JS 零依赖，once/--watch/promote/push；push = 发布+推给指定设备）
tools/device-sim/  设备模拟器（假装 ESP32 跑完 OTA 全链路；镜像到 public/tools/device-sim/ 供下载）
tools/balance_gateway/  小米 MiMo 余额网关（Python 标准库；网关/浏览器会话/探活/cloud 三件套；凭证不进 git）
docs/          现行文档（USER-GUIDE/DESIGN/REQUIREMENTS/DEPLOY/SERVER/PUBLISH/TROUBLESHOOTING/FIRMWARE-REGISTRY/ota/DEVICE-OTA）
docs/archive/  开发过程历史产出（EXECUTION-PLAN/PAGE-REDESIGN/IDF-ENV 等）
docs/research/ 专题调研报告（选型/复位能力）
docs/progress/ 工作记录分文档（changelog 变更日志 · decisions 决策与坑 · structure 代码结构）——与根目录 PROGRESS.md 同属内部记录，不挂公网
tests/        Vitest（node 环境）：*.test.ts=前端核心层；*.test.js=server/CLI
tests/fixtures/ 假构建产物（e2e 用）
```

## 完成定义（DoD）

一个任务算完成 = ① 代码进对应层 ② 测试全绿（`test` + `run build`）③ `PROGRESS.md` 状态与变更日志更新 ④ 若涉及 F-xx，验收表打勾。
