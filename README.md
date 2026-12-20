# ng_conf — 服务器 Nginx 配置持久化管理

47.93.237.127 (Alibaba Cloud Linux) 上 nginx 配置的版本化存档与修改入口。
改动先在这里提交,再同步到服务器,保证线上配置可追溯、可回滚。

## 文件说明

| 文件 | 服务器路径 | 作用 |
|---|---|---|
| `nginx.conf` | `/etc/nginx/nginx.conf` | 主配置(事件/HTTP 基础,include conf.d) |
| `default.conf` | `/etc/nginx/conf.d/default.conf` | 统一入口: 根路径为导航页, 各应用挂载到 `/cn/` `/resonance/` `/charging/` `/ifund/` `/ops/` `/housework/` 等子路径 |
| `nav/index.html` | `/var/www/apps/nav/index.html` | 根路径导航页(动态拉取 `/ops/api/apps`, 按分类分组展示) |

## 常规流程

### 从服务器拉取最新(覆盖本地)
```bash
scp root@47.93.237.127:/etc/nginx/nginx.conf .
scp root@47.93.237.127:/etc/nginx/conf.d/default.conf .
```

### 修改后推送到服务器
```bash
# 1. 本地改好并提交
git add -A && git commit -m "..."

# 2. 上传
scp nginx.conf root@47.93.237.127:/etc/nginx/nginx.conf
scp default.conf root@47.93.237.127:/etc/nginx/conf.d/default.conf

# 3. 服务器校验并生效
ssh root@47.93.237.127 'nginx -t && systemctl reload nginx'

# 上传导航页(仅当导航页有改动时)
scp nav/index.html root@47.93.237.127:/var/www/apps/nav/index.html
```

## 当前路由一览(2026-09-06 快照)

| 路径 | 处理 | 说明 |
|---|---|---|
| `/` | 静态 `/var/www/apps/nav` | 导航页; 卡片式入口; index.html no-cache |
| `/cn/` | 静态 `/var/www/apps/cn` | cn-economy-flow; SPA fallback; index.html no-cache |
| `/assets/`(cn) | 静态 + 长缓存 immutable | 当前 cn 前端以绝对路径 `/assets/` 引用资源(兼容保留) |
| `/cn/assets/`(cn) | 静态 + 长缓存 immutable | 若日后 cn 前端以 `/cn/assets/` 为基路径重建 |
| `/resonance/` | 静态 `/var/www/apps/resonance` | Resonance 前端; expires -1(每次协商) |
| `/resonance/assets/` | 静态 + immutable | |
| `/resonance/api/` | 反代 `127.0.0.1:8001/api/` | FastAPI; 关 buffering, 读超时 3600s |
| `/charging/` | 静态 `/var/www/apps/charging` | 充电桩前端; index.html no-cache |
| `/charging/assets/` | 静态 + immutable | |
| `/charging/api/` | 反代 `127.0.0.1:8090/api/` | Flask; SSE 需关 buffering |
| `/ifund/` | 全量代理到 Flask 8011 | 后端托管 SPA+api+assets |
| `/ops/` | 反代 `127.0.0.1:8010/` | 部署中心 |
| `/ops/api/apps` | 反代 `127.0.0.1:8010/api/apps` | 部署中心公开接口; 供导航页动态渲染卡片(返回 projects.json 中带 `/` web 的应用摘要, 含分类)|
| `/red-chip/` | 静态 `/var/www/apps/red-chip` | red-chip 高股息因子分析前端; SPA fallback; index.html no-cache |
| `/red-chip/assets/` | 静态 + immutable | |
| `/red-chip/api/` | 反代 `127.0.0.1:8092/api/` | FastAPI; 关 buffering, 读超时 3600s |
| `/pentad/` | 静态 `/var/www/apps/pentad` | Pentad ETF 日度复盘前端; SPA fallback; index.html no-cache |
| `/pentad/assets/` | 静态 + immutable | |
| `/pentad/api/` | 反代 `127.0.0.1:8013/api/` | FastAPI; 关 buffering, 读超时 3600s |
| `/housework/` | 静态 `/var/www/apps/housework` | 她的时间账本(家务与工作量周报); SPA fallback; index.html no-cache |
| `/housework/assets/` | 静态 + immutable | 构建时 `VITE_APP_BASE=/housework/` |
| `/housework/api/` | 反代 `127.0.0.1:8014/api/` | Flask + gunicorn(systemd `housework.service`); 读超时 120s |

## 应用分类(导航页按此分组)

| 分类 | 应用 |
|---|---|
| 金融 | resonance(ETF 分析) · ifund(公募基金) · red-chip(高股息) · pentad(ETF 日度复盘) |
| 经济 | cn-economy-flow(中国经济资金流) |
| 实业 | hezhou-charging(贺州充电桩) |
| 生活 | housework(她的时间账本 · 家务与工作量周报) |
| 管理(置顶) | deploy-center(部署中心) |

> 分类字段 `category` 存于 deploy-center 的 `projects.json`, 由 `/ops/api/apps` 返回, 导航页据此分组。

- 80 端口唯一入口; 后端服务(8001/8010/8011/8013/8014/8090/8092)均只监听 127.0.0.1
- 带哈希的静态资源长缓存,index.html 强制 no-cache(部署即生效)
- gzip 已开启(html/css/js/json/svg)
