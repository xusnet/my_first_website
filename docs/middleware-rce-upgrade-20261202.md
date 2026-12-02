# 中间件 RCE 漏洞修复操作手册：PHP "php2shell" / Nginx "NGINX2Root"

| 项目 | 内容 |
|---|---|
| 执行日期 | 2026-12-02 09:25 – 09:31 CST（主流程）；09:37 – 09:39 CST（用户确认后的后续动作，见 §9） |
| 目标服务器 | 生产 ECS（`<ECS_IP>`），`Alibaba Cloud Linux 4.0.4`，用户 `ecs-user` |
| 执行方式 | AI 辅助（opencode），按 `CLAUDE.md` 开发流程 1→5 推进，每步经用户确认 |
| 约束 | **不修改原有配置**；如有 PHP+Nginx 环境，优先升级到主线最新安全版本 |
| 结果 | PHP **不适用**；Nginx 容器 **1.31.5 → 1.31.10**，主流程配置零修改，验证通过，未触发回滚。后续：compose 镜像标签固定为 `nginx:1.31.10`（改 1 行）、内核重启生效、临时密钥已吊销 |

> 标识符说明：服务器公网 IP 在本文中脱敏为 `<ECS_IP>`（仓库惯例不收录 IP）；完整原始输出留档在服务器 `~/nginx-upgrade-20261202/`。

---

## 0. 结论速览

| 漏洞组 | 核对结论 | 处置 |
|---|---|---|
| PHP php2shell（CVE-2026-109618 / 109619） | 服务器上**不存在 PHP**（无 RPM、无二进制、全盘无 `.php`、无 PHP 镜像） | 不适用，无需操作 |
| Nginx NGINX2Root（CVE-2026-123007 / 123633 / 123634 / 121810 / 113425） | 承载 80/443 的 Docker 容器 `nginx:latest` 实际为 **1.31.5**，受影响；其中 **123007、123633 两个在本机暴露** | 升级到 **1.31.10**，已验证 |

**后续动作（用户确认结果后执行，详见 §9）**：① compose 镜像标签固定为 `nginx:1.31.10`；② 重启服务器激活内核安全更新 `6.6.102-8.0.4`；③ 吊销临时 SSH 密钥。回滚镜像保留观察，暂不清理。

---

## 1. 背景

### 1.1 PHP "php2shell"

- CVE-2026-109618（OOM 处理异常）、CVE-2026-109619（全局状态未重置 → UAF），CVSSv4 9.2，已列入 CISA KEV（2026-10-26），已确认在野利用。
- 影响所有处理 Web 请求的 PHP 环境（mod_php、PHP-FPM、php-cgi、FrankenPHP、LiteSpeed）。
- 修复版本：PHP ≥ 8.2.35 / 8.3.36 / 8.4.27 / 8.5.12。
- 来源：<https://www.cisa.gov/news-events/alerts/2026/10/21/critical-vulnerabilities-php-require-immediate-patching>

### 1.2 Nginx "NGINX2Root"

| CVE | 类型 | 触发条件 |
|---|---|---|
| CVE-2026-123007 | HTTP/2 流控窗口整数下溢 → 堆越界读写 | 启用 HTTP/2 |
| CVE-2026-123633 | HTTP/2 代理 UAF | HTTP/2 且转发到上游 |
| CVE-2026-123634 | resolver UAF | `resolver` + 请求派生 `proxy_pass` + `mirror`/SSI |
| CVE-2026-121810 | HTTP/3 UAF | 启用 QUIC/HTTP/3 且转发上游 |
| CVE-2026-113425 | 邮件代理 UAF | `mail {}` + `proxy on` + `auth_http` |

- 修复版本：Nginx ≥ 1.31.9（mainline）/ ≥ 1.30.7（stable）；当前主线 1.31.10 / 稳定版 1.30.8（另修复 CVE-2026-132779）。
- 来源：<https://nginx.org/en/security_advisories.html>、<https://nginx.org/en/download.html>

### 1.3 为什么"不修改配置"意味着只能升级

