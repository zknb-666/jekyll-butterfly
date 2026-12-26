---
title: 从 Hexo 迁移到 Jekyll
date: 2025-04-05 14:45:00 +0800
description: 记录将 Butterfly 主题从 Hexo 迁移到 Jekyll 的思路与踩坑。
cover: /img/cover-4.svg
categories:
  - Hexo
  - Jekyll
tags:
  - Hexo
  - Jekyll
  - 主题
---
## 为什么要迁移

Jekyll 是 GitHub Pages 原生支持的静态站点生成器，无需额外 CI 即可部署。对于希望把博客托管在 GitHub 上的用户来说，这是一个很实际的理由。

## 模板映射

Hexo 使用 Pug 作为模板引擎，而 Jekyll 使用 Liquid。两者的核心概念可以一一对应：

| Hexo (Pug) | Jekyll (Liquid) |
| :--------- | :-------------- |
| `theme.xxx` | `site.data.butterfly.xxx` |
| `url_for()` | `relative_url` |
| `page.posts` | `paginator.posts` |
| `hexo.extend.helper` | `_plugins/*.rb` 中的 Liquid 过滤器 |

## 核心难点

### 1. 分页

Hexo 内置 `paginator`，Jekyll 需要 `jekyll-paginate` 插件。两者的 HTML 输出需要手动对齐。

### 2. 标签插件

Hexo 的 `{% note %}` 等标签需要用 Ruby 实现同名的 Liquid 标签，并保证 HTML 结构完全一致。

### 3. 代码高亮

Hexo 默认使用 highlight.js，Jekyll 使用 Rouge。可以通过让 highlight.js 在浏览器端渲染来保持一致。

## 总结

迁移的本质是"翻译"而非"重写"：只要保证 DOM 结构与 class 名一致，原版的 CSS 和 JS 就能直接复用。