---
title: Butterfly 标签插件
date: 2025-03-10 09:20:00 +0800
description: 展示 Butterfly 主题内置的标签插件：note、tabs、timeline、button、label 等。
cover: /img/cover-3.svg
categories:
  - 文档
tags:
  - Markdown
  - Butterfly
---
## Note 标签

{% note info %}
这是一条 **信息** 提示。note 标签支持 `default`、`primary`、`info`、`success`、`warning`、`danger` 六种类型。
{% endnote %}

{% note success flat %}
这是一条成功提示，使用 flat 样式。
{% endnote %}

{% note warning modern fas fa-exclamation-triangle %}
这是一条带图标的警告提示，使用 modern 样式。
{% endnote %}

## Tabs 标签

{% tabs 示例, 2 %}
<!-- tab 第一页 -->
这是第一个标签页的内容，支持 **Markdown**。

- 列表项一
- 列表项二
<!-- endtab -->

<!-- tab 第二页@fas fa-heart -->
这是第二个标签页的内容，默认激活，并带有图标。
<!-- endtab -->

<!-- tab 第三页 -->
这是第三个标签页的内容。
<!-- endtab -->
{% endtabs %}

## Timeline 标签

{% timeline 时间线标题,blue %}
<!-- timeline 2024 年 -->
2024 年发生了许多事情。
<!-- endtimeline -->

<!-- timeline 2025 年 -->
2025 年是崭新的一年。
<!-- endtimeline -->
{% endtimeline %}

## Button 标签

{% btn /archives/,归档页面,fas fa-archive,blue %}
{% btn https://github.com,GitHub,fab fa-github,outline %}
{% btn /about/,关于本站,,block larger %}

## Label 标签

{% label 默认标签 %}
{% label 蓝色标签 blue %}
{% label 红色标签 red %}
{% label 绿色标签 green %}

## Hide 标签

{% hideBlock 查看隐藏内容 %}
这段内容默认被隐藏，点击按钮后显示。
{% endhideBlock %}

{% hideToggle 点击展开 %}
这是折叠面板中的内容。
{% endhideToggle %}

## 行内图片

{% inlineImg /img/cover-5.svg,100 %}