两组漏洞的**唯一完整修复都是升级软件版本**。所有临时缓解措施（关闭 HTTP/2、`memory_limit=-1`、`session.upload_progress.enabled=0`）**都是改配置**，与约束冲突，本次未采用。

---

## 2. 版本核对过程与结果（只读）

### 2.1 核对命令

```bash
# 系统 / 权限 / 包管理
grep -E '^PRETTY_NAME=' /etc/os-release; uname -r; sudo -n true && echo "passwordless sudo: yes"
for c in apt dpkg yum dnf docker; do command -v $c >/dev/null && echo "$c: yes" || echo "$c: no"; done

# PHP：二进制 / 软件包 / 服务 / 进程 / 文件 / 镜像
for b in php php-fpm php-cgi frankenphp lshttpd apache2 httpd; do command -v $b; done
rpm -qa | grep -Eic '^php'
sudo find / -xdev \( -path /proc -o -path /sys -o -path /var/lib/docker -o -name node_modules \) -prune -o \
  -type f \( -name php -o -name 'php-fpm*' -o -name php-cgi -o -name '*.php' \) -print
docker images | grep -Ei 'php|wordpress|laravel|nextcloud|adminer'

# Nginx：宿主机 RPM
rpm -q --qf '%{NAME}-%{VERSION}-%{RELEASE} installed=%{INSTALLTIME:date}\n' nginx-core nginx-filesystem nginx-mimetypes
systemctl is-active nginx; systemctl is-enabled nginx
dnf -q check-update nginx

# Nginx：Docker 容器（真正承载流量的实例）
docker ps --format '{{.Names}}\t{{.Image}}\t{{.Status}}'
docker inspect nginx --format '{{.Config.Image}} {{.Image}}{{println}}{{range .Mounts}}{{.Type}} {{.Source}} -> {{.Destination}} rw={{.RW}}{{println}}{{end}}'
docker exec nginx nginx -v
docker exec nginx nginx -T | grep -E '^# configuration file|^\s*(http2|http3|quic|resolver|mirror|ssi|listen|proxy_pass|fastcgi_pass|server_name|ssl_early_data)\b'
```

### 2.2 核对结果

**系统**

```
host=win22 user=ecs-user  PRETTY_NAME="Alibaba Cloud Linux 4.0.4 (Agentic Edition)"  6.6.102-8.0.1.alnx4.x86_64
passwordless sudo: yes
apt: no  dpkg: no  yum: yes  dnf: yes  docker: yes
Docker Compose version 2.26.1 / engine 24.0.9
```

**PHP → 不适用**

```
php rpm count: 0
(fs scan done)                 # 全盘无 php / php-fpm* / php-cgi / *.php
(php image scan done)          # 无 PHP 相关镜像或容器
```

**Nginx：两套实例，只有容器在跑**

| 实例 | 版本 | 状态 | 结论 |
|---|---|---|---|
| 宿主机 RPM `nginx-core` | 1.30.7-1.alnx4（2026-11-24 安装，来自 alinux4-updates） | `inactive` / `disabled` | 已是修复版且未运行，无需操作 |
| **Docker 容器 `nginx`** | 镜像 `nginx:latest`（2026-09-02 构建）= **1.31.5** | `Up 4 weeks (healthy)`，`restart=always`，映射 80/443 | **受影响，需升级** |

容器挂载（全部 bind mount）：

```
/opt/nginx/conf.d    -> /etc/nginx/conf.d        ro
/opt/nginx/nginx.conf-> /etc/nginx/nginx.conf    ro
/opt/nginx/ssl       -> /etc/nginx/ssl           ro
/opt/nginx/html      -> /usr/share/nginx/html    ro
/opt/nginx/logs      -> /var/log/nginx           rw
compose: /opt/nginx/docker-compose.yml（project=nginx，image: nginx:latest）
```

**暴露面（容器内 `nginx -T`）**

