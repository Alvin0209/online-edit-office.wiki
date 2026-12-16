# 🔍 独立 URL 文件在线预览模块指南（iframe 一行接入）

`v0.3.0` 起，**Online Edit Office** 提供了一个**无数据库依赖、无落盘、支持内网直传 URL** 的独立在线预览模块。其他内部业务系统（OA、ERP、CRM、工单、门户）只需传入目标文件的 HTTP/HTTPS 下载地址，即可通过 `<iframe>` 嵌入式只读预览 **Word / Excel / PPT / PDF / 图片**，体验对标本机桌面软件，且 100% 遵循 MIT / Apache-2.0 / BSD 纯宽松开源协议。

---

## 1. 一行 `iframe` 接入示例

### 原生 HTML / JavaScript

```html
<iframe
  id="office-preview"
  src="http://preview.corp.local/preview?url=http%3A%2F%2Foa.corp.local%2Ffiles%2Fcontract.docx&name=%E9%87%87%E8%B4%AD%E5%90%88%E5%90%8C.docx&watermark=%E5%BC%A0%E6%98%8E%202026-12-15%20%E5%86%85%E9%83%A8%E8%B5%84%E6%96%99"
  width="100%"
  height="780"
  frameborder="0"
  allowfullscreen
></iframe>

<script>
  window.addEventListener('message', (event) => {
    if (event.data?.source !== 'online-office-preview') return;
    if (event.data.type === 'ready') {
      console.log('预览就绪:', event.data);
      // { source: 'online-office-preview', type: 'ready', fileName, previewType, cached, elapsedMs }
    } else if (event.data.type === 'error') {
      console.error('预览加载失败:', event.data.message);
    }
  });
</script>
```

### React / Vue 组件快速封装

```tsx
export function FilePreviewFrame({
  fileUrl,
  fileName,
  watermark,
  theme = 'light',
  showToolbar = true,
  allowDownload = true,
}: {
  fileUrl: string;
  fileName?: string;
  watermark?: string;
  theme?: 'light' | 'dark';
  showToolbar?: boolean;
  allowDownload?: boolean;
}) {
  const qs = new URLSearchParams({
    url: fileUrl,
    toolbar: showToolbar ? '1' : '0',
    download: allowDownload ? '1' : '0',
    theme,
  });
  if (fileName) qs.set('name', fileName);
  if (watermark) qs.set('watermark', watermark);

  return (
    <iframe
      src={`http://preview.corp.local/preview?${qs.toString()}`}
      style={{ width: '100%', height: '100%', border: 0 }}
      allowFullScreen
    />
  );
}
```

> 💡 如果目标 `fileUrl` 自身包含很多 `?`、`&` 或带鉴权 token 的复杂查询参数，也可以使用 **URL-safe Base64** 编码后改传 `?urlB64=...` 参数，彻底规避多层 URL 转义问题。

---

## 2. 完整 URL Query 参数表

| 参数 | 必填 | 默认值 | 说明 |
| :--- | :---: | :---: | :--- |
| `url` | 是（与 `urlB64` 二选一） | — | 目标文件 HTTP/HTTPS 地址（标准 `encodeURIComponent` 编码） |
| `urlB64` | 否 | — | URL-safe Base64 编码的目标地址（`+` → `-`，`/` → `_`，去尾 `=`） |
| `name` | 否 | 自动识别 | 自定义文件名及扩展名提示（例如 `报销单.xlsx`），用于无后缀下载接口 |
| `watermark` | 否 | 无 | 动态对角线防截屏水印（纯 SVG 叠加层，`pointer-events: none` 不影响滚动和翻页） |
| `toolbar` | 否 | `1` | `1` 显示顶部轻量预览栏；`0` 隐藏顶栏，实现无边框无缝融入 |
| `download` | 否 | `1` | `1` 允许点击「下载原件」；`0` 隐藏顶部下载按钮 |
| `theme` | 否 | `light` | `light`（浅色）或 `dark`（深色） |
| `refresh` | 否 | `0` | 设为 `1` 时绕过服务端 LRU 缓存强制重新拉取 |
| `ticket` | 否 | — | **（安全模式推荐）** 由后端 `POST /api/preview/ticket` 签发的短效不透明票据，传入后忽略地址栏 `url`/`watermark`/`download`/`print` |
| `print` | 否 | 跟随 `download` | `0` 拦截 `Ctrl/Cmd+P`、隐藏打印按钮并启用 `@media print` 空白遮罩 |
| `sign` / `exp` | 否 | — | 开启 `PREVIEW_SIGN_SECRET` 时的全参数 HMAC-SHA256 签名（原文 `url\|exp\|watermark\|download\|name`）与过期时间戳 |

---

## 3. 支持格式与五级智能嗅探机制

| 类别 | 支持格式 | 渲染引擎 |
| :--- | :--- | :--- |
| **Word / 文档** | `.docx`, `.md`, `.txt`, `.html`, `.json`, `.xml`, `.yaml`, `.log` 等纯文本 | TipTap OSS + 自研 OOXML 解析（内嵌图片走内存直出） |
| **Excel / 表格** | `.xlsx`, `.xlsm`, `.csv`, `.tsv` | Univer 1.6.3 OSS + 5 套官方 Apache-2.0 扩展 + 自研直出 OOXML 解析（主题色/Tint、60 套表格样式、隐藏行列/网格线、内嵌图片与图形、结构化公式、超链接、条件格式、批注、筛选） |
| **PPT / 演示** | `.pptx` | 自研矢量渲染引擎（含缩略图栏与全屏放映） |
| **PDF / 版式** | `.pdf` | PDF.js（HTTP `206 Range` 分片直出 + 缩略图 + 书签目录） |
| **图片** | `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.bmp`, `.svg` | 内置高帧率图片查看器（滚轮缩放 + 90° 旋转） |

针对类似 `http://oa.corp.local/api/attach/download?id=88291` 的**无扩展名下载接口**，后端按以下优先级自动识别文件格式：
1. URL 中显式传入的 `name` 参数后缀
2. 上游响应头 `Content-Disposition` 中的 `filename*` / `filename`
3. URL 路径后缀
4. **二进制魔数 + JSZip OOXML 内部结构检查**（例如 `%PDF-` 识别为 PDF，ZIP 包内含 `word/document.xml` 识别为 `.docx`、`xl/workbook.xml` 识别为 `.xlsx`、`ppt/presentation.xml` 识别为 `.pptx`）
5. 上游响应头 `Content-Type`

