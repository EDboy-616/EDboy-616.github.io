# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目定位

edboy（EDboy-616）的单文件静态个人站：方法笔记＋项目陈列，主题是「把判断转译成可复查、可交接的凭证」。线上地址 <https://edboy-616.github.io/>，由 GitHub Pages 发布：`.github/workflows/deploy.yml` 在 push 到 `master` 时把仓库根目录原样部署（Actions 部署；legacy 分支构建队列已卡死弃用，不要切回）。站点本身无构建、无依赖。

## 常用命令

没有构建、测试或 lint 流程，验证靠浏览器手动检查。

本地预览（二选一）：

- 直接用浏览器打开 `index.html`。
- 仓库根目录起静态服务器（README 提供的命令）：

```powershell
pwsh -NoProfile -Command "node -e ""const http=require('http'),fs=require('fs'),path=require('path');http.createServer((req,res)=>{let p=decodeURIComponent((req.url||'/').split('?')[0]);if(p==='/')p='/index.html';const f=path.join(process.cwd(),p);fs.readFile(f,(e,b)=>{if(e){res.writeHead(404,{'Content-Type':'text/html; charset=utf-8'});fs.readFile('404.html',(_,b)=>res.end(b));return}res.writeHead(200,{'Content-Type':path.extname(f)==='.html'?'text/html; charset=utf-8':'application/octet-stream'});res.end(b)})}).listen(8123,'127.0.0.1')"""
```

然后访问 <http://127.0.0.1:8123/>。

发布到线上：

```powershell
git add -A; git commit -m "更新内容"; git push origin master
```

推送后由 Actions 部署，通常 1–2 分钟生效；线上没更新时先看 `gh run list --workflow deploy.yml`。仓库里的 `发布博客.bat` 是同一套动作（`add -A` + 按日期提交 + `push origin master`）；`开工前先双击这个.bat` 执行 `git pull origin master`；`在家第一次用-双击这个.bat` 在新机器上克隆到 `%USERPROFILE%\blog`。

## 架构

### index.html：全部站点

一个文件分四段，顺序不能随意打乱：

1. **设计令牌 + `@layer od-layout`**（第一个 `<style>`）：颜色、字号、间距、圆角、动效时长与缓动、容器宽度，以及 `od-*` 通用布局工具类。
2. **主样式**（`<style data-od-inline-asset="styles.css">`）：黑白灰编辑式视觉系统。`styles.css` 只是来源标记，仓库中并无独立 CSS 文件；改样式只能改这里。响应式断点为 1023px / 767px / 374px，并有 `prefers-reduced-motion` 与 `hover: none` 兜底。
3. **两个 base64 data-URL 脚本**（`<script defer src="data:text/javascript;base64,…">`）：
   - 第 1 个：`window.BLOG_DATA`，全部文章与项目数据。
   - 第 2 个：渲染与交互 IIFE——文章列表、项目卡片、搜索、分类筛选、原生 `<dialog>` 详情、Hero Canvas 线框动画、滚动显现、移动端导航、邮箱复制、回顶进度环、导航高亮、LocalOTP 封面倒计时。
4. **静态 HTML**：header / hero / signal-strip / `#projects` / `#writing` / `#about` / footer / `<dialog>`。项目区排在笔记区之前，与导航顺序一致。列表容器为 `#article-list`、`#project-grid`，由脚本填充。

页面不加载任何外部字体、CDN、外链图片或追踪脚本（已在 `index.html` 中核实）；`<link>`/`<script>` 仅使用内联样式与 data URI。文中出现的 GitHub / mailto 链接是用户主动跳转，不属于加载资源。

### 404.html

独立文件，自带一套简化 CSS（与首页令牌重复），保留 `noindex`，只提供返回首页入口。改全局颜色或字体时若要两页一致，需要同步这里。

### 内容数据模型（BLOG_DATA）

```js
articles: [{ id, number, title, category, date, readTime, tags[], excerpt, content[] }]
projects: [{ id, name, title, category, kind, language, description,
             longDescription, tags[], url, updated, visual, highlights[] }]
```

- `projects[].category` 对应筛选按钮的 `data-filter`：当前启用 `finance` / `agent` / `local`；`all` 表示全部。`site` 为保留分类，当前不展示站点自身；新增分类需同时在 `.filter-tabs` 里加按钮。
- `projects[].visual` 选择卡片内的独立视觉场景：`terminal` / `boliu` / `otp` / `focus` / `finance` / `companion` / `condorder` / `tradingorder` / `site`；未知值回退到 `site`。每个场景有各自的 HTML/CSS 构图与动效，不是共享线框模板；新增 visual 需在交互脚本的 `scenes` 中补场景、在 CSS 加 `data-visual` 令牌行，并同步样式与减少动态效果规则。
- `companion` / `condorder` / `tradingorder` 是满铺面板，高度被视觉区锁死（桌面 220px、手机 200px，面板内容区分别约 193px / 173px）；增删面板内容必须保证不超高，否则底部会被 `overflow: hidden` 裁掉。
- `url` 为空字符串时，卡片和详情显示「私有仓库 · 暂无公开入口」；公开项目必须填写真实仓库地址。
- 文章搜索覆盖 `title/category/excerpt/tags`，不搜正文；项目搜索覆盖 `name/title/description/language/tags`，不搜 `longDescription/highlights`。
- 文章详情弹窗底部那句「本文为未发布的方法笔记…」硬编码在交互脚本中，不随单篇文章变化。