| 站点配置 | 关键指令 | 命中的 CVE |
|---|---|---|
| `conf.d/clarkgong.conf`（IP 默认站，80） | `listen 80 default_server` → `proxy_pass http://172.20.0.1:3001` | 无（未启用 HTTP/2） |
| `conf.d/xusnet.conf`（443） | `http2 on;` → `proxy_pass http://172.20.0.1:3001` | **123007、123633** |
| `conf.d/gitea.conf`（443） | `http2 on;` → `proxy_pass http://172.20.0.1:3000` | **123007、123633** |

- 123634：未命中——`proxy_pass` 全部是固定 IP，无 `resolver`/`mirror`/`ssi`
- 121810：未命中——无 `quic`/`http3` 监听
- 113425：未命中——无 `mail {}` 块
- 132779：未命中——未配置 `ssl_early_data`

**目标版本**：nginx.org 当前 mainline **1.31.10**；Docker Hub `nginx:latest` 拉取后实测 **1.31.10**（镜像 2026-11-24 构建）。

---

## 3. 方案

### 3.1 核心思路：不改任何文件

compose 文件里 image 就是 `nginx:latest`，配置/证书/页面全是 bind mount。因此只需**重新拉取 `latest` 并重建容器**，`/opt/nginx/` 下没有任何文件被修改。

### 3.2 步骤

| 阶段 | 动作 | 是否影响服务 |
|---|---|---|
| A | 记录基线：版本、4 个配置文件 sha256、三站点可用性、HTTP/2 探测 | 否（只读） |
| B | `docker tag` 打回滚标签 → `docker compose pull` → 临时容器验证版本 → 临时容器 `nginx -t` 预检 | 否（不碰运行中容器） |
| C | `docker compose up -d nginx` 重建容器 | **是**，80/443 中断约 1–2 秒 |
| D | 验证：版本、健康、sha256 比对、站点、探测、错误日志 | 否 |

**闸门**：阶段 B 必须同时满足"版本 ≥ 1.31.9"和"`nginx -t` 通过"，否则不进入阶段 C。
**兜底**：若镜像站 `latest` 滞后（< 1.31.9），改拉 `nginx:1.31.10` 后本地 `docker tag` 成 `latest`，compose 照旧不动。

### 3.3 AGENTS.md 要求的四项

- 独立分支：是，`docs/middleware-rce-upgrade`
- 单独 commit：是，`docs: NGINX2Root 中间件升级操作手册（PHP 不适用）`
- 回滚粒度：文档 commit 级 revert；服务器按第 6 节用镜像标签回滚
- 验证：第 5 节

---

## 4. 执行记录（实际命令与输出）

### 4.1 阶段 A：基线（09:28:38）

```bash
mkdir -p ~/nginx-upgrade-20261202 && cd /opt/nginx
docker exec nginx nginx -v
docker inspect nginx --format 'image={{.Config.Image}} id={{.Image}} created={{.Created}}'
sha256sum nginx.conf conf.d/*.conf
curl -sk -o /dev/null -w 'https://xusnet.cn http=%{http_code} httpver=%{http_version}\n' https://xusnet.cn/
curl -sk -o /dev/null -w 'https://gitea.xusnet.cn http=%{http_code} httpver=%{http_version}\n' https://gitea.xusnet.cn/
curl -s  -o /dev/null -w 'http://127.0.0.1/api/health http=%{http_code} httpver=%{http_version}\n' http://127.0.0.1/api/health
python3 ~/nginx-upgrade-20261202/h2probe.py xusnet.cn
python3 ~/nginx-upgrade-20261202/h2probe.py gitea.xusnet.cn
```

