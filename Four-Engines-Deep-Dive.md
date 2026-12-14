# ⚙️ 四大协同引擎深度解析

Online Edit Office 坚持 **「本机桌面办公软件级 1:1 视觉还原 + 60FPS 多人流畅协同」** 目标，对四大核心引擎分别进行了深度工程优化。

---

## 1. Word 协同文档（TipTap OSS + 自研 OOXML `.docx` 引擎）

- **核心位置**：`apps/web/src/components/DocTipTapPane.tsx`、`apps/api/src/file-importer.ts`
- **排版与大文档流畅度**：
  - 支持 **真实 A4 纸张模式**（794px 标准宽度 + 纸张阴影 + 真实页边距）与流式阅读切换，75%–150% 缩放；
  - 左侧可折叠 **自动文档大纲**（H1–H3 节流刷新，点击平滑定位）与实时字数统计；
  - 结合 CSS `content-visibility: auto`，10 万字超长文档边接收 12 人并发写入边打字仍保持 **0 次主线程长任务（>50ms）**；
  - 内置 `@media print` 专用打印样式，浏览器打印 / 另存 PDF 自动隐藏全部工具栏并精准响应分页符。
- **商用编辑体验**：
  - **Floating BubbleMenu**：划词选中文本自动弹出深色浮动条，支持加粗/斜体/下划线/删除线/标红/高亮与一键 **「评论」**（自动携带原文摘录至右侧评论区）；
  - **`/` 斜杠命令菜单**：在段落输入 `/` 呼出 11 类内容块插入面板（H1–H3、无序/有序列表、任务清单、3×3 表格、上传图片、引用块、代码块、分页符），支持 `↑ / ↓ / Enter / Esc` 纯键盘操作；
  - **截图粘贴与拖拽插图**：支持 `Ctrl+V` 直接粘贴剪贴板截图或拖拽图片，自动调用 `POST /api/assets/upload` 落盘 SeaweedFS S3 并生成协同图片节点；
  - **表格上下文微工具栏**：光标进入表格自动显示快捷条（下方插行、右侧插列、合并/拆分单元格、删行、删列、删除表格）。
- **1:1 `.docx` 导入与导出**：纯 MIT/ISC（JSZip + Saxes）解析 `styles.xml` 样式继承、字号/颜色/高亮、对齐/首行缩进/行距、超链接、分页符、`gridSpan/vMerge` 合并底纹表格与内嵌媒体图片。

---

## 2. Excel 电子表格（Univer OSS + 独立公式 Web Worker + 10 套 MIT 模板）

- **核心位置**：`apps/web/src/components/UniverSheetPane.tsx`、`apps/web/src/workers/univer.worker.ts`、`packages/shared-schema/src/univer-bridge.ts`、`packages/shared-schema/src/excel-templates.ts`
- **稳定逻辑 ID 抗行列漂移模型**：
  - 不使用易冲突的 `row:col` 数字坐标，而是为每一行/每一列分配稳定唯一逻辑 ID（`rowOrder` / `colOrder`），单元格键为 `rowId:colId`；
  - 多人并发插行/插列时，远端单元格坐标自动按逻辑 ID 重映射，绝不发生数据错位覆盖。
- **零阻塞性能优化**：
  - **独立公式 Web Worker**：`univer.worker.ts` 运行 Univer 公式计算引擎，彻底释放 UI 主线程；`toWorkbookSnapshot()` 保证输出 100% `structuredClone` 兼容纯对象，避免跨线程传输异常；
  - **真 $O(\Delta)$ 增量同步**：消费 `Y.YMapEvent` 变更键并结合缓存的 `rowId / colId → visualIndex` 映射表，只将实际变更的单元格在单帧 `requestAnimationFrame` 内原子重放至 Univer Canvas；
  - **32ms 出站微批**：本地连续输入或拖拽填充自动合并为单次 Yjs 事务，不阻塞 60FPS 绘制；
  - **ExcelJS 按需懒加载**：仅在用户点击「导出 Excel」时动态导入，大幅缩短表格首屏打开时间。