---

## 4. 后端 REST API 规范

### `GET /api/preview/resolve` & `POST /api/preview/resolve`
- **GET Query**: `?url=...&name=...&refresh=0&sign=...&exp=...`
- **POST JSON Body**（适合需要向内网文件服务器透传 `Authorization` / `Cookie` 请求头的场景）：
  ```json
  {
    "url": "http://10.1.1.20:8080/private/download?id=9527",
    "name": "财务月报.xlsx",
    "headers": {
      "Authorization": "Bearer <internal-token>"
    }
  }
  ```
- **响应体**：
  ```json
  {
    "ok": true,
    "cacheId": "a1b2c3d4e5f6...",
    "previewType": "doc",
    "fileName": "report.docx",
    "extension": ".docx",
    "mimeType": "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
    "byteSize": 13420,
    "summary": "已解析 .docx（5 段落，1 张插图）",
    "cached": false,
    "elapsedMs": 4,
    "fileStreamUrl": "/api/preview/file/a1b2c3d4e5f6...",
    "yjsUpdateV2Base64": "..."
  }
  ```

### `GET /api/preview/file/:cacheId`
- 支持标准 `Range: bytes=start-end` 请求头并返回 `HTTP 206 Partial Content`，确保大 PDF 快速首页秒开。
- 响应头自动附带 `Content-Security-Policy: frame-ancestors *`，确保跨源 `<iframe>` 畅通嵌入。
- 附加 `?download=1` 时以 `Content-Disposition: attachment` 触发原件下载。

### `GET /api/preview/asset/:cacheId/:assetId`
- 内存直出解析 `.docx` / `.xlsx` / `.xlsm` / `.pptx` 时提取的嵌入式图片，无需挂载 SeaweedFS / S3。

### `GET /api/preview/health`
- 返回当前缓存命中条目数（`cachedEntries`）、内存占用字节（`cachedBytes`）与支持格式清单。

---

## 5. 独立无库部署 & Nginx 反向代理参考

### 零数据库单进程启动

```bash
npm ci
npm run build -w @online-office/shared-schema
npm run build -w @online-office/api
npm run build -w @online-office/web

# 启动纯无状态预览后端（默认 PREVIEW_PORT=4050，无需 PostgreSQL / Valkey / SeaweedFS）
npm run start:preview
```

### Nginx 生产反向代理模板（前后端同域，推荐）

```nginx
server {
    listen 80;
    server_name preview.corp.local;

    root /opt/online-edit-office/apps/web/dist;
    index index.html;

    # 预览 API 代理至独立预览进程（或全量主 API 4000 端口）
    location /api/preview/ {
        proxy_pass http://127.0.0.1:4050;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 60s;
    }

    # SPA 前端路由回退，确保 /preview?url=... 直接命中 index.html
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

### 可选：启用 HMAC-SHA256 签名（外网或高安全场景）

内网环境默认留空 `PREVIEW_SIGN_SECRET` 即可直接传 `?url=`；如需开启防盗链签名，只需配置 `PREVIEW_SIGN_SECRET=your-secret`，调用方按如下规则计算签名：

```js
const crypto = require('crypto');
// 方式 A（最推荐）：后端签发短效不透明票据，前端只打开 previewPath（/preview?ticket=xxx）
const resp = await fetch('http://127.0.0.1:4050/api/preview/ticket', {
  method: 'POST',
  headers: {
    'content-type': 'application/json',
    'x-preview-secret': process.env.PREVIEW_SIGN_SECRET,
  },
  body: JSON.stringify({
    url: 'http://10.1.1.20:8080/files/report.docx',
    watermark: '张明 2026-12-16 内部机密',
    download: false,
    print: false,
    ttlSec: 300,
  }),
});
const { previewPath } = await resp.json();

// 方式 B：全参数 HMAC-SHA256 签名（防篡改 URL / 水印 / 下载开关 / 文件名提示）
const url = 'http://10.1.1.20:8080/files/report.docx';
const exp = Math.floor(Date.now() / 1000) + 600;
const watermark = '张明 2026-12-16 内部机密';
const download = '0';
const name = '';
const sign = crypto
  .createHmac('sha256', process.env.PREVIEW_SIGN_SECRET)
  .update(`${url}|${exp}|${watermark}|${download}|${name}`)
  .digest('hex');
// 拼装：/preview?url=${encodeURIComponent(url)}&exp=${exp}&watermark=${encodeURIComponent(watermark)}&download=${download}&sign=${sign}
```