```
nginx version: nginx/1.31.5
image=nginx:latest id=sha256:5f52b9aca7a79750b184f925afb376987f3101fe60b32356c19754bf504d1336 created=2026-09-04T01:32:44Z
c1983318dc1d317e7bf13c13192519ea641690ce3c2d482376dedc266a8f3cf5  nginx.conf
d6a8ba920140adef5638c6fcd087a40ee886b0bcb4ed8216443494e9dc0fe5ca  conf.d/clarkgong.conf
b71bac815ce547bcbdb3860ef845d61b3762938da09e7dbb1d1dab07b4728d49  conf.d/gitea.conf
d2b0a05766600f7b8b1f39d6991acb873bba92141f0c4f8724abba71fd81f278  conf.d/xusnet.conf
https://xusnet.cn           http=200 httpver=2
https://gitea.xusnet.cn     http=200 httpver=2
http://127.0.0.1/api/health  http=200 httpver=1.1   body: {"status":"ok","service":"clarkgong-server",...}
P1 liveness  alpn=h2 ... HEADERS[sid=3] DATA[sid=3] -> OK      # xusnet.cn
P2 ceiling   alpn=h2 ... GOAWAY[last=1 code=3] -> OK
P1 liveness  alpn=h2 ... HEADERS[sid=3] DATA[sid=3] -> OK      # gitea.xusnet.cn
P2 ceiling   alpn=h2 ... GOAWAY[last=1 code=3] -> OK
```

### 4.2 阶段 B：回滚标签 + 拉取 + 预检（09:28:38）

```bash
docker tag nginx:latest nginx:rollback-1.31.5-20261202
docker compose pull nginx
docker image inspect nginx:latest --format 'id={{.Id}} created={{.Created}} digests={{json .RepoDigests}}'
docker run --rm nginx:latest nginx -v
docker run --rm --entrypoint nginx \
  -v /opt/nginx/nginx.conf:/etc/nginx/nginx.conf:ro -v /opt/nginx/conf.d:/etc/nginx/conf.d:ro \
  -v /opt/nginx/ssl:/etc/nginx/ssl:ro -v /opt/nginx/html:/usr/share/nginx/html:ro \
  nginx:latest -t
docker exec nginx nginx -v     # 确认运行中容器未被触碰
```

```
rollback tag set: nginx:rollback-1.31.5-20261202 -> sha256:5f52b9aca7a7...
 nginx Pulled
id=sha256:f603a61590af41c726dca7900c169a4c4768f834e540170da73e295f6726ba9b created=2026-11-24T04:17:59Z
nginx version: nginx/1.31.10                                   # 临时容器
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
nginx  5f52b9aca7a7  Up 4 weeks (healthy)
nginx version: nginx/1.31.5                                    # 运行中容器仍是旧版
```

**闸门通过**：版本 1.31.10 ≥ 1.31.9 ✓，`nginx -t` 成功 ✓（1.31.5 → 1.31.10 同分支，无配置语法变化）。

### 4.3 阶段 C：重建容器（09:29:26）

```bash
cd /opt/nginx && docker compose up -d nginx
```

```
 Container nginx  Recreate
 Container nginx  Recreated
 Container nginx  Starting
 Container nginx  Started
t+5s health=starting ... t+35s health=healthy
```

> 容器 09:29:27 启动；健康检查按 compose 的 30s 间隔在 35s 时转为 healthy，实际中断约 1–2 秒。

### 4.4 阶段 D：验证（09:29:57）

```bash
docker ps --filter name=^nginx$ --format '{{.Names}}\t{{.Image}}\t{{.Status}}'
docker inspect nginx --format 'image={{.Config.Image}} id={{.Image}} health={{.State.Health.Status}} started={{.State.StartedAt}}'
docker exec nginx nginx -v
sha256sum nginx.conf conf.d/*.conf
# 三站点 curl 与 h2probe 同阶段 A
docker exec nginx tail -n 5 /var/log/nginx/error.log
```

```
nginx  nginx:latest  Up 30 seconds (healthy)
image=nginx:latest id=sha256:f603a61590af41c726dca7900c169a4c4768f834e540170da73e295f6726ba9b health=healthy
nginx version: nginx/1.31.10
c1983318dc1d317e7bf13c13192519ea641690ce3c2d482376dedc266a8f3cf5  nginx.conf          # = 基线
d6a8ba920140adef5638c6fcd087a40ee886b0bcb4ed8216443494e9dc0fe5ca  conf.d/clarkgong.conf  # = 基线
b71bac815ce547bcbdb3860ef845d61b3762938da09e7dbb1d1dab07b4728d49  conf.d/gitea.conf  # = 基线
d2b0a05766600f7b8b1f39d6991acb873bba92141f0c4f8724abba71fd81f278  conf.d/xusnet.conf  # = 基线
https://xusnet.cn           http=200 httpver=2
https://gitea.xusnet.cn     http=200 httpver=2
http://127.0.0.1/api/health  http=200 httpver=1.1   body: {"status":"ok","service":"clarkgong-server",...}
P1 liveness -> OK   P2 ceiling -> OK      # 两个站点，与升级前一致
error.log: 仅 07:54–08:56 的历史 [warn] upstream buffered to temporary file，无新增
```

