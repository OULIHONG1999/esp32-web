# SERVER — 当前部署状态详解（快照）

> **2026-12-05 快照**（容器化切换）· 与通用手册 `DEPLOY.md` 互补：本文记录**这台服务器现在实际是什么样**
> 变更前记录：2026-09-29（初版）。变更后请同步更新本文（下次改动时）。
> ⚠️ **2026-12-05 起 firmware-server 已由 systemd 改为 Docker 容器**——本文 §1/§2/§4/§5 已按容器口径改写；
> `DEPLOY.md` 与 systemd 模板仍是历史方案（保留作回退参考），**不再是最新的部署方式**。

## 1. 拓扑总览

```
【你的 Windows build 机】                     【腾讯云 Ubuntu 22.04】
  publish once / CLI（明文 token 或 env）        firmware.example.com（域名 panel.example.com 亦解析到此）
        │ HTTPS POST /api/publish                     │
        ▼                                             ▼
  跨网设备 AI ──http://IP（只读学习）──▶ nginx（宝塔） ──proxy──▶ firmware-server 容器 :8787
  本地浏览器 ──https://IP:443（自签）──▶                │            （Docker，restart:unless-stopped）
  本地浏览器 ──SSE /api/registry/stream ◀───────────────┤            └─▶ 挂载 /opt/.../server-data/（445M，零迁移）
                                                     ├─proxy──▶ python font-cloud :8788（字体子集化，共存）
                                                     └─proxy──▶ agent-assets :8766（/assets/ 前缀，个人 AI 资产目录）
  智能体 ──https://qianbaii.cn/assets/llms.txt（LE 正式证书）──▶ 同一个 nginx 域名 443 server 块 ──┘
```

**2026-12-05 变更**：firmware-server 从 systemd 切到 Docker（`~/fw-container/`），systemd 单元 `stop`+`disable`
但**保留配置**，可秒回退。nginx 反代与端口（8787）均未变，浏览器/设备侧无感。

## 2. 服务器环境

| 项 | 值 |
|---|---|
| OS | Ubuntu 22.04.4 LTS（x86_64），root 直管 |
| Node | **v24.21.0**（NodeSource 安装，宿主保留；容器内用 `node:24-slim`） |
| 反代 | **宝塔 nginx**（`/www/server/nginx`，`nginx -s reload` 重载；apt 的 systemd nginx 未启用勿用） |
| 应用 | **Docker 容器 `firmware-server`**（`restart: unless-stopped`，`mem_limit: 512m`）；systemd 单元已 `stop`+`disable` 但保留 |
| 代码 | `~/fw-container/`：`server/` + `dist/`（由 `Dockerfile` COPY 进镜像，版本固化）；镜像 `fw-container-firmware-server` |
| 数据 | **零迁移**：`/opt/firmware-server/server-data/` 原路径直接挂进容器 `/data/server-data`（445M，root:root） |
| token | 容器读 `~/fw-container/.env`（600/deploy，由原 `/etc/firmware-server.env` 复制） |
| 部署方式 | 本机 `npm run build` → `scp -r server dist` → `cd ~/fw-container && docker compose up -d --build` |
| SSH | 本机 `id_ed25519` 免密（密码认证曾异常，已弃用）；key 在 `~/.ssh/authorized_keys` |
| root 操作 | `deploy` 在 `docker` 组 → `docker run --privileged --pid=host` + `nsenter -t 1 -m -u -n -i` 借 root（无免密 sudo） |

## 3. 访问通道

