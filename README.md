# Carry's Blog

使用 Ruby 3.4。在 Apple Silicon Mac 上可用 `brew install ruby@3.4` 安装。脚本会优先使用该版本。

```sh
bin/blog install
bin/blog serve
```

打开 http://127.0.0.1:4000/ 查看博客。按 Ctrl+C 停止服务。

在 `_posts/YYYY-MM-DD-title.md` 中撰写文章，文件名中的日期换成发布日期。

```markdown
---
layout: post
title: 我的第一篇文章
---

正文
```

运行 `bin/blog build` 生成静态网站到 `_site/`。

## GitHub Pages

启用 Pages 后，推送到 `main` 会触发 GitHub Actions 构建并发布到 https://syyylvie.github.io/ 。