---

## 5. 验证结果汇总

| 检查项 | 升级前 | 升级后 |
|---|---|---|
| 容器内 nginx 版本 | 1.31.5（受影响） | **1.31.10（≥ 1.31.9）** |
| 镜像 ID | `5f52b9aca7a7` | `f603a61590af` |
| 容器健康 | healthy | healthy |
| 4 个配置文件 sha256 | 基线 | **完全一致**（配置零修改） |
| xusnet.cn（HTTPS/HTTP2） | 200 | 200 |
| gitea.xusnet.cn（HTTPS/HTTP2） | 200 | 200 |
| IP 默认站 `/api/health` | 200 `{"status":"ok"}` | 200 `{"status":"ok"}` |
| HTTP/2 探测 P1 / P2 | OK / OK | OK / OK |
| 错误日志 | — | 无新增 |

---

## 6. POC 验证说明

### 6.1 为什么不在生产上跑真实 PoC

- CVE-2026-123007 的公开 PoC 需在单连接上传输 ~100GB+ HTTP/2 数据（受带宽与连接寿命限制）；
- CVE-2026-123633 需制造连接池耗尽（`worker_connections` 打满）并精确控制半包 HEADERS 帧。

两者均为 **DoS 级测试**，对生产站点有实际中断风险，本次按用户决定**不在生产执行**。对于内存破坏类漏洞，**版本核对**是修复的权威证据。

### 6.2 生产上执行的安全探测（`h2probe.py`，仅标准库）

| 步骤 | 帧序列 | 期望 | 含义 |
|---|---|---|---|
| P1 存活 | HEADERS(流1) → RST_STREAM(流1) → 连接级 WINDOW_UPDATE(+64KB) → HEADERS(流3) | 流3 返回 HEADERS+DATA | RST_STREAM 后的窗口更新路径正常，服务持续可用 |
| P2 上限 | HEADERS(流1) → RST_STREAM(流1) → 连接级 WINDOW_UPDATE(0x7fffffff) → HEADERS(流3) | **GOAWAY code=3**（FLOW_CONTROL_ERROR） | 服务端拒绝将连接发送窗口推到协议上限，流控边界生效 |

两步均**不排队 DATA 帧、不传输大数据**，不会进入内存破坏路径。升级前后结果一致（P1 OK / P2 OK），说明新版本在相同帧序列下行为正确且无回归。

> 探测脚本源码见附录 A；服务器留档：`~/nginx-upgrade-20261202/h2probe.py`。

### 6.3 开发过程中的探测脚本修正（如实记录）

初版脚本有两处协议错误导致误报，已修正后重跑基线：
1. HEADERS 帧漏了 `END_STREAM` 标志 → 服务端等待请求体，不回响应；
2. 连接级 WINDOW_UPDATE 增量设为 0x7fffffff → 服务端正确地以 GOAWAY(FLOW_CONTROL_ERROR) 拒绝，但初版把它当作失败。
最终版本将 P1（小步增量，期望正常）与 P2（最大增量，期望被拒）拆成两步分别断言。

---

## 7. 回滚方案

### 7.1 触发条件

- 新容器启动失败或 60s 内未 healthy
- 任一站点非 200，或 `/api/health` 异常
- 出现与升级相关的 `[emerg]`/`[crit]` 日志
- 业务方反馈无法通过配置微调解决的兼容性问题

### 7.2 回滚命令（预期 1 分钟内恢复）

> 注意：§9.1 已把 compose 固定为 `nginx:1.31.10`，因此回滚到 1.31.5 需先恢复 compose 备份，再重建。

