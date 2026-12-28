---
title: "Hello, World — 个人博客上线"
author: "Coik"
pubDatetime: 2026-12-28T16:40:00+08:00
featured: true
draft: false
tags:
  - 随笔
  - 建站
description: "基于 Astro 与 AstroPaper 搭建的个人技术博客正式上线，记录数据工程、AI Agent 与日常工具实践。"
---

你好，欢迎来到 **Coik's Blog**！

这个博客基于 [Astro](https://astro.build/) 与 [AstroPaper](https://github.com/satnaing/astro-paper) 搭建，源码托管在 [gysuccess/gysuccess.github.io](https://github.com/gysuccess/gysuccess.github.io)，每次推送到 `main` 分支都会通过 GitHub Actions 自动构建并发布到 GitHub Pages。

## 这里会写些什么

- **数据工程**：大数据与实时计算（如 Flink）、数据平台、语义建模相关的经验总结
- **AI Agent**：Agent 工程化、工具链折腾与工作流实践
- **随手笔记**：日常踩坑记录、读书与效率工具分享

## 如何发布新文章

以后写新文章只需在仓库的 `src/content/posts/` 目录下新建一个 `.md` 或 `.mdx` 文件，填好 Frontmatter：

```markdown
---
title: "你的文章标题"
author: "Coik"
pubDatetime: 2026-12-28T16:40:00+08:00
description: "一句话摘要"
tags:
  - AI Agent
---

正文内容...
```

提交并推送到 `main` 分支后，等待约 1 分钟即可在站点看到更新。

> *Keep building, keep learning.*
