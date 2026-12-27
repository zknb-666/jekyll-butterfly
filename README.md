# Butterfly for Jekyll

将 [Hexo Butterfly 5.7.3](https://github.com/jerryc127/hexo-theme-butterfly) 的主要页面、配置与交互移植到 **Jekyll 4.4**。

本仓库既是主题源码，也是可直接构建的演示站点，并提供基于 Playwright 的功能测试与 Hexo 对照视觉回归测试。它不是需要安装到 Hexo 的插件，也尚未封装为 Ruby gem。

## 主要特性

- 首页文章卡片、置顶文章、封面布局与分页
- 按年/月归档，标签页、嵌套分类页及其独立分页
- 文章封面、默认封面、页脚封面背景与可读性遮罩
- 本地搜索、文章目录、字数与阅读时长统计
- 相关文章、系列文章、文章版权、赞赏与上一篇/下一篇导航
- Rouge 代码高亮、行号、语言标识和复制按钮
- 深色模式、阅读模式、侧栏与右下角工具栏
- Mermaid、MathJax/KaTeX、分享及多种评论系统配置
- Butterfly 风格 Liquid 标签：`note`、`tabs`、`timeline`、`btn`、`label`、`hide*`、`gallery`、`mermaid` 等
- 中文、繁体中文、英文、日文、韩文界面文本

## 环境要求

运行站点需要：

- Ruby（建议使用 RubyInstaller 等带构建工具链的发行版）
- Bundler
- Jekyll 4.4（由 Bundler 安装）

Windows 首次安装原生扩展前，需要先配置 RubyInstaller Devkit/MSYS2 工具链；如有提示，可运行 `ridk install`。`tzinfo-data` 已包含在依赖中，用于 Windows 时区支持。

只有运行浏览器测试时才需要 Node.js 和 npm。

## 快速开始

### 1. 获取项目

```bash
git clone https://github.com/zknb-666/jekyll-butterfly.git
cd jekyll-butterfly
```

### 2. 安装依赖

```bash
bundle config set path vendor/bundle
bundle install
```

### 3. 启动预览

```bash
bundle exec jekyll serve --port 4001
```

访问 `http://localhost:4001`。演示配置中的 `url` 同样使用该端口；如果修改端口或部署域名，请同步修改 `_config.yml`。

### 4. 构建静态站点

```bash
bundle exec jekyll build
```

构建结果位于 `_site/`。

## 用于已有 Jekyll 站点

本项目目前采用源码集成方式，而不是通过 `gem "jekyll-butterfly"` 安装。最简单的使用方式是以本仓库为基础替换演示文章和页面；也可以将以下内容迁移到已有站点：

```text
_data/
_includes/
_layouts/
_plugins/
css/
img/
js/
404.html
```

同时需要：

1. 合并 `_config.yml` 中的 Markdown、固定链接、分页、默认布局和插件配置，不要直接覆盖已有的站点信息。
2. 合并 `Gemfile` 中的 Jekyll、`jekyll-feed`、Rouge 和时区相关依赖。
3. 按需迁移 `about/`、`categories/`、`tags/`、`link/` 等演示页面。
4. 保留 `_plugins/` 并允许 Jekyll 执行自定义插件。

> 标准 GitHub Pages 安全构建不能执行本项目的自定义 `_plugins/`。请使用本地构建或 CI（例如 GitHub Actions）生成 `_site/`，再发布静态文件。

## 配置说明

配置分为两层：

| 文件 | 用途 |
| --- | --- |
| `_config.yml` | 站点名称、作者、URL、固定链接、分页数量、Markdown 与构建选项 |
| `_data/butterfly.yml` | Butterfly 的菜单、封面、侧栏、搜索、评论、代码块及第三方功能 |
| `_data/languages/` | 不同语言的界面文本 |
| `_data/link.yml` | 友情链接数据 |

### 基本站点配置

先修改 `_config.yml` 中的以下字段：

```yaml
title: 我的博客
subtitle: 记录与分享
description: 博客简介
author: 你的名字
url: "https://example.com"
baseurl: ""
permalink: /:year/:month/:day/:title/
```

部署在子目录时再设置 `baseurl`，例如 `/blog`；不要在 `url` 末尾重复添加该子目录。

### 导航菜单与社交链接

编辑 `_data/butterfly.yml`：

```yaml
menu:
  首页: / || fas fa-home
  归档: /archives/ || fas fa-archive
  标签: /tags/ || fas fa-tags
  分类: /categories/ || fas fa-folder-open
  关于: /about/ || fas fa-user

social:
  fab fa-github: https://github.com/your-name || GitHub || '#24292e'
  fas fa-envelope: mailto:hello@example.com || Email || '#4a7dbe'
```

菜单支持嵌套分组，格式与原 Butterfly 配置保持一致。

### 封面与横幅

- `index_img`：首页顶部横幅
- `default_top_img`：未单独设置时的页面横幅
- `footer_img`：默认页脚背景
- `cover.default_cover`：未设置文章封面时的默认图
- `error_img`：图片加载失败时的替代图

文章或页面可通过 `cover`、`top_img` 覆盖默认配置。

### 搜索、评论与文章导航

本地搜索无需额外的外部索引服务：

```yaml
search:
  use: local_search
```

评论系统默认关闭。选择服务后，还需填写该服务对应的参数：

```yaml
comments:
  use: [Waline]

waline:
  serverURL: https://comments.example.com
```

`post_pagination` 控制文章导航方向：

- `1`：“下一篇”指向较早文章，沿用 Hexo 默认方向
- `2`：“下一篇”指向较新文章，适合按发布时间顺序阅读
- `false`：关闭文章前后导航

完整选项及逐项注释请直接查看 `_data/butterfly.yml`。

## 撰写内容

### 文章

在 `_posts/` 中创建 `YYYY-MM-DD-slug.md`：

```yaml
---
title: 我的第一篇文章
date: 2025-01-15 10:30:00 +0800
updated: 2025-01-16 09:00:00 +0800
description: 显示在首页和文章卡片中的简介
cover: /img/cover-1.svg
categories:
  - Jekyll
tags:
  - Butterfly
  - 教程
series: Jekyll 入门
sticky: 10
---
正文内容。
```

常用字段：

| 字段 | 说明 |
| --- | --- |
| `title`、`date` | 标题与发布时间 |
| `updated` | 可选的更新时间 |
| `description` | 可选的文章简介 |
| `cover` | 文章封面，也可作为文章页顶部图 |
| `categories`、`tags` | 分类与标签，使用 YAML 列表 |
| `series` | 可选的系列名称；同名文章会归入系列卡片 |
| `sticky` | 可选的置顶权重，数值越大越靠前 |
| `comments: false` | 对当前文章关闭评论 |
| `top_img` | 可选的页面顶部横幅；设为 `false` 可隐藏 |

### 独立页面

在对应目录创建 `index.md`，例如 `about/index.md`：

```yaml
---
title: 关于本站
top_img: /img/cover-5.svg
aside: false
---
这里填写页面内容。
```

友情链接页面使用 `type: link`，友链内容维护在 `_data/link.yml`。

### Markdown 与标签插件

主题使用 kramdown + Rouge，支持常见的 GFM 写法和带语言标识的代码块：

````markdown
```ruby
puts "Hello Butterfly"
```
````

Liquid 标签可继续使用 Butterfly 风格语法：

```liquid
{% note info %}
这是一条信息提示。
{% endnote %}

{% btn /archives/,查看归档,fas fa-archive,blue %}
```

已实现的标签包括：

- `note`、`subnote`
- `tabs`、`subtabs`、`subsubtabs`
- `timeline`
- `btn`、`label`
- `hideInline`、`hideBlock`、`hideToggle`
- `inlineImg`
- `gallery`、`galleryGroup`
- `mermaid`

更多可运行示例见 `_posts/2025-03-10-tag-plugins.md`。

## 项目结构

```text
├── _config.yml                 # Jekyll 站点配置
├── _data/
│   ├── butterfly.yml           # 主题主配置
│   ├── languages/              # 界面语言
│   └── link.yml                # 友情链接
├── _includes/                  # 页面组件与第三方组件
├── _layouts/                   # 首页、文章、归档、标签、分类等布局
├── _plugins/butterfly/         # 路由生成、过滤器、Markdown 与 Liquid 标签
├── css/                        # 样式与代码高亮主题
├── js/                         # 主题交互
├── img/                        # 演示图片与默认资源
├── _posts/                     # 演示文章
├── tests/                      # 功能与视觉回归测试
└── 404.html                    # 404 页面
```

修改主题时：

- 页面结构优先调整 `_includes/` 和 `_layouts/`
- 路由、分页、搜索索引和文章邻接关系位于 `_plugins/butterfly/generators.rb`
- Liquid 标签位于 `_plugins/butterfly/tags.rb`
- 代码块转换位于 `_plugins/butterfly/markdown.rb`
- 通用工具与 Liquid 过滤器位于 `core.rb`、`helpers.rb`、`filters.rb`

## 测试

### 安装测试依赖

```bash
cd tests
npm install
npx playwright install chromium
cd ..
```

### 功能测试

功能测试直接检查当前 `_site/`，因此先构建站点：

```bash
bundle exec jekyll build
npm --prefix tests run test:functional
```

测试覆盖首页、分页、文章页、深色模式、本地搜索、代码块、目录、文章导航及移动端交互等行为。

### 视觉回归测试

视觉测试需要额外准备 Hexo Butterfly 对照站点的构建产物。默认读取系统临时目录下的 `hexo-bench/public`，也可显式指定路径：

```bash
npm --prefix tests run test:visual -- --hexo=/absolute/path/to/hexo/public --jekyll=../_site --threshold=0.1
```

也可以通过 `HEXO_PUBLIC` 和 `JEKYLL_SITE` 环境变量指定目录。测试会逐页比较截图、DOM 结构和浏览器错误。

运行全部测试：

```bash
npm --prefix tests test
```

测试结果与截图输出到 `tests/report/`；该目录不会提交到 Git。

## 参考与致谢

- [Hexo Butterfly 原项目](https://github.com/jerryc127/hexo-theme-butterfly)
- [Butterfly 官方文档](https://butterfly.js.org/)
- [Jekyll 文档](https://jekyllrb.com/docs/)

原 Butterfly 的配置命名和视觉设计为本移植版提供了基础；Jekyll 版本通过自定义生成器、Liquid 过滤器与标签插件实现对应功能。
