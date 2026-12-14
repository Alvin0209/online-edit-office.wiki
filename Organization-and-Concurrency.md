# 🏢 组织架构与并发冲突治理

自 `v0.2.0` / `v0.2.1` 起，Online Edit Office 引入了完整的企业多级组织架构目录树，并对多人并发迁移文档与删除目录等复杂竞态场景做了数据库级与 UI 级闭环治理。

---

## 1. 多级组织架构数据模型

迁移脚本位于 `infra/migrations/003_org_structure.sql`：

- **`org_nodes` 表**：支持无限级自关联树（`parent_id REFERENCES org_nodes(id) ON DELETE CASCADE`），内置三种语义节点类型：`department`（部门）、`team`（小组）、`folder`（项目目录），支持自定义 `sort_order`。
- **`documents.parent_folder_id` 外键**：关联 `org_nodes(id) ON DELETE SET NULL`；未归属任何节点时为 `NULL`（归入「未归类文档」）。
- **子树递归查询**：点击任意部门或小组时，`GET /api/docs?orgNodeId=<id>` 通过 PostgreSQL `WITH RECURSIVE` 递归聚合该节点及所有下级目录的文档，左侧树节点实时显示含子目录的总文档数。

---

## 2. 并发迁移与删除目录的竞态治理（`v0.2.1`）

在多人同时整理企业文件目录时，存在三类经典高并发风险：
1. **A 与 B 同时把同一篇文档迁移到不同部门**（传统 REST 方案会静默 Last-Write-Wins 覆盖，先写者毫不知情）；
2. **A 与 B 反序批量迁移重叠文档集**（`[doc1, doc2]` vs `[doc2, doc1]`，若无确定锁序可能死锁）；
3. **A 将文档迁入目录 T 的瞬间，B 删除了目录 T**（传统“先 SELECT 校验再 UPDATE”存在 TOCTOU 窗口，易炸出 PostgreSQL `23503` 外键 `HTTP 500`，或触发 `ON DELETE SET NULL` 绕过父目录继承保护）。

### 解决方案一：严格全局锁序 + `FOR KEY SHARE` / `FOR UPDATE`

在 `apps/api/src/index.ts` 中，所有涉及组织目录与文档归属的事务强制遵循 **全局统一锁序（Rank 1 `org_nodes ORDER BY id` → Rank 2 `documents ORDER BY id`）**：

| 接口 | 对 `org_nodes` 加锁 | 对 `documents` 加锁 | 并发效果 |
| :--- | :--- | :--- | :--- |
| `PATCH /api/docs/:docId` | 目标节点 `FOR KEY SHARE` | 目标文档 `FOR UPDATE` | 千人并发迁入同一部门**互不阻塞**；与删除节点严格互斥 |
| `POST /api/docs/batch-move` | 目标节点 `FOR KEY SHARE` | 批量文档 `ORDER BY id ASC FOR UPDATE` | 反序批量迁移**零死锁、零撕裂** |
| `DELETE /api/org-nodes/:nodeId` | 递归子树 `ORDER BY id ASC FOR UPDATE` | 子树下所有文档 `ORDER BY id ASC FOR UPDATE` | 原子完成“文档安全晋升至上级目录 + 删除节点”，彻底消除 `HTTP 500` 与掉回「未归类」 |

同时在 `catch` 分支兜底拦截 PostgreSQL 错误码 `23503`，优雅返回 `HTTP 409 ORG_NODE_DELETED`。

### 解决方案二：乐观锁冲突检测（`HTTP 409 MOVE_CONFLICT`）

前端在打开 `MoveDocModal`、发起批量归档或开始拖拽文档时，会锁定当前已知的 `expectedParentFolderId`（或 `expectedParentFolders` 映射表）并随请求提交：

- 若服务端在加锁读取文档行时发现当前 `parent_folder_id` 与调用方预期不一致（且未传 `forceMove: true`），事务立即回滚并返回 **`HTTP 409 Conflict`**：
  ```json
  {
    "statusCode": 409,
    "code": "MOVE_CONFLICT",
    "message": "文档「年度预算表」刚刚已被 李华（编辑者） 移至「综合管理部 / 财务与预算组」",
    "currentParentFolderId": "a0000000-0000-4000-8000-000000000301",
    "currentOrgPath": ["综合管理部", "财务与预算组"],
    "movedByName": "李华（编辑者）"
  }
  ```
- 前端 `MoveDocModal` 收到 `409 MOVE_CONFLICT` 后，在弹窗内展示清晰的琥珀色冲突卡片，由用户自主决定：
  - **「保留他人调整（同步最新）」**：放弃本次移动并同步最新目录；
  - **「仍移至我选的部门（覆盖）」**：携带 `forceMove: true` 明确覆盖。

### 解决方案三：跨标签 SSE 实时工作台同步（`GET /api/events`）

任何成员完成文档迁移、重命名、新建、删除或增删组织节点后，API 立即通过零依赖 SSE 通道广播 `workspace` 事件：
- 其他在线标签页无需刷新，自动防抖更新左侧组织树计数与文档列表；
- 若正在编辑的文档被同事迁移至新部门，顶部部门胶囊**原地无闪烁刷新**并弹出右上角非阻塞 Toast，正在进行的 Word/Excel/PPT/PDF 协同编辑**零中断**。
