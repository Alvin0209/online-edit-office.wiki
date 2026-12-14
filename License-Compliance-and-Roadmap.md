# 📜 开源协议合规与演进路线

## 1. 纯宽松协议铁律（Zero GPL / AGPL / SSPL）

Online Edit Office 自身采用 **[MIT License](https://github.com/Alvin0209/online-edit-office/blob/main/LICENSE)** 开源，并在选型与贡献准入中严格执行 **纯宽松协议白名单**：

- **允许引入**：`MIT`、`Apache-2.0`、`BSD-2-Clause`、`BSD-3-Clause`、`ISC`、`PostgreSQL License`、`0BSD`、`CC0-1.0`
- **严格禁止**：`GPL`、`LGPL`、`AGPL`、`SSPL`、商业闭源试用 SDK 或带病毒式传染条款的插件

### 核心开源依赖致谢矩阵

| 层级 | 核心开源项目 | 开源协议 |
| :--- | :--- | :---: |
| 前端框架与工程化 | [React 19](https://github.com/facebook/react) · [TypeScript](https://github.com/microsoft/TypeScript) · [Vite 6](https://github.com/vitejs/vite) · [Lucide Icons](https://github.com/lucide-icons/lucide) | MIT / Apache-2.0 / ISC |
| 实时协同 CRDT | [Yjs](https://github.com/yjs/yjs) · [Hocuspocus OSS](https://github.com/ueberdosis/hocuspocus) · [y-indexeddb](https://github.com/yjs/y-indexeddb) | MIT |
| Word 文档引擎 | [TipTap OSS](https://github.com/ueberdosis/tiptap) · [ProseMirror](https://github.com/ProseMirror/prosemirror) · [JSZip](https://github.com/Stuk/jszip) · [Saxes](https://github.com/lddubeau/saxes) | MIT / ISC |
| Excel 电子表格引擎 | [Univer OSS](https://github.com/dream-num/univer) · [ExcelJS](https://github.com/exceljs/exceljs) | Apache-2.0 / MIT |
| PPT 演示引擎 | 自研元素级 Yjs 矢量引擎 · [PptxGenJS](https://github.com/gitbrent/PptxGenJS) · [JSZip](https://github.com/Stuk/jszip) · [Saxes](https://github.com/lddubeau/saxes) | MIT / ISC |
| PDF 阅读与批注 | [PDF.js](https://github.com/mozilla/pdf.js) · [pdf-lib](https://github.com/Hopding/pdf-lib) | Apache-2.0 / MIT |
| 后端服务与存储 | [Fastify 5](https://github.com/fastify/fastify) · [PostgreSQL 16](https://github.com/postgres/postgres) · [Valkey 8](https://github.com/valkey-io/valkey) · [SeaweedFS](https://github.com/seaweedfs/seaweedfs) | MIT / PostgreSQL / BSD-3-Clause / Apache-2.0 |

---

## 2. 版本演进路线（Roadmap）

### 已完成里程碑
- **`v0.1.0`**：Word / Excel / PPT / PDF 四大引擎统一 `Y.Doc` 架构、独立公式 Web Worker、10 套 MIT Excel 模板、服务端二进制 RBAC、L1 WAL + L2 Zstd 快照与 Epoch 安全回滚。
- **`v0.2.0`**：企业多级组织架构树、商用工作台全套升级（`Ctrl+K`、右键菜单、深色主题、URL 分享、锚点 `@成员` 评论）、四大引擎核心并发与微交互深度打磨（PPT 元素级 CRDT、Excel 真 $O(\Delta)$ 同步、Word BubbleMenu/斜杠菜单、PDF 划词批注条与页内高亮）。
- **`v0.2.1`**：组织目录并发迁移全局锁序加固、乐观锁 `409 MOVE_CONFLICT` 冲突解决弹窗与跨标签 SSE `/api/events` 实时同步。

### 规划中（`v0.3.x` 及以后）
- **企业级身份认证集成**：开箱即用的 OIDC / OAuth2 / LDAP / 钉钉 / 企业微信 / 飞书单点登录适配层；
- **部门级继承权限与共享空间**：基于 `org_nodes` 的部门默认角色继承与只读外链分享（支持密码与过期时间）；
- **多实例集群 SSE 广播**：通过 Valkey Pub/Sub 将 `/api/events` 广播能力扩展至多副本 API 节点；
- **文档全文检索引擎**：基于 PostgreSQL `pg_trgm` / 中文分词索引实现跨组织跨引擎全文检索；
- **审计日志与水印**：企业级操作审计报表、预览防截屏动态明水印与导出安全策略。

---

## 3. 参与贡献

欢迎通过 Issue 与 Pull Request 一起完善 Online Edit Office：
1. Fork 仓库并基于 `main` 创建规范分支（`feat/...` 或 `fix/...`）；
2. 遵循 Conventional Commits 提交规范与严格 TypeScript 风格；
3. 提交前确保 `npm run build` 与 `npm test` 全部通过；
4. 新增第三方依赖务必确保符合纯宽松协议白名单。
