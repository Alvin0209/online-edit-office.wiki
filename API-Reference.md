# 🔌 API 与 SSE 事件参考

业务控制面默认运行在 **`http://localhost:4000`**（前端 Vite 在 `4120` 端口通过 `/api` 代理转发）。

---

## 1. 通用鉴权请求头

开发演示模式通过请求头 `X-User-Id` 指定操作者 UUID（生产集成企业 SSO/OIDC 时，在 `resolveCurrentUser()` 中替换为 JWT / Session 解析即可）：

```http
X-User-Id: 11111111-1111-4111-8111-111111111111
Content-Type: application/json
```

---

## 2. 核心 REST 接口清单

### 健康检查与用户
| 方法与路径 | 说明 |
| :--- | :--- |
| `GET /health` | 检查 API 与 PostgreSQL 连通性 |
| `GET /api/users` | 获取工作区演示成员列表（所有者 / 编辑者 / 评论者 / 仅查看） |

### 组织架构树（`org_nodes`）
| 方法与路径 | 说明 |
| :--- | :--- |
| `GET /api/org-nodes` | 获取完整组织架构树、每个节点的直属/递归文档计数及 `allDocCount` / `unassignedDocCount` |
| `POST /api/org-nodes` | 新建部门 / 小组 / 目录（`{ name, parentId?, nodeType? }`） |
| `PATCH /api/org-nodes/:nodeId` | 重命名、调整排序或移动节点（含防成环校验） |
| `DELETE /api/org-nodes/:nodeId` | 原子删除节点及子树，自动安全保留其下所有文档并晋升至父节点 |

### 文档管理、导入与乐观锁迁移
| 方法与路径 | 权限要求 | 说明 |
| :--- | :---: | :--- |
| `GET /api/docs` | 已登录 | 列出可见文档，支持 `scope=active\|trash`、`docType`、`q`、`starred=true`、`orgNodeId`（含 `unassigned`）、`includeSubtree` |
| `POST /api/docs` | 已登录 | 新建 Word/Excel/PPT/PDF 文档（可选 `templateId`、`parentFolderId` 或直接携带上传文件） |
| `POST /api/docs/import` | 已登录 | 通用文件导入（自动识别 `.docx` / `.xlsx` / `.pptx` / `.pdf` 并高保真转换） |
| `GET /api/templates/excel` | 公开 | 获取内置 10 套 MIT 开源企业级 Excel 模板元数据 |
| `GET /api/docs/:docId/open` | `viewer+` | 打开文档，返回元数据、`orgPath`、当前角色及短期协同 `collabToken` (JWT) |
| `PATCH /api/docs/:docId` | `editor+` | 修改标题、星标或迁移目录；传入 `expectedParentFolderId` 开启乐观锁冲突检测（冲突返回 `409 MOVE_CONFLICT`），`forceMove: true` 强制覆盖 |
| `POST /api/docs/batch-move` | `editor+` | 批量归档迁移（支持 `expectedParentFolders` 映射表乐观锁与 `forceMove`） |
| `POST /api/docs/:docId/duplicate` | `editor+` | 深度克隆文档最新状态与归属目录 |
| `DELETE /api/docs/:docId` | `editor+` | 软删除移入回收站并关闭协同房间 |
| `POST /api/docs/:docId/recover` | `editor+` | 从回收站恢复文档 |
| `DELETE /api/docs/:docId/permanent` | `owner` | 彻底清除回收站中的文档与快照 |

### 权限（ACL）、快照与资源上传
| 方法与路径 | 权限要求 | 说明 |
| :--- | :---: | :--- |
| `GET /api/docs/:docId/acl` | `viewer+` | 查看文档协作成员与角色 |
| `PUT /api/docs/:docId/acl` | `owner` | 授予或变更协作者角色（`owner / editor / commenter / viewer`） |
| `GET /api/docs/:docId/snapshots` | `viewer+` | 列出历史版本快照时间线 |
| `POST /api/docs/:docId/snapshots` | `editor+` | 主动创建里程碑快照（`Ctrl+S` 触发） |
| `GET /api/docs/:docId/snapshots/:snapId/preview` | `viewer+` | 预览指定历史快照内容 |
| `POST /api/docs/:docId/snapshots/:snapId/restore` | `owner` | 创建保护快照并晋升 `doc_epoch` 执行安全回滚 |
| `POST /api/assets/upload` | 已登录 | 通用图片上传（PNG/JPG/WebP/GIF/SVG，≤15MB），落盘 SeaweedFS S3，返回 `{ assetId, url }` |
| `GET /api/assets/:assetId` | 公开/会话 | 读取 S3 资源（支持 `HTTP 206 Range` 流式分片读取大 PDF） |

---

## 3. 实时工作台事件流（SSE `GET /api/events`）

连接 `GET /api/events` 后，服务端首先发送 `event: ready`，每 25 秒发送 `: ping` 保活心跳；当发生组织或文档元数据变更时，推送 `event: workspace`：

```json
{
  "type": "doc.moved",
  "actorId": "22222222-2222-4222-8222-222222222222",
  "actorName": "李华（编辑者）",
  "ts": 1797232952184,
  "docId": "d381529c-4738-4705-957c-13aa2e67e9a3",
  "docIds": ["d381529c-4738-4705-957c-13aa2e67e9a3"],
  "docTitles": ["年度预算看板"],
  "parentFolderId": "a0000000-0000-4000-8000-000000000301",
  "orgPath": ["综合管理部", "财务与预算组"]
}
```

支持的 `type` 枚举：`doc.moved`、`doc.updated`、`doc.created`、`doc.deleted`、`doc.restored`、`org.changed`。


---

## 独立 URL 文件在线预览接口（`v0.3.0` 新增，无数据库依赖）

| 端点 | 方法 | 说明 |
| :--- | :---: | :--- |
| `/api/preview/resolve` | `GET` / `POST` | 按远程 `url` / `urlB64` 拉取并解析文件（支持 LRU 缓存、五级格式嗅探与 `POST` 自定义上游请求头） |
| `/api/preview/file/:cacheId` | `GET` | 字节流直出缓存原件（支持 HTTP `206 Range` 分片、`?download=1` 原件下载及 `CSP: frame-ancestors *`） |
| `/api/preview/asset/:cacheId/:assetId` | `GET` | 内存直出 `.docx` / `.pptx` 内嵌图片资产 |
| `/api/preview/health` | `GET` | 健康检查、缓存计数与支持格式清单 |

> 完整参数与 `iframe` 接入代码请参阅 **[独立 URL 在线预览模块指南](URL-Preview-Module)**。
