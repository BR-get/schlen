# Schlen 联邦共和国官网

Schlen 联邦共和国的静态网站，纯 HTML/CSS/JS，无构建工具、无包管理器、无测试脚本。部署在 GitHub Pages，自定义域名 `schlen.top`（`CNAME` 文件内容为 `schlen.top`，仓库 `BR-get/schlen`）。修改后提交到 `main` 分支即自动部署。

## 页面

| 页面 | 文件 | 说明 |
|---|---|---|
| 首页 | `index.html` | Hero、国家信息卡片、SchlenTalk 留言 |
| 关于 | `about.html` | 地理位置、首都新施伦城、人口概况、留言 |
| 文化 | `culture.html` | Boryoki 语言、常用短语、留言 |
| 公民 | `citizens.html` | Telegram 交流群入口、SchlenTalk 留言 |
| 动态 | `news.html` | 新闻动态、欢迎公告、留言 |
| 支持 | `support.html` | 联系方式、合作/技术/采访邮件模板及复制功能、FAQ、留言 |
| 下载 | `down.html` | 国旗 PNG 下载 |
| X | `x.html` | 官方 X 账号 `@schlen_land` 展示与跳转 |
| 骄傲月 | `pride.html` | 多元包容主题页面、六色彩虹旗、留言 |
| 404 | `404.html` | 自定义错误页，完全独立 |

## 架构

除 `404.html` 外，所有页面的 `<head>` 只保留 meta/OG/favicon 和 `css/` 下的样式表引用。CDN 资源由 `components.js` 在运行时注入：

- `injectCommonHead()`：Font Awesome 6.5.1、MiSans 4.1.0、Pacifico
- `initGA()`：Google Analytics `G-BCG1K6EZ72`
- SchlenTalk：页面放置 `<div id="schlentalk" data-site="页面ID">` 并加载 `https://schlentalk.schlen.top/loader.js?ts=1`（带相同 `data-site`）；loader.js 自动拉取最新版 embed.js 与对应 CSS

标准页面在 body 末尾加载 `components.js` 并调用 `initPage('pageId')`。该函数渲染 `#header-root` 和 `#footer-root`，并初始化主题切换、汉堡菜单和彩蛋。`components.js` 还会把无扩展名路径重定向到 `.html`（例如 `/about` → `/about.html`）。

`404.html` 不使用 `components.js`，自行加载 FA、Pacifico、MiSans，使用内联样式和独立的点击彩蛋。

`pride.html` 是非标准页面：逐个调用 `injectCommonHead()`、`initGA()`、`renderHeader('pride')`、`initThemeToggle()`、`initHamburger()`、`initEasterEgg()`；没有页脚，也不在 `NAV_ITEMS` 或 `FOOTER_LINKS` 中。

## 样式

样式表位于 `css/`：`base.css` 存放通用样式和主题变量，`responsive.css` 存放响应式规则，`dark.css` 存放暗色主题，`fonts.css` 存放字体导入；各页面另有同名样式文件（`index.css`、`culture.css`、`news.css`、`support.css`、`down.css`、`pride.css`）。`about.html`、`citizens.html` 和 `x.html` 只加载通用样式，`404.html` 加载通用样式并使用自己的内联样式。主题变量定义在 `:root` 与 `[data-theme="dark"]` 中，主色为海洋蓝 `#007BFF`，点缀色为珊瑚橙 `#FFA726`。暗色偏好保存在 `localStorage.schlen_theme`。

字体版本在 `css/fonts.css` 顶部 `@import` 和 `components.js` 的 `injectCommonHead()` 中各写一份，改动时需要同步。

## 全局约定

- 人口数字 5：出现在 `index.html`、`about.html` 和 `news.html`，修改时全部同步。
- OG/Twitter 图片统一为 `https://schlen.top/国旗.png`。
- `国旗.png` 实际尺寸为 6000*4000，`down.html` 下载卡片按此标注。
- Telegram 群组：`https://t.me/+a7w9EUeKBThlY2Y5`；进群后引导到 `#SCHLEN治理部` 话题。
- 页脚外链：Telegram 群组和 Schlenix `https://ix.schlen.top`。
- 首页 Hero 与暗色模式 Hero 都使用 `国旗.png`，渐变叠加层在 `css/index.css` 和 `css/dark.css` 中维护。
- 说明统一放在页脚 tip 卡片；正文不重复免责声明。
- 彩蛋：键盘输入 `schlen` 或连点页脚国名 5 次触发烟花效果。

## 新增页面

1. 创建 HTML 文件，`<head>` 包含 charset、viewport、description、title、OG 标签、favicon，以及 `css/base.css`、`css/responsive.css`、`css/dark.css` 和页面样式文件。
2. body 中加入 `#header-root` 和 `#footer-root`；需要评论时加入带 `data-site` 的 `<div id="schlentalk">`，并在 body 末尾加载 SchlenTalk `loader.js?ts=1`。
3. body 末尾加载 `components.js` 并调用 `initPage('yourPageId')`。
4. 在 `components.js` 的 `NAV_ITEMS` 或 `FOOTER_LINKS` 中加入新页面。
5. 在 `css/` 中新增页面样式文件，并在该页面 `<head>` 中引用；通用样式、响应式和暗色样式由所有页面共同加载。
6. 如需独立的 Hero 渐变色，在新页面样式或 `css/base.css` 中添加对应的 page-hero 类。

## 本地工作

文件为 UTF-8 中文。此项目没有本地开发服务器；可用 `python -m http.server` 在仓库目录启动静态服务进行浏览器检查。提交到 `main` 后由 GitHub Pages 自动发布。
