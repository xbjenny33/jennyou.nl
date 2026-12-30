# Jenny's Notes

一个极简的个人文章网站：Markdown 写文章，Hugo 生成网站，Cloudflare Pages 免费托管。

## 写新文章

在 `content/posts/` 里新建一个 `.md` 文件，例如 `my-article.md`：

```markdown
---
title: "文章标题"
date: 2026-12-30
lastmod: 2026-12-30
draft: false
---

正文写在这里。
```

- `date`：发布日期
- `lastmod`：最后编辑日期；每次修改文章后更新它
- `draft: true` 表示草稿，不会发布；改成 `false` 才会显示

## 本地预览

安装 Hugo 后，在本目录运行：

```bash
hugo server
```

然后打开终端显示的本地网址。

## 发布上线（GitHub Pages + TransIP 域名）

域名：`jennyou.nl`（在 TransIP 购买）

1. 在 GitHub 新建一个公开仓库，例如 `jennyou.nl`。
2. 把本目录里的所有文件上传到仓库的 `main` 分支（包括隐藏的 `.github` 文件夹）。
3. 打开仓库的 **Settings → Pages**，在 **Build and deployment** 里把 Source 选为 **GitHub Actions**。
4. 等 Actions 里的部署变绿。以后每次更新文章并推送到 `main`，网站会自动重新发布。
5. 在 **Settings → Pages → Custom domain** 填 `jennyou.nl` 并保存。
6. 回到 TransIP，打开 `jennyou.nl` 的 DNS 设置，添加下面 5 条记录（如果已有指向别处的 `@` 或 `www` 记录，先删掉旧的）：

| 类型 | 名称 | 值 |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | xbjenny33.github.io |

7. 等 DNS 生效（通常几分钟到几小时，最多 24 小时），然后在 GitHub Pages 设置里勾选 **Enforce HTTPS**。

完成后，`https://jennyou.nl` 就是你的网站，`www.jennyou.nl` 会自动跳转过去。