```bash
cd /opt/nginx
cp docker-compose.yml.bak-20261202 docker-compose.yml      # 恢复 image: nginx:latest
docker tag nginx:rollback-1.31.5-20261202 nginx:latest     # 把旧镜像重新标回 latest
docker compose up -d --force-recreate nginx                # 不要先 pull，否则会覆盖标签
docker exec nginx nginx -v                                # 应显示 1.31.5
curl -sk -o /dev/null -w '%{http_code}\n' https://xusnet.cn/
sha256sum nginx.conf conf.d/*.conf                        # 应仍与基线一致
```

回滚后必须补回归验证（AGENTS.md §7）：三站点 curl + h2probe。

### 7.3 回滚后的旧镜像清理（可选）

```bash
docker image inspect nginx:rollback-1.31.5-20261202 --format '{{.Id}}'   # 确认存在再删
docker rmi nginx:rollback-1.31.5-20261202
```

---

## 8. 顺带发现与后续建议

| 事项 | 现状 | 建议 |
|---|---|---|
| **内核安全更新** | 曾存在已安装但未生效的 `kernel-6.6.102-8.0.4`（运行 8.0.1）。NGINX2Root 利用链 = nginx RCE + 内核提权 | **已于 09:37 重启生效**，现运行 `8.0.4`，无待更新（§9.2） |
| 宿主机 RPM nginx | 1.30.7 已是修复版，服务 inactive/disabled | 保持现状；若将来启用，关注 alinux4-updates 是否推送 1.30.8 |
| 镜像标签 | compose 原为 `nginx:latest`，主流程升级依赖"重新拉取" | **已固定为 `nginx:1.31.10`**（compose 改 1 行，备份 `docker-compose.yml.bak-20261202`，§9.1）。今后升级需显式改标签，便于审计与复现 |
| compose `version` 字段 | `docker compose` 提示 `version` is obsolete | 低优先级，可随上一条一并清理 |
| 历史日志警告 | `error.log` 有多条 `an upstream response is buffered to a temporary file`（JS 资源响应大于 `proxy_buffers`） | 与本次升级无关，非错误；如需优化可调整 `proxy_buffer_size`/`proxy_buffers`（属配置变更，另行评估） |
| 临时 SSH 密钥 | 本次为 AI 辅助操作生成并授权到服务器 | **已吊销**（服务器 `authorized_keys` 恢复为空，本机密钥文件已删除，§9.3） |

---

## 9. 后续执行记录（用户确认结果后，2026-12-02 09:37 – 09:39 CST）

用户在第 5 步确认结果后决定：执行重启、吊销临时密钥、固定镜像标签、回滚镜像暂不清理。
执行顺序为保证可验证性做了调整：**固定标签 → 重启 → 验证 → 吊销密钥**（密钥吊销必须放最后，否则重启后无法验证）。

### 9.1 固定镜像标签（阶段 E，09:37:13）

> 这是主流程约束"不修改原有配置"之外的变更，经用户单独确认后执行；只改 compose 一行，并先留基线快照。

```bash
cd /opt/nginx
cp -p docker-compose.yml docker-compose.yml.bak-20261202                      # 基线快照
sed -i 's|^\(\s*image:\s*\)nginx:latest\s*$|\1nginx:1.31.10|' docker-compose.yml
diff docker-compose.yml.bak-20261202 docker-compose.yml
docker compose config --quiet && echo "compose config OK"
docker tag nginx:latest nginx:1.31.10                                          # 同一镜像 ID，不走网络
docker compose up -d nginx
```

```
5c5
<     image: nginx:latest
---
>     image: nginx:1.31.10
compose config OK
nginx:1.31.10 id=sha256:f603a61590af41c726dca7900c169a4c4768f834e540170da73e295f6726ba9b   # 与 latest 相同
 Container nginx  Recreated / Started
image=nginx:1.31.10 id=sha256:f603a61590af... status=running   nginx/1.31.10
https://xusnet.cn 200 (h2)   https://gitea.xusnet.cn 200 (h2)   /api/health 200
nginx.conf / conf.d/*.conf sha256 不变
```

