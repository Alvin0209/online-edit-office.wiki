# 🚀 私有化部署与运维指南

## 1. 运行环境要求

- **Node.js 22+**（强烈推荐 **Node.js 24**，原生支持 `zlib.zstdCompressSync` / `zstdDecompressSync` 高压缩比快照）
- **PostgreSQL 16+**（存储组织树、文档元数据、ACL、WAL 与快照）
- **SeaweedFS S3**（存储 PDF 原件、Word/PPT 图片媒体与大体积快照；任何兼容 S3 协议的纯宽松存储亦可无缝替换）
- **Valkey 8**（多实例横向扩展 Hocuspocus 协同节点时的 Pub/Sub 总线；单节点部署时可选）

---

## 2. Docker Compose 一键部署（推荐）

```bash
# 1. 克隆代码并安装依赖
git clone https://github.com/Alvin0209/online-edit-office.git
cd online-edit-office
npm ci

# 2. 生成环境配置（生产环境务必修改 JWT_SECRET、数据库密码与 S3 密钥）
cp .env.example .env

# 3. 拉起纯宽松协议基础设施（支持通过 DATA_DIR 指定数据盘挂载路径）
# 例：DATA_DIR=/data/online-office npm run infra:up
npm run infra:up

# 4. 按序执行全部数据库迁移（001 基础表 + 002 回收站/星标 + 003 组织架构树）
npm run db:migrate

# 5. 开发模式全栈启动（自动构建 shared-schema 并拉起 Web :4120 / API :4000 / Collab :4101）
npm run dev
```

### 生产模式构建与运行

```bash
npm run build
node apps/collab/dist/index.js &
node apps/api/dist/index.js &
npm run preview --workspace=@online-office/web
```

---

## 3. 核心环境变量说明（`.env`）

| 变量名 | 默认示例值 | 说明 |
| :--- | :--- | :--- |
| `DATABASE_URL` | `postgres://office:...@127.0.0.1:5432/online_office` | PostgreSQL 16 连接串 |
| `VALKEY_URL` | `redis://127.0.0.1:6379` | Valkey 8 连接地址（单节点离线不阻断启动） |
| `S3_ENDPOINT` | `http://127.0.0.1:8333` | SeaweedFS S3 端点 |
| `S3_BUCKET` | `online-office-assets` | 对象存储桶名称 |
| `S3_ACCESS_KEY` / `S3_SECRET_KEY` | 见 `infra/seaweedfs/s3.json` | S3 访问密钥（生产请替换强随机值） |
| `API_PORT` | `4000` | Fastify 控制面监听端口 |
| `COLLAB_PORT` | `4101` | Hocuspocus WebSocket 协同端口 |
| `COLLAB_INTERNAL_PORT` | `4102` | 协同节点内部回滚/关房控制端口（**仅绑定 `127.0.0.1`**，切勿暴露公网） |
| `JWT_SECRET` | `change-me-in-production` | 协同 JWT 签名密钥（生产至少 32 字节随机串） |

---

## 4. 生产 Nginx 反向代理参考配置

生产环境下使用 Nginx 统一代理静态页面、REST API、**SSE 事件流**与 **WebSocket 协同通道**，务必关闭 `/api/events` 的代理缓冲并放开 WebSocket 长连接超时：

```nginx
server {
  listen 443 ssl http2;
  server_name office.example.com;

  client_max_body_size 50m;

  # 前端静态产物 (apps/web/dist)
  location / {
    root /var/www/online-edit-office/apps/web/dist;
    try_files $uri $uri/ /index.html;
  }

  # SSE 实时事件流（必须关闭 buffering，避免事件滞留）
  location = /api/events {
    proxy_pass http://127.0.0.1:4000;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 3600s;
    chunked_transfer_encoding on;
  }

  # 业务控制面 REST API
  location /api/ {
    proxy_pass http://127.0.0.1:4000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }

  # Hocuspocus Yjs WebSocket 实时协同通道
  location /collab {
    proxy_pass http://127.0.0.1:4101;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 3600s;
  }
}
```