### 编辑内容：先解 base64

文章与项目数据以 base64 内嵌，不能直接搜索到可读 JSON。正确流程：

1. 解码两个内嵌脚本（第 1 个是数据，第 2 个是交互逻辑）：

```bash
node -e 'const fs=require("fs");const s=fs.readFileSync("index.html","utf8");const m=[...s.matchAll(/data:text\/javascript;base64,([A-Za-z0-9+/=]+)/g)];fs.writeFileSync("blog-data.js",Buffer.from(m[0][1],"base64"));fs.writeFileSync("blog-app.js",Buffer.from(m[1][1],"base64"))'
```

2. 编辑 `blog-data.js`（UTF-8）。
3. 重新编码并只替换第 1 个载荷：

```bash
node -e 'const fs=require("fs");const src=fs.readFileSync("index.html","utf8");const b=fs.readFileSync("blog-data.js").toString("base64");fs.writeFileSync("index.html",src.replace(/(data:text\/javascript;base64,)[A-Za-z0-9+/=]+/,"$1"+b))'
```

4. 删除临时 `blog-data.js` / `blog-app.js`，在浏览器验证。

改交互逻辑时用同一套命令，只替换第 2 个载荷：

```bash
node -e 'const fs=require("fs");const src=fs.readFileSync("index.html","utf8");const b=fs.readFileSync("blog-app.js").toString("base64");let n=0;fs.writeFileSync("index.html",src.replace(/(data:text\/javascript;base64,)[A-Za-z0-9+/=]+/g,(m,p)=>{n++;return n===2?p+b:m}))'
```

注意：base64 载荷必须保持在单行 `src` 属性内，不要被格式化工具折行；改完可用浏览器打开确认数据仍渲染。

### 增删内容时必须同步的硬编码

项目数量、日期和身份描述散落在多处，改数据后要一起改，否则页面自相矛盾：

- `<meta name="description">`、hero 文案、项目区标题与 eyebrow（`MAINTAINED REPOSITORIES`）、`about` 区的正文与 `about-facts`（「8 个公开项目」）。
- `about-facts` 的「内容状态 · 方法笔记 · 2026.11.29」，文章日期变了也要同步。
- `README.md` 的「当前内容 / 文件结构」。
- 页脚年份由脚本取当前年，无需手改。

## 内容红线（来自 README 与页面自述）

- 只写能支撑的事实、方法、反证与边界；不虚构交易记录、客户案例或业绩，不把方法文写成成功学。
- 项目只陈列本人创建并维护的公开项目，复制来的仓库（fork）不进入陈列；公开可读不等于逐行原创。
- 工具输出是待复核材料，不是事实本身；项目能力不能延伸为业绩证明。
- 当前只陈列公开项目；如日后加入私有项目，`url` 留空，不制造失效链接。公开项目必须能点进真实仓库。
- 安全表述要克制：本机优先不等于绝对安全，必须同时写备份、恢复、迁移与失败处理的边界。

## 工程约束

- 单文件、零外部依赖是站点的自我声明：不要引入外部字体、CDN、外链图片、分析或追踪脚本；新增资源应内嵌（data URI / 内联 SVG）。
- 可访问性已具备：skip link、ARIA、`aria-live` 列表、弹窗焦点归还、`prefers-reduced-motion`、44px 触控目标；改交互时保持这些行为。
- `*.bat` 必须保持 GBK 编码 + CRLF；`.gitattributes` 用 `*.bat -text` 锁定，git 不会做任何转换。不要转码、改换行或重排这些脚本。
- 不要提交 `.claude/`、`.mimosa/`、`.zcode/`（见 `.gitignore`）。
- 默认分支 `master`，远程为 <https://github.com/EDboy-616/EDboy-616.github.io.git>；GitHub Pages 发布源是 GitHub Actions（`.github/workflows/deploy.yml`，部署 `master` 根目录），`404.html` 也在根目录生效。
- 列表的滚动入场动画只在首次渲染播放；搜索/筛选的重渲染不带 `data-reveal`，否则每敲一个字整列都会重播淡入。

## 发布前手动验收

首页文章与项目正常渲染；文章搜索、项目搜索、分类筛选可用（输入时列表不重播入场动画）；详情弹窗可开可关（Esc、遮罩、关闭按钮，关闭后焦点归还，打开/关闭时页面不横跳）；移动端导航开合正常，拉宽到桌面宽度不残留；回顶按钮与进度环正常；任意不存在路径显示 `404.html`。