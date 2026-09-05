# ng_conf — 服务器 Nginx 配置持久化管理

47.93.237.127 (Alibaba Cloud Linux) 上 nginx 配置的版本化存档与修改入口。
改动先在这里提交,再同步到服务器,保证线上配置可追溯、可回滚。

## 文件说明

| 文件 | 服务器路径 | 作用 |
|---|---|---|
| `nginx.conf` | `/etc/nginx/nginx.conf` | 主配置(事件/HTTP 基础,include conf.d) |
| `default.conf` | `/etc/nginx/conf.d/default.conf` | 三个应用统一入口: cn 在 `/`, Resonance 在 `/resonance/`, 贺州充电桩在 `/charging/` |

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
```

## 当前路由一览(2026-09-05 快照)

| 路径 | 处理 | 说明 |
|---|---|---|
| `/` | 静态 `/var/www/apps/cn` | cn-economy-flow; SPA fallback; index.html no-cache |
| `/assets/`(cn) | 静态 + 长缓存 immutable | 哈希文件名 |
| `/resonance/` | 静态 `/var/www/apps/resonance` | Resonance 前端; expires -1(每次协商) |
| `/resonance/assets/` | 静态 + immutable | |
| `/resonance/api/` | 反代 `127.0.0.1:8001/api/` | FastAPI; 关 buffering, 读超时 3600s |
| `/charging/` | 静态 `/var/www/apps/charging` | 充电桩前端; index.html no-cache |
| `/charging/assets/` | 静态 + immutable | |
| `/charging/api/` | 反代 `127.0.0.1:8090/api/` | Flask; SSE 需关 buffering |

- 80 端口唯一入口; 后端服务(8001/8090/8002)均只监听 127.0.0.1
- 带哈希的静态资源长缓存,index.html 强制 no-cache(部署即生效)
- gzip 已开启(html/css/js/json/svg)
