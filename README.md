# edboy · 判断凭证与项目说明

单文件静态个人站，围绕“把判断转译成可复查、可交接的凭证”组织内容。页面包含首页、方法笔记、公开项目、关于与联系区块。

## 当前内容

- **原创方法笔记**：以 edboy 第一人称讨论判断凭证、证据链、反证与失效条件、取数口径与复核、本机优先的安全边界，以及 Agent 的读取、建议与执行边界。发布日期为 2026-11-29，不虚构交易记录、客户案例或业绩。
- **8 个公开项目**：`super-terminal`、`boliu`、`localotp`、`HourInk`、`finance-daily-skill`、`work-companion-skill`、`condition-order-skill`、`smart-tradingorder-skill`，均由本人创建并维护。项目卡按 Agent 工具、本地工具与交易工具分类，链接直达具体仓库；站点自身不作为项目陈列。
- **归属边界**：只展示本人创建并维护的公开项目；非原创的复制仓库（fork）不进入陈列。公开可读不等于逐行原创证明，公开仓库也不统一称为开源。

## 文件结构

- `index.html`：完整单文件站点，HTML、CSS、JavaScript、SVG、Canvas 与 base64 编码的 `BLOG_DATA` 数据均内嵌，无构建步骤、无外部字体、CDN、外链图片或追踪脚本。
- `404.html`：与首页同视觉的自定义错误页，保留 `noindex`，只提供返回首页入口。
- `favicon.ico`：仓库保留的站点图标；页面自身使用内嵌 data SVG favicon。
- `.github/workflows/deploy.yml`：GitHub Pages 的 Actions 部署流程，push 到 `master` 时发布仓库根目录。
- `发布博客.bat`、`在家第一次用-双击这个.bat`、`开工前先双击这个.bat`：保留的仓库辅助脚本，本次内容改版未修改。

## 本地预览

直接用浏览器打开 `index.html` 即可预览。文章与项目列表由页面内嵌 `BLOG_DATA` 渲染，需要浏览器启用 JavaScript。

也可以在仓库根目录启动一个仅监听本机的静态服务器：

```powershell
pwsh -NoProfile -Command "node -e ""const http=require('http'),fs=require('fs'),path=require('path');http.createServer((req,res)=>{let p=decodeURIComponent((req.url||'/').split('?')[0]);if(p==='/')p='/index.html';const f=path.join(process.cwd(),p);fs.readFile(f,(e,b)=>{if(e){res.writeHead(404,{'Content-Type':'text/html; charset=utf-8'});fs.readFile('404.html',(_,b)=>res.end(b));return}res.writeHead(200,{'Content-Type':path.extname(f)==='.html'?'text/html; charset=utf-8':'application/octet-stream'});res.end(b)})}).listen(8123,'127.0.0.1')"""
```

然后访问 <http://127.0.0.1:8123/>。

## 修改内容

`index.html` 中的文章与项目数据以 base64 编码内嵌在两个 `data:text/javascript;base64,…` 脚本里（第 1 个是 `window.BLOG_DATA`，第 2 个是页面交互逻辑），不能直接搜索到可读 JSON。

1. 在仓库根目录解码，生成 `blog-data.js` 与 `blog-app.js`：

```bash
node -e 'const fs=require("fs");const s=fs.readFileSync("index.html","utf8");const m=[...s.matchAll(/data:text\/javascript;base64,([A-Za-z0-9+/=]+)/g)];fs.writeFileSync("blog-data.js",Buffer.from(m[0][1],"base64"));fs.writeFileSync("blog-app.js",Buffer.from(m[1][1],"base64"))'
```

2. 编辑 `blog-data.js`：维护 `articles` 与 `projects` 两个数组；文章正文放在 `content` 字符串数组中，项目说明放在 `description`、`longDescription` 与 `highlights` 中。
3. 把数据重新编码并写回第 1 个载荷：

```bash
node -e 'const fs=require("fs");const src=fs.readFileSync("index.html","utf8");const b=fs.readFileSync("blog-data.js").toString("base64");fs.writeFileSync("index.html",src.replace(/(data:text\/javascript;base64,)[A-Za-z0-9+/=]+/,"$1"+b))'
```

4. 删除临时文件，在浏览器中确认文章与项目仍正常渲染。只改交互逻辑时，用同样的方式回写第 2 个载荷。
5. 当前站点只陈列公开项目，`url` 必须填写具体仓库地址；如日后加入不公开的项目，将 `url` 留空，页面会显示“私有仓库 · 暂无公开入口”。
6. 方法笔记只写可支撑的事实、方法、反证与边界，不把工具输出当作事实本身，也不把项目能力延伸为业绩证明。

## GitHub Pages 发布

1. 将 `index.html`、`404.html` 与所需站点图标提交到 `master`。
2. 发布来源为 **GitHub Actions**：`.github/workflows/deploy.yml` 在 push 到 `master` 时把仓库根目录原样部署（仓库 Settings → Pages 的 Source 应保持为 GitHub Actions）。
3. 等待 Actions 部署完成，线上地址为 <https://edboy-616.github.io/>；若长时间未更新，先看 Actions 里 `Deploy static site to Pages` 的运行状态。

部署后检查首页文章与项目渲染、搜索与分类筛选、详情弹窗、移动端导航、回顶按钮，以及任意不存在路径是否显示 `404.html`。
