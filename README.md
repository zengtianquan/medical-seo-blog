# 医药SEO学习笔记

个人技术博客，记录医药行业 SEO 优化的学习过程和实战经验。

## 技术栈

- **静态生成**: Hugo v0.161.1 (Extended)
- **主题**: hugo-theme-stack
- **托管**: GitHub Pages
- **CI/CD**: GitHub Actions

## 本地开发

```bash
# 启动开发服务器
hugo server -D

# 构建
hugo build

# 构建并压缩
hugo --minify
```

## 目录结构

```
├── archetypes/    # 文章模板
├── assets/        # 静态资源
├── content/       # 文章内容 (Markdown)
│   └── post/      # 博客文章
├── layouts/       # 自定义模板
│   └── partials/  # SEO 相关自定义组件
├── static/        # 静态文件
└── themes/        # 主题（Git Submodule）
```

## SEO 配置

- TDK 自定义模板
- JSON-LD 结构化数据
- 百度自动推送
- Sitemap 自动生成
- robots.txt
