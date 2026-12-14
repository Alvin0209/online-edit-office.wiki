# 🏛️ 系统架构与统一 Y.Doc 契约

## 1. 总体三层架构

Online Edit Office 采用 **「前端协同工作台 + 实时 CRDT 同步面 + 业务控制面 + 纯宽松存储层」** 分离设计，既保证多人毫秒级协同，又保证权限与版本历史的强一致性。

```mermaid
flowchart LR
  subgraph Client["前端协同工作台 (React 19 + Vite 6 · :4120)"]
    UI["组织架构 / Ctrl+K 命令台 / 暗黑主题 / SSE 实时同步"]
    W["Word (TipTap + A4 + BubbleMenu)"]
    X["Excel (Univer + Formula Web Worker)"]
    P["PPT (元素级 CRDT 矢量引擎)"]
    F["PDF (PDF.js 虚拟滚动 + TextLayer)"]
    IDB["y-indexeddb (按 userId 隔离离线缓存)"]
    UI --> W & X & P & F
    W & X & P & F <--> IDB
  end

  subgraph Sync["实时协同同步面 (Hocuspocus OSS · :4101 / 内控 :4102)"]
    HP["WebSocket Gateway + JWT 鉴权"]
    RBAC["Yjs 二进制字段级 RBAC 拦截"]
    WAL["L1 微批 WAL + L2 Zstd 自动压实"]
    HP --> RBAC --> WAL
  end

  subgraph API["业务控制面 (Fastify 5 · :4000)"]
    REST["组织架构 / 文档 CRUD / 乐观锁迁移 / 导入 / 模板库"]
    SSE["GET /api/events 实时工作台事件广播"]
    SNAP["快照预览 & Epoch 纪元安全回滚"]
  end

  subgraph Infra["纯宽松协议基础设施"]
    PG[("PostgreSQL 16\n组织树 / 文档 / ACL / WAL / Zstd 快照")]
    VK[("Valkey 8\n多节点 Pub/Sub 广播")]
    S3[("SeaweedFS S3\nPDF原件 / 内嵌媒体 / 大快照")]
  end

  Client <-->|"Yjs CRDT 增量帧 / Awareness"| HP
  Client <-->|"REST API / SSE"| REST & SSE
  WAL <--> PG
  HP <--> VK
  REST & SNAP <--> PG
  REST & WAL <--> S3
```

---

## 2. 统一 `Y.Doc` 命名空间契约

四种文档类型共用同一套根 `Y.Doc` 结构（定义于 `packages/shared-schema/src/ydoc-contract.ts`），使后端 WAL 存储、快照压缩、权限拦截与版本回滚完全引擎无关：

| 根键名 (`YDOC_ROOTS`) | Yjs 类型 | 适用文档 | 用途说明 |
| :--- | :--- | :--- | :--- |
| `meta` | `Y.Map` | 全部 | `schemaVersion`、`docId`、`docType`、`title`、`docEpoch`、`baseAssetId` |
| `prosemirror` | `Y.XmlFragment` | Word (`doc`) | TipTap / ProseMirror 协同富文本树 |
| `workbook` | `Y.Map` | Excel (`sheet`) | 稳定行列逻辑 ID（`rowOrder`/`colOrder`）+ 稀疏 `cells` 映射 + `styles` |
| `slides` | `Y.Map` | PPT (`slide`) | 幻灯片顺序、基准 `pages` 与逐元素零冲突叠加层 |
| `pdfLayers` | `Y.Map` | PDF (`pdf`) | 归一化 `[0..1]` 坐标高亮、RDP 抽稀墨迹与便利贴批注 |
| `comments` | `Y.Map` | 全部 | 锚点引用、嵌套线程回复、`@成员` 提醒与解决状态 |
| `assets` | `Y.Map` | 全部 | 文档引用的 S3 媒体资源清单（用于 GC 引用计数） |

### 单人隔离撤销（Per-User Undo）
每个引擎仅为当前用户的本地写入 origin（`local-doc` / `local-univer` / `local-slide` / `local-pdf`）创建独立 `Y.UndoManager`，确保多人并发编辑同一文档时，按 `Ctrl+Z` 只撤销自己的操作，绝不误撤同事的修改。

---

## 3. 服务端二进制级 RBAC 防越权

内置四级文档角色：`owner`（所有者）、`editor`（编辑者）、`commenter`（评论者）、`viewer`（仅查看）。

- **前端只是辅助体验，安全边界在服务端**：Hocuspocus 在 `beforeHandleMessage` 阶段调用 `@online-office/shared-schema` 中的 `validateUpdateForRole()`，直接解包客户端上行的 Yjs 二进制更新帧并解析其涉及的根命名空间：
  - `viewer`：禁止一切文档写入帧（仅允许读取同步与心跳）；
  - `commenter`：仅允许写入 `comments`（及 PDF 批注场景的 `pdfLayers`），**严禁篡改 `prosemirror` / `workbook` / `slides` 正文**；
  - `editor` / `owner`：允许编辑正文与评论，管理 ACL / 永久删除由控制面 API 强制校验 `owner`。

---

## 4. L1 微批 WAL + L2 Zstd 快照 + Epoch 纪元安全回滚

### 分层持久化
1. **L1 微批 WAL (`doc_yjs_updates`)**：Hocuspocus 将高频 CRDT 增量帧在内存合并为微批写入 PostgreSQL，大幅降低磁盘 IOPS 与行膨胀。
2. **L2 Zstd 压实快照 (`doc_snapshots`)**：达到操作阈值、用户主动 `Ctrl+S` 或房间闲置时，自动使用 Node.js 原生 **Zstandard (Zstd)** 压实完整 `Y.Doc` 状态（超过阈值的超大快照自动卸载至 SeaweedFS S3），并记录 `compacted_up_to_seq` 指针。

### 为什么需要 `doc_epoch` 纪元号防污染回滚？
在 CRDT 系统中，如果用户 A 处于离线状态，此时用户 B 将文档回滚到了旧版本，传统方案在 A 重新联网后会把离线缓存的旧 CRDT 变更重新合并进来，导致“回滚失效（历史污染）”。

Online Edit Office 的解决方案：
1. 回滚前先自动生成一张 **保护快照（`pre_rollback_safety`）**；
2. 服务端基于目标历史快照生成全新初始状态，并将 `documents.doc_epoch` 原子递增（如 `epoch 1 → epoch 2`）；
3. 控制面调用 Hocuspocus 内部控制接口关闭旧纪元房间，并通过 WebSocket 广播 `EPOCH_CHANGED` 事件；
4. 所有在线端收到通知后无缝切换至新纪元房间，且 `y-indexeddb` 按 `${docId}:${docEpoch}:${userId}` 隔离缓存，**离线旧纪元客户端重连时被直接拒绝合并并引导加载最新纪元**，彻底杜绝历史回写污染。
