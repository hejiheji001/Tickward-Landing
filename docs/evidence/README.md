# Tickward Landing evidence

本目录记录本次静态 Landing 交付的可复核证据。

## 结果

| 验收项 | 结果 | 证据 |
| --- | --- | --- |
| 预渲染 HTML 含完整文案与 CTA | PASS | `curl-response.txt`：本地 HTTP 200，含 Hero、Terminus、Occasio、工作流程、定价、FAQ 和 `https://tickward.trade/login` |
| 静态语法与结构 | PASS | `node --check scripts/main.js`、Python `HTMLParser`、`git diff --check` |
| 图标资产 | PASS | `assets/icon.svg`、PNG 16/32/180/512/1024、`assets/favicon.ico`；`source-qa.txt` |
| draft guard | PASS | `source-qa.txt`：`check-draft-guard: 3 file(s), clean` |
| 移动无横向滚动 | UNVERIFIED | 源码具备 `overflow-x:hidden` 和移动单列布局；真实浏览器未能启动 |
| 桌面/移动真实截图 | UNVERIFIED | 当前环境没有 Chromium/Firefox；omowright `detectBrowsers()` 返回空，Bun.WebView 报 `Failed to spawn Chrome` |
| favicon HTTP 生效 | PASS | `curl-response.txt`：`assets/favicon.ico` 返回 200，ICO 含 16px/32px PNG entries |

## 环境限制

本次没有伪造截图或把源码推断当作真实渲染通过。尝试了 omowright owned browser、Bun WebView，并检查了 Chromium、Firefox、wkhtmltoimage 等可执行文件；环境均不可用。页面已通过可执行的 curl、静态检查、资源签名和源码审查，截图与 computed layout 仍需要在有 Chromium 的环境补拍。

## 迁移到 Blazor

当前仓库没有 `.csproj` 或 Blazor 工程，因此交付的是静态预渲染 HTML。`index.html` 的区块边界已经按 Razor 组件组织：

- `site-header` → `LandingNav.razor`
- `hero` → `HeroSection.razor`
- `modules` / `module-terminus` / `module-occasio` → `ModuleSplit.razor` + `ProductModule.razor`
- `workflow` → `WorkflowSection.razor`
- `pricing` → `PricingSection.razor`
- `about` / `faq` / `final-cta` / `site-footer` → 对应独立 Razor 区块

迁移时保留现有语义 HTML、`id`、CSS token 和 `scripts/main.js` 的 reduced-motion / IntersectionObserver 机制；Blazor SSR 首屏输出这些相同节点，登录后的 WASM/MAUI Hybrid 可以复用 Terminus、Occasio、Workflow 的区块组件。
