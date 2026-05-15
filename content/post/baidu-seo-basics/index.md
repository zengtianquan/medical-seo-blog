---
title: "百度SEO基础：个人站长的必备操作清单"
slug: baidu-seo-basics
date: 2026-05-15T15:00:00+08:00
lastmod: 2026-05-15T15:00:00+08:00
draft: false
description: "整理了一份面向新手站长的百度SEO基础操作清单，包括平台验证、sitemap提交、TDK优化和百度统计接入。"
keywords:
  - 百度SEO
  - TDK优化
  - sitemap
  - 百度站长平台
  - 结构化数据
categories:
  - SEO
tags:
  - 百度
  - 搜索引擎优化
  - 教程
---

## 写在前面

百度是中国市场占有率最高的搜索引擎，对个人站长来说是绕不过去的流量来源。虽然现在AI搜索（秘塔、Kimi、豆包）崛起很快，但百度在传统搜索领域仍然占据主导地位。

这篇文章整理了我做百度SEO会按顺序执行的操作清单。

<!-- more -->

## 1. 百度搜索资源平台的站点验证

在百度搜索资源平台添加站点后，百度会提供三种验证方式：

- **文件验证**：上传一个 HTML 文件到网站根目录
- **HTML标签验证**：在 `<head>` 中添加 meta 标签
- **CNAME验证**：DNS 解析验证

对于 Hugo 静态站，推荐用 **HTML标签验证**，只需在 `layouts/partials/head/custom.html` 中添加一行 meta 标签即可，不需要额外处理文件路由。

## 2. Sitemap 提交

Hugo 会自动生成 `sitemap.xml`。在百度搜索资源平台提交 sitemap 地址：

```
你的域名/sitemap.xml
```

几个注意点：

- 百度建议 sitemap 文件不要超过 50000 条 URL，个人站一般远低于这个数
- 如果文章更新频繁，可以用 Hugo 的 `changeFreq: daily` 配置
- 除了平台提交，在 `robots.txt` 中也声明 sitemap 地址

## 3. TDK 优化

TDK 指的是 **Title（标题）、Description（描述）、Keywords（关键词）**。

虽然 Google 早已不参考 Keywords 标签，但**百度仍然会参考**。建议每篇文章都单独设置：

```html
<title>文章标题 - 站点名称</title>
<meta name="description" content="150字以内的页面摘要">
<meta name="keywords" content="关键词1,关键词2,关键词3">
```

在 Hugo 中，通过 frontmatter 的 `description` 和 `keywords` 字段控制，模板会自动渲染。

## 4. 结构化数据

结构化数据能帮助搜索引擎更好理解页面内容。目前必做的两种：

- **Article Schema**：文章页使用，标记标题、发布日期、作者
- **BreadcrumbList**：面包屑导航，搜索结果中会显示层级路径

Hugo 模板中手动嵌入 JSON-LD 即可，不需要第三方插件，也不会有引入额外依赖的安全隐患。

## 5. 百度自动推送

在每个页面底部嵌入百度自动推送 JS 脚本，用户访问页面时自动将 URL 提交给百度，提升新文章的发现速度。

## 6. 百度统计

百度统计是国内最常用的免费网站分析工具，比 Google Analytics 更轻量，且不会被屏蔽：

1. 注册百度统计账号
2. 添加站点，获取统计代码
3. 在 `<head>` 中嵌入统计 JS

接入后重点关注：
- **受访页面**：哪些文章有流量
- **搜索词**：用户通过哪些关键词进来
- **来源分析**：流量来自百度搜索/外部链接/直接访问

## 7. 适配移动端

百度从 2018 年起就全面推"移动优先索引"。对于 Hugo 静态站来说，只要主题是响应式设计，这个条件天然满足。额外做一个配置：

```html
<meta name="applicable-device" content="pc,mobile">
```

## 总结

上面这些操作做完，一个个人站的基础百度SEO就算配齐了。这些都是"标配"，做了不一定有排名，不做一定没有。真正的流量增长还需要内容质量和外链建设来支撑，那是后话了。