撤销此变更：`cp /opt/nginx/docker-compose.yml.bak-20261202 /opt/nginx/docker-compose.yml && cd /opt/nginx && docker compose up -d nginx`

### 9.2 重启激活内核安全更新（阶段 R/F，09:37:26 发出，约 30 秒恢复）

重启前检查（只读）：

```
nginx / gitea                       restart=always
clarkgong-mariadb / clarkgong-redis restart=unless-stopped
docker: enabled/active   clarkgong-web: enabled/active
running: 6.6.102-8.0.1   installed: 8.0.1 / 8.0.2 / 8.0.4   default: /boot/vmlinuz-6.6.102-8.0.4
```

```bash
sudo systemctl reboot     # 09:37:26 CST，SSH 被远端断开（预期）；本机每 10s 轮询，t+30s 恢复
```

重启后验证（09:38:39）：

```
kernel: 6.6.102-8.0.4.alnx4.x86_64 | up 0 minutes
docker: active   clarkgong-web: active   NRestarts=0
nginx (nginx:1.31.10) / gitea / clarkgong-redis / clarkgong-mariadb  全部 Up (healthy)
nginx/1.31.10；nginx.conf / conf.d/*.conf sha256 不变
https://xusnet.cn 200 (h2)   https://gitea.xusnet.cn 200 (h2)   /api/health 200 {"status":"ok"}
P1 liveness OK / P2 ceiling OK（两站点）
dnf check-update kernel: 无待更新   systemctl --failed: 无
```

### 9.3 吊销临时 SSH 密钥（阶段 K，09:39:00）

```bash
# 服务器（以 ecs-user）
sed -i '/clark@ubuntu-gongdeyang-ecs-prod-20261201/d' ~/.ssh/authorized_keys
wc -c ~/.ssh/authorized_keys                 # 0 —— 恢复到授权前的空文件状态
# 本机
ssh -i ~/.ssh/id_ed25519_ecs_8_140_245_214 ecs-user@<ECS_IP> true    # Permission denied —— 已生效
rm -f ~/.ssh/id_ed25519_ecs_8_140_245_214 ~/.ssh/id_ed25519_ecs_8_140_245_214.pub
```

```
removed: line with comment clark@ubuntu-gongdeyang-ecs-prod-20261201
authorized_keys bytes now: 0
ecs-user@<ECS_IP>: Permission denied (publickey,gssapi-keyex,gssapi-with-mic,password).
本机 ~/.ssh 恢复为：authorized_keys config id_ed25519_github(.pub) known_hosts known_hosts.old
```

### 9.4 回滚镜像

按用户决定**保留观察**，暂不清理：`nginx:rollback-1.31.5-20261202`（ID `sha256:5f52b9aca7a7…`）。观察期结束后按 §7.3 清理。

---

## 附录 A：HTTP/2 安全探测脚本 `h2probe.py`

