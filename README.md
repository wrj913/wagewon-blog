# WageWon Korean blog site (GitHub Pages)

三篇韩文文章的静态站，直接部署到 GitHub Pages，不需要 Naver 账号。

## 包含

```
index.html                  # 首页 / 文章列表
2026-salary-table.html      # 2026 연봉 실수령액 표
5000-manwon.html            # 연봉 5,000만원 실수령액
job-change-500.html         # 이직 +500만원 실수령
styles.css                  # 共用样式
assets/                     # 表格图 + App 截图 + 图标
robots.txt
sitemap.xml
.nojekyll
```

所有页面都带：

- `apple-itunes-app` meta → iOS Safari 顶部会显示 App Store 智能横幅
- App Store 链接：<https://apps.apple.com/kr/app/id6838544579>
- 모바일 대응、Open Graph、canonical
- “본인이 개발한 앱입니다” 披露

## 方案 A：新建 `wagewon-blog` 仓库（推荐）

1. 在 GitHub 新建 public 仓库：`wagewon-blog`
2. 把本目录（`docs/marketing/site/`）里的**全部文件**上传到仓库根目录。
   - 网页上传：Add file → Upload files → 拖入 `index.html`、`styles.css`、`assets/` 等
   - 或命令行：
     ```bash
     cd docs/marketing/site
     git init
     git add .
     git commit -m "Add WageWon Korean blog"
     git branch -M main
     git remote add origin https://github.com/wrj913/wagewon-blog.git
     git push -u origin main
     ```
3. 仓库 → **Settings** → **Pages**
   - Source: **Deploy from a branch**
   - Branch: **main** / **(root)**
   - Save
4. 等 1–2 分钟，打开：
   `https://wrj913.github.io/wagewon-blog/`

> `sitemap.xml`、`robots.txt`、canonical、OG image 里目前写的是 `https://wrj913.github.io/wagewon-blog/`。  
> 如果仓库名不是 `wagewon-blog`，全局替换这个 URL。

## 方案 B：放进现有 `wagewon-legal` 仓库

1. 在 `wagewon-legal` 里新建 `blog/` 目录。
2. 把本目录内容放进去：`wagewon-legal/blog/index.html` 等。
3. push 后，Pages 地址是：
   `https://wrj913.github.io/wagewon-legal/blog/`
4. 把 `sitemap.xml`、`robots.txt`、canonical、`og:url`、`og:image` 里的
   `https://wrj913.github.io/wagewon-blog/` 全部替换成
   `https://wrj913.github.io/wagewon-legal/blog/`。

## 方案 C：自定义域名

如果要把站点放到 `blog.gwuto.com`：

1. 在仓库根目录加一个 `CNAME` 文件，内容：
   ```
   blog.gwuto.com
   ```
2. 在域名 DNS 里加 CNAME 记录：`blog` → `wrj913.github.io`
3. GitHub Pages → Custom domain 填 `blog.gwuto.com` → Enforce HTTPS
4. 再把 canonical/OG/sitemap 的 base URL 换成 `https://blog.gwuto.com/`

## 部署后检查

- [ ] 首页能打开：`https://.../`
- [ ] 三篇文章能打开，图片能显示
- [ ] 手机 Safari 顶部出现 App Store 横幅（`apple-itunes-app`）
- [ ] App Store 链接能跳转
- [ ] 分享到 KakaoTalk/Threads 时预览图正常（OG image）
- [ ] `sitemap.xml` 里的 URL 与实际地址一致

## 搜索引擎

- GitHub Pages 默认可以被 Google/Bing 抓取；提交 sitemap 到 Google Search Console 可加速收录。
- Naver 对 GitHub Pages 收录较慢；可以把文章链接发到 Naver Cafe/博客（如果有账号）或 Tistory 做外链。
- 没有 Naver 账号也没关系：GitHub Pages 的链接可以直接发到 Blind/클리앙/뽐뿌/Threads/Instagram。

## 维护

- 改文案直接改 HTML；没有构建步骤。
- 换图片直接替换 `assets/` 下同名文件。
- 新增文章：复制一个 HTML，改 `<title>`、description、canonical、OG、正文，然后在 `index.html` 加卡片，在 `sitemap.xml` 加 URL。
- 2027 年税率更新时，记得同步这三篇文章的表格数字和 App 内表。
