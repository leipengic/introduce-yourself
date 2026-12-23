# 第三步：GitHub 存储与 Pages 部署

## GitHub 的角色

GitHub 负责博客源码的存储与自动部署：

- **仓库即版本备份**：每次提交都有历史记录，随时可回溯
- **GitHub Pages**：免费的静态站点托管
- **GitHub Actions**：实现"推送即发布"的自动化

## 操作步骤

### 1. 准备博客源码

- 使用本仓库 `blog/` 目录的内容作为博客源码（示例数据已脱敏，可放心使用）
- 复制到你自己的新仓库中

### 2. 创建仓库并推送

- 在 GitHub 创建新仓库（如 `yourname.github.io`）
- 将 `blog/` 目录内容提交并推送到该仓库

### 3. 开启 GitHub Pages

- 仓库 Settings → Pages
- Source 选择"从 main 分支部署"（Deploy from a branch）
- 保存后 GitHub 会生成默认访问地址（`https://用户名.github.io/仓库名`）

### 4. 绑定自定义域名

- 在 Pages 设置的"自定义域名（Custom domain）"中填入第一步注册的域名
- 将仓库根目录 `CNAME` 文件的内容改为你的域名
- GitHub 会自动签发 SSL 证书

### 5. 开启强制 HTTPS

- 域名绑定成功、解析生效后，在 Pages 设置中勾选**强制 HTTPS（Enforce HTTPS）**
- 访问域名确认 HTTPS 无警告

## 写作发布

在 `_posts/` 下新建文章，front matter 必填 `title`、`date`、`tags`：

```yaml
---
layout: post
title: "文章标题"
date: 2026-12-25 10:00:00 +08:00
tags:
  - 工作思考
---
```

提交推送后，GitHub Actions 自动构建发布。**注意：`date` 不能填未来时间，未来日期的文章不会被 Jekyll 发布。**

## 文章标签与栏目

文章按 `tags` 自动归入首页三栏栏目（**工作思考** / **生活随笔** / **技术实践**），标签名与栏目名一致即可自动归档，无需额外配置。

## 注意事项

- 仓库即备份，养成定期提交的习惯
- 部署后如页面样式未更新，多为 CDN 缓存，稍等片刻或清除缓存即可
- 博客布局已通过 `_config.yml` 的 defaults 配置默认指定，新文章无需手写 `layout: post`