```python
#!/usr/bin/env python3
"""HTTP/2 安全探测（非漏洞利用），覆盖 NGINX2Root 涉及的 HTTP/2 路径：
P1 存活探测：HEADERS -> RST_STREAM -> 连接级小步 WINDOW_UPDATE -> 新请求，期望正常返回 HEADERS+DATA。
P2 上限探测：HEADERS -> RST_STREAM -> 连接级 WINDOW_UPDATE(0x7fffffff)，期望服务端以 GOAWAY(FLOW_CONTROL_ERROR=3) 拒绝。
两步均不排队 DATA 帧、不传输大数据，不会触发 DoS 或内存破坏路径。
用法: python3 h2probe.py <host> [port]
"""
import socket, ssl, sys, time

HOST = sys.argv[1]
PORT = int(sys.argv[2]) if len(sys.argv) > 2 else 443
PREFACE = b'PRI * HTTP/2.0\r\n\r\nSM\r\n\r\n'

def frame(t, flags, sid, payload=b''):
    return len(payload).to_bytes(3, 'big') + bytes([t, flags]) + sid.to_bytes(4, 'big') + payload

def hpack(headers):
    return b''.join(b'\x00' + bytes([len(k)]) + k.encode() + bytes([len(v)]) + v.encode() for k, v in headers)

REQ = hpack([(':method', 'GET'), (':scheme', 'https'), (':path', '/'), (':authority', HOST)])
H   = lambda sid: frame(1, 0x5, sid, REQ)                        # HEADERS, END_HEADERS|END_STREAM
RST = lambda sid: frame(3, 0, sid, (8).to_bytes(4, 'big'))       # RST_STREAM(CANCEL)
WU  = lambda inc: frame(8, 0, 0, inc.to_bytes(4, 'big'))         # 连接级 WINDOW_UPDATE

ctx = ssl.create_default_context()
ctx.check_hostname = False
ctx.verify_mode = ssl.CERT_NONE          # 探测 HTTP/2 路径，不校验证书
ctx.set_alpn_protocols(['h2'])

def session(sends):
    with socket.create_connection((HOST, PORT), timeout=10) as s:
        tls = ctx.wrap_socket(s, server_hostname=HOST)
        alpn = tls.selected_alpn_protocol()
        tls.settimeout(3)
        tls.sendall(PREFACE + frame(4, 0, 0))
        try:
            data = tls.recv(65535)
        except socket.timeout:
            data = b''
        tls.sendall(frame(4, 1, 0))
        for b in sends:
            tls.sendall(b)
        frames, done, t0 = [], False, time.time()
        while time.time() - t0 < 5 and not done:
            while len(data) >= 9:
                ln = int.from_bytes(data[:3], 'big')
                if len(data) < 9 + ln:
                    break
                t, fl, sid = data[3], data[4], int.from_bytes(data[5:9], 'big') & 0x7fffffff
                body, data = data[9:9 + ln], data[9 + ln:]
                if t == 0:
                    frames.append(f'DATA[sid={sid}]')
                    if sid == 3:
                        done = True
                elif t == 1: frames.append(f'HEADERS[sid={sid}]')
                elif t == 3: frames.append(f'RST[sid={sid}]')
                elif t == 4 and fl & 1: frames.append('SETTINGS-ACK')
                elif t == 8: frames.append(f'WINUP[sid={sid}]')
                elif t == 7:
                    frames.append(f'GOAWAY[last={int.from_bytes(body[:4], "big")} code={int.from_bytes(body[4:8], "big")}]')
                    done = True
            if done:
                break
            try:
                chunk = tls.recv(65535)
            except socket.timeout:
                break
            if not chunk:
                break
            data += chunk
        return alpn, ' '.join(frames)

alpn, log = session([H(1) + RST(1), WU(0x10000), H(3)])
p1 = 'HEADERS[sid=3]' in log and 'DATA[sid=3]' in log
print(f"P1 liveness  alpn={alpn} {log} -> {'OK' if p1 else 'FAIL'}")
alpn, log = session([H(1) + RST(1), WU(0x7fffffff), H(3)])
p2 = 'code=3' in log
print(f"P2 ceiling   alpn={alpn} {log} -> {'OK' if p2 else 'FAIL'}")
sys.exit(0 if p1 and p2 else 1)
```

## 附录 B：留档与参考

- 服务器留档：`~/nginx-upgrade-20261202/{A-baseline.txt, B-pull-preflight.txt, C-D-recreate-verify.txt, E-pin-tag.txt, F-post-reboot.txt, G-key-revoked.txt, h2probe.py}`
- compose 备份：`/opt/nginx/docker-compose.yml.bak-20261202`（固定标签前的原始文件）
- 回滚镜像：`nginx:rollback-1.31.5-20261202`（ID `sha256:5f52b9aca7a7…`，保留观察）
- 参考：
  - CISA – Critical Vulnerabilities in PHP Require Immediate Patching：<https://www.cisa.gov/news-events/alerts/2026/10/21/critical-vulnerabilities-php-require-immediate-patching>
  - nginx security advisories：<https://nginx.org/en/security_advisories.html>
  - Red Hat RHSB-2026-019（NGINX2Root）：<https://access.redhat.com/security/vulnerabilities/RHSB-2026-019>
