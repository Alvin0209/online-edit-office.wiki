# 欢迎来到 Online Edit Office（云协办公）Wiki

**Online Edit Office** 是一套 **100% 纯宽松开源协议（MIT / Apache-2.0 / BSD-3-Clause / ISC / PostgreSQL）** 的企业级多人实时协同办公全家桶，单仓库覆盖 **Word 协同文档、Excel 公式电子表格、PPT 矢量演示文稿、PDF 虚拟化阅读与批注** 四大核心场景。

> 当前正式版本：**`v0.3.3`** · 🚀 **[在线免费体验 Live Demo（GitHub Pages）](https://alvin0209.github.io/online-edit-office/)** · 无 GPL / AGPL / SSPL 传染风险 · 支持企业自由商用、私有化部署与闭源二次集成。

---

## 🧭 文档导航

| 模块 | 说明 |
| :--- | :--- |
| **[🏛️ 系统架构与 Y.Doc 契约](Architecture-and-YDoc-Contract)** | 三层服务拓扑、统一 `Y.Doc` 命名空间设计、服务端二进制 RBAC 防越权、L1 WAL + L2 Zstd 快照与 Epoch 纪元安全回滚 |
| **[⚙️ 四大协同引擎深度解析](Four-Engines-Deep-Dive)** | Word (TipTap)、Excel (Univer + 独立公式 Worker + 10 套 MIT 模板)、PPT (元素级 CRDT 矢量引擎)、PDF (PDF.js 虚拟滚动 + 双模式导出) 的实现细节 |
| **[🏢 组织架构与并发冲突治理](Organization-and-Concurrency)** | 多级部门/小组/目录树、`FOR KEY SHARE / FOR UPDATE` 全局锁序、乐观锁 `409 MOVE_CONFLICT` 冲突弹窗与 SSE 实时同步 |
| **[🔍 独立 URL 在线预览（iframe 接入）](URL-Preview-Module)** | 零数据库无状态 URL 在线预览、iframe 参数表、postMessage 联动与 Nginx 代理模板 |
| **[🔌 API 与 SSE 事件参考](API-Reference)** | 完整 REST 接口列表、身份鉴权头、`409` 冲突响应结构、图片直传与 `/api/events` SSE 推送协议 |
| **[🚀 私有化部署与运维指南](Deployment-and-Operations)** | Docker Compose 一键启动、Windows/Linux 裸机部署、环境变量说明、SQL 迁移与 Nginx/Caddy 反向代理配置 |
| **[⚡ 多人并发压测与性能调优](Performance-Benchmarks)** | 四引擎 25 人并发压测数据、48 路洪峰 Chromium 主线程 LongTask 实测与内置 `?perf=1` 性能探针用法 |
| **[⌨️ 快捷键与商用工作台手册](Keyboard-Shortcuts-and-UX)** | `Ctrl+K` 命令指挥台、右键菜单、深色主题、Word `/` 斜杠命令、PPT 磁吸参考线、PDF 划词批注与锚点 `@成员` 评论 |
| **[📜 开源协议合规与演进路线](License-Compliance-and-Roadmap)** | 全栈依赖协议白名单审查规范、上游开源社区致谢以及 `v0.3+` 演进规划 |

---

## ✨ 最新版本亮点（`v0.3.2` → `v0.3.3`）

- **性能与工程深度调优（`v0.3.3`）**：
  - 剔除 `@univerjs/engine-render` 75 个冷门连字符语言包，Vite 生产构建耗时降低 **56.6%**（`52.08s → 22.62s`），构建产物精简 **73 个文件 / -4.24 MB (-21.7%)**；
  - 零依赖原生 Node `zlib`（Brotli/Gzip）Fastify 响应压缩，`/api/docs` 线上传输缩小 **89.7%**；协同 WAL 刷盘合并单条原子 SQL；
  - 新增 `npm run test:office:fidelity`（7 份 MIT Open-XML-SDK 真实 `.docx/.xlsx` 回归探针，覆盖 37,523 单元格性能表、样式、表格、条件格式与分页符）及完整富样式 `.xlsx` 导出与 `deleteColumns` 协同删除列；
  - 新增全局 React `ErrorBoundary` 与后端离线一键重连保护，消除 React 19 切换 Excel/PPT 时的同步卸载告警。
- **商用级单行工作台与护眼暗色体验（`v0.3.3`）**：
  - 顶栏重构为 **52px 单行商业级结构**（主 CTA `分享` + `评论` + `历史` + `···` 溢出菜单），收紧侧边栏密度与单行筛选胶囊，悬浮展示文档操作条释放完整标题宽度，全面统一自定义暗色滚动条、`:focus-visible` 焦点环、`prefers-reduced-motion` 与响应式断点；
  - Word 暗色模式采用护眼纸张表面保障 `.docx` 原生深色标题与表格 100% WCAG AAA 可读性，Word/PDF 默认视图在 `1440×900` 与 `1200×760` 下零横向裁剪。
- **企业级 OOXML 高保真还原 & 水印防篡改预览（`v0.3.2`）**：直通 OOXML Excel/PPT 解析器、Univer 5 大 Apache-2.0 扩展插件、`POST /api/preview/ticket` 不透明票据与双色自愈防截屏水印。
- **企业组织架构与零冲突并发治理（`v0.2.0` → `v0.2.1`）**：支持无限级 `部门 → 小组 → 目录` 管理、子树递归筛选、批量归档；PostgreSQL 全局锁序杜绝“迁移 vs 删除目录”外键 500 报错，配合乐观锁 `409 MOVE_CONFLICT` 弹窗与 `/api/events` SSE 跨标签实时同步。
- **顶级商用工作台交互**：`Ctrl+K` 全局 Spotlight 命令面板、桌面级右键菜单、`?doc=<id>` URL 深度分享链接、可拖拽调宽/折叠侧栏（`Ctrl+\`）、全引擎沉浸式亮/暗双主题、非阻塞玻璃态 Toast 与锚点线程评论（`@成员` 提醒）。
- **四大引擎深度打磨**：
  - **Word**：选中浮动 BubbleMenu、`/` 斜杠命令块菜单、`Ctrl+V` 截图直传 S3、表格上下文微工具栏、A4 `@media print` 打印样式；
  - **Excel**：`Y.YMapEvent` 真 $O(\Delta)$ 增量同步、实时协作者单元格光标胶囊、10 套 MIT 开源中文企业模板、纯对象 `structuredClone` 独立公式 Web Worker（零报错）；
  - **PPT**：元素级零冲突 CRDT（同页并发改不同元素零覆盖）、6px 智能磁吸激光参考线、缩略图拖拽排序、在线插图与图层置顶/置底；
  - **PDF**：原生 `TextLayer` 划词浮动批注条（一键三色多行高亮/锚点评论/复制）、`Ctrl+F` 页内精确关键词高亮、无批注/含批注双模式导出。
