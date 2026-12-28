# Coik's Blog

个人技术博客源码，基于 [Astro](https://astro.build/) + [AstroPaper](https://github.com/satnaing/astro-paper) 构建，通过 GitHub Actions 自动部署到 GitHub Pages：

👉 **在线访问**：[https://gysuccess.github.io](https://gysuccess.github.io)

## 写新文章

在 `src/content/posts/` 目录下新增 `.md` 或 `.mdx` 文件，例如：

```markdown
---
title: "文章标题"
author: "Coik"
pubDatetime: 2026-12-28T16:40:00+08:00
description: "一句话简介"
tags:
  - 数据工程
  - AI Agent
---

正文内容...
```

推送到 `main` 分支后，GitHub Actions 会自动构建并发布更新。

## 本地预览

```bash
pnpm install
pnpm dev
```