- **协作者位置感知**：通过 `provider.awareness` 广播并展示在线协作者当前单元格胶囊（如 `李华 D4`），点击一键跳转定位。
- **内置 10 套纯 MIT 开源中文企业模板**：项目甘特图、年度部门预算看板、团队 OKR/KPI 考核、销售漏斗 CRM、仓储安全库存预警、研发 Bug 追踪、员工考勤薪资表、商业项目报价单、产线 OEE 日报、团队周排班表（全部含多表联动公式与专业配色）。

---

## 3. PPT 矢量演示（元素级 CRDT 引擎 + 1:1 `.pptx` 还原）

- **核心位置**：`apps/web/src/components/SlideDeckPane.tsx`、`packages/shared-schema/src/slide-bridge.ts`、`apps/api/src/file-importer.ts`
- **元素级零冲突 CRDT**：
  - `SlidesYjsModel` 在基准 `pages` 之上叠加逐元素独立 `Y.Map` 层（`elemOverlays` / `elemAdded` / `elemDeleted` / `elemOrder`），100% 兼容历史快照；
  - 两名协作者离线或在线同时修改**同一页幻灯片上的不同元素**（或同时新增卡片），合并后零 LWW 覆盖，已由 `schema.test.ts` 回归测试严格保障。
- **专业设计交互与放映**：
  - **智能磁吸对齐参考线**：拖拽元素时在 6px 阈值内自动吸附画布中心线、安全边距与兄弟元素边/中线，显示洋红色激光参考线（按住 `Alt` 临时关闭磁吸）；
  - **完整画布编辑能力**：左侧缩略图拖拽重排页序、工具栏直传 S3 **「插图」**、**「置于顶层 / 置于底层」** Z-Order 图层调节、**`F5` 全屏演示放映**（键盘翻页与演播控制）。
- **1:1 `.pptx` 导入与导出**：还原母版/主题色、线性渐变背景、矢量图形（六边形/箭头/圆角卡片/流程连线）、内嵌 SVG 柱状图、`srcRect` 图片裁剪、逐边边框表格、页内超链接跳转与演讲者备注，并支持 PptxGenJS 标准 `.pptx` 导出。

---

## 4. PDF 阅读与协同批注（PDF.js 虚拟滚动 + `pdf-lib` 双模式导出）

- **核心位置**：`apps/web/src/components/PdfAnnotatorPane.tsx`、`packages/shared-schema/src/pdf-bridge.ts`
- **百页零卡顿渲染**：
  - 支持 **连续多页视口虚拟化滚动**（`IntersectionObserver` 按需挂载当前可视页及相邻缓冲页，百页 PDF 仅常驻 2 个高清 Canvas）与单页模式切换；
  - 支持 HTTP 206 Range 流式分片加载、懒加载左侧缩略图（带每页批注角标）、原生 PDF 书签目录、适应宽度、`Ctrl+滚轮` 缩放与 90° 旋转。
- **商用阅读与批注体验**：
  - **原生 `TextLayer` 划词浮动批注条**：选择模式下划选任意 PDF 文本，自动浮现深色工具条，支持黄/绿/蓝三色一键生成归一化 `[0..1]` 多行 CRDT 高亮、带原文引用的锚点评论与文本复制；
  - **跨页全文检索 + 页内精确高亮**：`Ctrl+F` 跨页搜索关键词，不仅支持上/下命中页跳转，还在命中的 `.pdf-text-layer span` 上直接叠加琥珀色精确高亮框；
  - **手绘墨迹抽稀**：自由批注笔迹采用 Ramer-Douglas-Peucker（RDP）算法抽稀，显著降低同步带宽与存储体积；
  - **双模式导出**：同时提供 **「无批注 PDF」**（下载干净原件）与 **「含批注 PDF」**（使用 `pdf-lib` 将全部高亮、矢量墨迹与中文便利贴固化烘焙至 PDF 页面）。
