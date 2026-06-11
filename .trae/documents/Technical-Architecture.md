# Chyyl's Life - 技术架构文档

## 1. 架构设计

```mermaid
graph TB
    A[GitHub Repository] -->|Push| B[Netlify CI/CD]
    B -->|Build| C[Hexo Generate]
    C -->|Deploy| D[Netlify CDN]
    D -->|Serve| E[访问者浏览器]
    E --> F[chyyl.netlify.app]
```

## 2. 技术选型

| 类别 | 技术 | 版本 |
|------|------|------|
| 博客框架 | Hexo | 7.x |
| 主题 | NexT | 8.x |
| 运行时 | Node.js | 18.x |
| 部署平台 | Netlify | - |
| 源码托管 | GitHub | - |

## 3. 路由定义

| 路由 | 页面 | 说明 |
|------|------|------|
| / | 首页 | 文章列表、侧边栏 |
| /about/ | 关于页 | 个人介绍 |
| /archives/ | 归档页 | 按时间整理的文章 |
| /categories/ | 分类页 | 按分类整理的文章 |
| /tags/ | 标签页 | 按标签整理的文章 |
| /*/ | 文章页 | 单篇文章详情 |

## 4. 主题配置

### 4.1 NexT 主题配置
- **scheme**: Pisces（双栏布局）
- **theme_color**: 深色主题
- **logo**: 博客图标
- **favicon**: 网站图标
- **menu**: 导航菜单项

### 4.2 社交链接
- GitHub
- Twitter/X
- Email

### 4.3 评论系统
- 使用 utterances 或 Disqus（可选）

## 5. 内容管理

### 5.1 文章格式
```markdown
---
title: 文章标题
date: YYYY-MM-DD
categories:
  - 分类1
  - 分类2
tags:
  - 标签1
  - 标签2
---

文章内容...
```

### 5.2 草稿管理
- 草稿存放在 `_drafts` 目录
- 使用 `hexo publish` 命令发布

## 6. 自动化部署

### 6.1 Netlify 配置
- **Build command**: `hexo generate`
- **Publish directory**: `public`
- **Node.js version**: 18

### 6.2 环境变量
- 无需特殊环境变量
- 依赖通过 package.json 管理