| URL | 端口/协议 | 用途 | 证书/信任 |
|---|---|---|---|
| `https://firmware.example.com/` | 443 TLS | 浏览器主入口（Web Serial 需安全上下文） | **自签** `CN=firmware.example.com`（`/etc/ssl/certs/firmware-server.crt`），浏览器信任一次 |
| `http://firmware.example.com/` | 80 明文 | **AI/爬虫只读通道**（文档/源码/registry） | 无——秘密勿走此通道 |
| `http://firmware.example.com/` 与 `/index.html` | 80 → 301 | **只有这两个路径跳 https**（明文打开烧录页无意义，Web Serial 需安全上下文）；其余路径（`/api`、`/docs`、`/llms.txt`、`/tools`、`/ota.json`、`/OTA`）**保持 http 可达**——自签 https 会挡住 AI/脚本/设备 | — |
| `/llms.txt` | 同上 | AI 速查（API/数据结构/认证/文档索引） | 公开 |
| `/docs/*.md` | 同上 | 详细文档站（PUBLISH/DEPLOY/FIRMWARE-REGISTRY/REQUIREMENTS/SERVER/ota） | 公开 |
| `/OTA`（=/ota、/ota/） | 同上 | **OTA 设备下发台独立页**（非主 SPA；数据来自实时 `/api/devices`，5s 轮询；含「OTA 过程」面板：步骤链 + 时间线 + 卡住判定） | 公开 |
| `/ota.json` | 同上 | OTA 页机器描述符（AI 入口，tool_id=ota-console） | 公开 |
| `/docs/DEVICE-OTA.md` | 同上 | **设备接入指南**（另一台电脑上的设备端开工入口） | 公开 |
| `/tools/device-sim/{index,lib}.js` | 同上 | 设备模拟器源码（零依赖 Node，无硬件联调；默认按阶段上报过程进度，`--no-progress` 可关） | 公开 |
| `/api/devices*` | 同上 | 设备上报/列表/命令/回执/**过程上报**；`report`、`result`、`progress` 免鉴权，`commands` 需 Bearer | 见 §4 |
| `/tools/publish/*.js` | 同上 | 发布 CLI 源码下载（4 文件，零依赖） | 公开 |
| `/api/registry*` 等 | 同上 | 读接口公开；写接口需 Bearer | 见 §4 |

nginx 配置：`/www/server/panel/vhost/nginx/firmware-server.conf`（备份 `.conf.bak`、`.bak-before-http-redirect`）——
`server_name firmware.example.com` 同时 `listen 80` + `listen 443 ssl`，proxy 至 `127.0.0.1:8787`；
**域名站点 `www.panel.example.com` 是另一独立 server 块，互不影响**。
> ⚠️ 本机真 nginx 是**宝塔面板**那份：`/www/server/nginx/sbin/nginx -c /www/server/nginx/conf/nginx.conf`，
> 配置在 `/www/server/panel/vhost/nginx/*.conf`；系统 `/etc/nginx/` 是空壳（`sites-enabled` 为空，别改那里）。
> 改完必须 `nginx -t -c /www/server/nginx/conf/nginx.conf` → `nginx -s reload`；
> `systemctl is-active nginx` 会报 failed（不是 systemd 管的），不要去 restart 它。

## 4. Token（发布/晋升/回滚/保留策略的写权限）

| 项 | 位置/说明 |
|---|---|
| 主 token（master） | **不落任何文档**——2026-12-05 起见服务器 `~/fw-container/.env` 的 `FIRMWARE_PUBLISH_TOKEN`（600/deploy，容器从此处读；原 `/etc/firmware-server.env` 保留但服务已不读）；或向运维者索取（曾于 2026-09-29 公网泄露后**已轮换**，旧值作废） |
| 工作 token（`wk_` 前缀） | 页面 🔑「生成」产生（用主 token 换），持久化 `server-data/tokens.json`——**交给 AI/发布设备用**，可随时撤销 |
| 接口 | `POST/GET/DELETE /api/token`（**仅主 token** 鉴权）；写业务接口接受主或任一有效工作 token |
| 页面配置 | 右上角 🔑：生成（输主 token 换 wk_）或手动设置本机（localStorage `fw.token`） |
| 轮换 | 主 token：改 `~/fw-container/.env` → `cd ~/fw-container && docker compose up -d --force-recreate`（泄露时必须轮换）；工作 token：撤销即可，无需重启 |
| 撤销示例 | `curl -X DELETE https://IP/api/token -H "Authorization: Bearer <主token>" -d '{"token":"wk_..."}'` |

> ⚠️ 安全纪律：**任何 token 明文不得写入本仓库文档**（仓库文档会挂公网 `/docs/`）；秘密只存服务器 env 与本地安全位置。

## 5. 数据与运维

```bash
# ---- 容器状态/日志（2026-12-05 起）----
docker ps --filter name=firmware-server
docker logs firmware-server --tail 50
docker inspect firmware-server --format '{{.State.StartedAt}} {{.HostConfig.RestartPolicy.Name}}'
cd ~/fw-container && docker compose ps

# ---- 数据（全部状态在 server-data/：registry.json + projects/）----
du -sh /opt/firmware-server/server-data
tar czf /tmp/fw-data.tgz -C /opt/firmware-server server-data        # 备份（路径不变，零迁移）

# ---- registry 自愈（详见 DEPLOY §8：会丢 project 级 subscribed/retention，先备份）----
# 容器内执行：docker exec -it firmware-server node /app/server/rebuild.js

# ---- 部署新版本（2026-12-05 起，本机执行；替代旧 unzip+systemctl）----
# 1) npm run build
# 2) scp -r server dist deploy@IP:~/fw-container/
# 3) ssh: cd ~/fw-container && docker compose up -d --build
# 4) 核对：docker logs 无报错 + curl /api/status 的 revision/builtAt 已刷新 + 外网入口 bundle 名
#
# ⚠️ 旧流程（Compress-Archive zip → scp → unzip -o → systemctl restart）已废弃；
#    systemd 单元仅作回退保留，见下方。

# ---- 回退到 systemd（容器出问题时）----
# nsenter 借 root（deploy 无免密 sudo，但在 docker 组）：
docker run --rm --privileged --pid=host --net=host fw-container:test \
  nsenter -t 1 -m -u -n -i sh -c 'systemctl start firmware-server && systemctl enable firmware-server'
# 回退前先 docker compose down（释放 8787）
```

**已实测的运维记录**：
- registry 重建实测（删→rebuild：1 项目/10 版本一致→恢复备份）
- SSE 经 nginx 实测无缓冲（`X-Accel-Buffering: no` 生效）
- 写接口 401 鉴权实测生效

## 5.5 共存服务 font-cloud（2026-10-04 起）

| 项 | 值 |
|---|---|
| 用途 | 字体云端子集化（动态文本缺字 → 子集 TTF），与 firmware-server 同机共存 |
| 服务 | systemd `font-cloud-server`（`/opt/font-cloud-server`，Python3.10 venv + fontTools） |
| 端口 | **8788**（仅本机 127.0.0.1；由 nginx 分流对外） |
| 部署 | `font-cloud-server/deploy/deploy.ps1`（tar.gz → scp → install-on-server.sh） |
| 入口 | `/font-cloud`（工具指针）· `/font-bench/`（测试台）· `/api/subset` 等 |
| Agent | `/llms-font-cloud.txt` · `/font-cloud.json` · `/docs/protocol.md` · `/docs/architecture.md` |
| nginx | `firmware-server.conf` 内插入分流块（备份 `.conf.bak-before-font-cloud`） |
| 不冲突 | firmware 保留 `/llms.txt`、`/docs/*.md`（其一）、`/api/registry|status|token|publish` |

运维：`systemctl status font-cloud-server` · `journalctl -u font-cloud-server -f` ·
`systemctl show font-cloud-server -p ExecMainStartTimestamp --value`（部署后必查）

## 5.6 共存服务 agent-assets（2026-12-05 起）

| 项 | 值 |
|---|---|
| 用途 | 个人 AI 资产目录（文档/约定/模板/工具的集中存放与迭代，零依赖标准库服务端 + Git 裸仓库版本管理） |
| 服务 | `~/agent-assets-app/bin/assets_server.py`，Python 绑 `127.0.0.1:8766`，`--public-read`（读公开、写要 token） |
| 真源 | `~/agent-assets.git`（裸仓库，11 条目，自带 `.gitattributes`；每个条目发布一个 `<id>@<version>` 标签） |
| 入口 | **`/assets/` 前缀** → proxy 去前缀到 8766；智能体说明书 `/assets/llms.txt`（免 token） |
| nginx | `firmware-server.conf`（IP 443）内插入 `/assets/` location，备份 `.conf.bak-before-agent-assets`；域名 443 另在 `www.qianbaii.cn.conf` 追加 server 块，备份 `.conf.bak-before-letsencrypt`。两者都带 `X-Forwarded-Prefix /assets`，让服务端自描述注入正确 base |
| HTTPS | **推荐 `https://qianbaii.cn/assets/llms.txt`**：Let's Encrypt 正式证书（`qianbaii.cn` + `www.qianbaii.cn`，到期 2027-03-05），HTTP-01 webroot `/www/wwwroot/www.qianbaii.cn`；certbot timer 自动续期 + deploy hook reload nginx，`certbot renew --dry-run` 通过。IP `https://175.178.156.231/...` 仍自签，仅回退 |
| 部署脚手架 | **`sitectl`**（资源库 template 条目 + 服务器 `~/sitectl.py`）：新挂一个网站只需 `sitectl add <名>` + `sitectl deploy <名>`，自动分配端口/前缀、建容器、改 nginx、签证书、验收；幂等可重复执行；`sitectl remove` 一键摘除 |
| 子网站接入 | **声明式接入**（2026-12-06）：外部站点方只需在项目里放一份 `site.json` 声明自己（id/prefix/port/runtime/health_path…），跑 `sitectl join site.json` 即挂到 `https://qianbaii.cn/<prefix>/`；**不需要懂 nginx**。配套 `site-kit` 模板包（规范全文 + `preflight.py` 接入前自检 + 声明模板 + 参考实现）与 `site-integration-spec` 规范条目。已用 mock 外部站实测跑通 |
| 不冲突 | firmware 保留 `/llms.txt`、`/docs/*.md`、`/api/*`；font-cloud 保留 `/font-cloud`、`/font-bench/`、`/api/fonts|subset|meta`；agent-assets 只用 `/assets/*` |
| 客户端 | 本地 `C:\Users\17569\agent-assets`；走域名**不需要** `--insecure`，只有 IP 回退入口自签才需要 |

⚠️ **维护纪律**：nginx 配置不在本仓库（在服务器 `/www/server/panel/vhost/nginx/`），改了要同步记到本文 §5.6。
重载必须用宝塔那份：`/www/server/nginx/sbin/nginx -s reload -c /www/server/nginx/conf/nginx.conf`。
证书续期默认走 certbot systemd timer（HTTP-01 用域名 80 的宝塔 well-known include），
webroot 必须是 `/www/wwwroot/www.qianbaii.cn`；放 `/var/www/certbot` 会被 LE 判 404。

**代码归属（2026-12-05 起）**：agent-assets 的**创作副本**是本仓库的 submodule `vendor/agent-assets/`
（私有仓库 `OULIHONG1999/agent-assets`）；服务端代码部署在 `~/agent-assets-app/bin/`，真源 `~/agent-assets.git`。
两者独立：submodule 管创作与版本发布，服务器只跑服务端程序。详见 submodule 内 `DEVELOP.md` §4。
> 私有 submodule 换机需 GitHub 授权；克隆/更新命令见根目录 `AGENTS.md`「子模块」节。

## 6. 已知限制与尾巴

| 项 | 状态 |
|---|---|
| 自签证书 | **firmware IP 443 仍自签**：浏览器点信任即可；严格 TLS 客户端走 http:80 只读通道。域名 443 已上 Let's Encrypt 正式证书（见 §5.6），agent-assets 客户端走域名**无需** `--insecure`；IP 回退仍自签才需要 |
| http:80 明文 | 只读文档/数据用；写请求（token）建议走 https |
| 8787 直连外网 | 安全组仍放行（历史遗留，见 `docs/progress/plan-8787-port-lockdown.md` §10：已接受风险）；2026-12-05 容器化后端口映射仍为 `0.0.0.0:8787`，复查时确认 |
| 容器与 systemd 并存 | systemd 单元已 disable 但配置保留；**切换期间不要同时启动两者**（抢 8787）。容器为当前生效方式 |
| `--watch` 后台发布 | 本机 `Start-Process` 后台 fetch 失败（问题 20，前台 once 一直正常）——**发布暂用手动 once** |
| 门2 挂起 | D4 启动日志核对 + console 切换（用户暂缓） |
| rebuild 丢元数据 | project 级 subscribed/retention 需从备份恢复（§5） |
| retention 执行时机 | 策略设置后**下次 publish** 才清理（设计如此，非立即删） |

## 7. 关联文档

- 通用部署手册：`/docs/DEPLOY.md`（Caddy/nginx 方案、systemd 模板、systemd/备份）
- 发布操作：`/docs/PUBLISH.md`（CLI/裸 HTTP/config/token）
- AI 速查：`/llms.txt`
- 设计：`/docs/FIRMWARE-REGISTRY.md` · 验收：`/docs/REQUIREMENTS.md`
- OTA 独立页：`/OTA`（=`/ota`、`/ota/`）· 描述符 `/ota.json` · 契约 `/docs/ota.md`
- **设备端接入（在另一台电脑开发）**：`/docs/DEVICE-OTA.md`（指南）· `/tools/device-sim/`（模拟器）· `/api/devices*`（四端点已实现）
- 本地进度与问题清单：仓库 `PROGRESS.md`（不挂公网）
