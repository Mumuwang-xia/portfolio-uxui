# 夏琳智 · UX/UI 设计作品集

一个纯静态（HTML / CSS / JavaScript）的求职作品集网站，无需构建工具，可直接部署到 GitHub Pages、Vercel 等任意静态托管服务。

## 设计风格

软萌可爱、手绘简约的手账风：淡绿格纹底、棕色描边、白卡圆角、柔和投影，搭配本地离线字体（Caveat / Fredoka），不依赖任何 CDN。

## 页面结构

| 文件 | 说明 |
|------|------|
| `index.html` | 首页（个人介绍、设计作品、其他作品文件夹、联系方式） |
| `project-*.html` | 4 个项目的详情页，由 `app.js` 读取 `PROJECTS` 数据动态渲染 |
| `styles.css` | 全部样式 |
| `app.js` | 数据 + 渲染 + 交互（弹窗、图片墙、滚动锁、外链兼容） |

## 目录说明

```
assets/
  fonts/            本地字体（woff2）
  hero/             各项目详情页主视觉（WebP 展示图 + PNG 高清原件）
  projects/         各项目详情页展示图（WebP 展示图 + PNG 高清原件，按项目分子目录）
  reports/          简历、作品集 PDF 与 4 份游戏分析文档 PDF
  gallery-thumbs/   「其他作品」三类图片的封面缩略图（WebP）+ data.js 数据
  gallery-original/ 「其他作品」三类图片的原始 PNG（点击放大时展示）
```

采用双图策略：**列表/缩略图用 WebP（加载快），点击放大时展示原始 PNG（清晰原件）**。
- 设计作品详情页：展示图 `*.webp`，点击放大自动切换对应 `*.png`。
- 其他作品图片墙：封面 `c*.webp`，点击放大展示 `gallery-original/` 里的原图。

## 如何修改内容

- **项目文字 / 图片**：编辑 `app.js` 顶部的 `PROJECTS` 数组。
- **其他作品图片**：编辑 `assets/gallery-thumbs/data.js`（`window.GALLERY_DATA`）。
- **主视觉卡片位置**：`styles.css` 顶部 `:root` 里的 `--ov-*` 变量有中文注释，改数字即可。

## 本地预览

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000`。直接双击 `index.html` 也可以打开（已做 file:// 兼容）。

## 部署到 GitHub Pages

1. 把本仓库推送到 GitHub。
2. 仓库设置 → Pages → Build and deployment → Source 选择 `main` 分支 / 根目录。
3. 保存后即可通过 `https://<用户名>.github.io/<仓库名>/` 访问。
