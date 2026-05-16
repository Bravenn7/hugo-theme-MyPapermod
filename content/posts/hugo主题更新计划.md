---
title: "hugo主题更新计划"
date: 2026-05-16T14:10:45+08:00
lastmod: 2026-05-16T14:19:00+08:00
draft: false
tags: ["更新计划"]
---

## hugo主题更新计划

#### 更新

- [x] 首页一言功能
- [x] 菜单栏搜索功能
- [ ] 评论功能
- [ ] 文章页显示目录

#### 调整

- [x] 菜单选项增加**分类**、**标签**、**关于**
- [x] 页脚增加**备案号**、**运行天数**、**访问量**和**访问人数**
- [ ] 亮色模式下背景色调整
- [ ] 分类和标签页面的名称字体

#### 修复

- [x] 明暗切换按钮失效

#### 文件结构

```bash
/var/www/myblog/
├── archetypes
│   └── default.md
├── assets
│   └── css
│       └── extended
├── content
│   ├── posts
│   │   └── 文章.md
│   ├── about.md
│   └── search.md
├── data
├── layouts
│   └── partials
│       ├── extend_head.html
│       └── footer.html
├── layouts_backup
│   └── partials
│       ├── comments.htm
│       ├── extend_head.html
│       └── footer.html
├── static
│   ├── fonts
│   │   ├── AaGDKBSYMB.woff2
│   │   └── AaSNKS.woff2
│   ├── apple-touch-icon.png
│   ├── favicon-96x96.png
│   ├── favicon.ico
│   ├── favicon.svg
│   ├── robots.txt
│   ├── web-app-manifest-192x192.png
│   └── web-app-manifest-512x512.png
├── themes
│   └── PaperMod
│       ├── assets
│       ├── i18n
│       ├── images
│       ├── layouts
│       ├── go.mod
│       ├── LICENSE
│       ├── README.md
│       └── theme.toml
├── hugo.log
└── hugo.toml
```

