# Introduce Yourself

利用 **us.kg 注册域名 + Cloudflare 解析 + GitHub 存储** 三项技术，零成本搭建个人博客网站。

## 技术栈

| 技术 | 角色 |
|---|---|
| us.kg | 注册域名，获得博客的访问地址 |
| Cloudflare | DNS 解析、SSL 证书、CDN 加速、安全防护 |
| GitHub | 博客源码存储，GitHub Pages 自动构建部署 |

## 整体流程

```
注册域名(us.kg) → 域名NS托管到Cloudflare → 配置DNS指向GitHub Pages
→ 仓库绑定自定义域名 → 开启HTTPS → 写作发布
```

## 快速开始

1. **注册域名**：在 us.kg 注册一个域名（详见 [docs/1-domain.md](docs/1-domain.md)）
2. **Cloudflare 解析**：将域名接入 Cloudflare，配置 DNS 记录（详见 [docs/2-cloudflare.md](docs/2-cloudflare.md)）
3. **GitHub 部署**：使用本仓库 `blog/` 目录作为博客源码，推送后自动发布（详见 [docs/3-github.md](docs/3-github.md)）

## 仓库结构

```
introduce-yourself/
├── README.md              # 本文件
├── docs/                  # 分步操作文档
│   ├── 1-domain.md        # us.kg 注册域名
│   ├── 2-cloudflare.md    # Cloudflare 解析与安全
│   └── 3-github.md        # GitHub 存储与 Pages 部署
└── blog/                  # 示例博客（Jekyll 站点，已脱敏）
    ├── _config.yml        # 站点配置（部署时替换为你的信息）
    ├── _layouts/          # 页面布局
    ├── _includes/         # 页眉页脚等公共片段
    ├── _posts/            # 文章（示例数据）
    ├── _tabs/             # 关于 / 归档 / 联系 页面
    ├── assets/            # 样式与脚本
    ├── index.md           # 首页入口
    └── CNAME              # 自定义域名（部署时替换）
```

## 示例数据说明

`blog/` 目录是一份**脱敏后的示例博客**：所有个人信息、真实文章、真实链接均已替换为占位内容。部署时只需把 `blog/_config.yml`、`blog/_tabs/`、`blog/_posts/` 中的内容替换为你的真实信息，样式与结构无需改动。

## 写作发布

在 `blog/_posts/` 下新建文章文件，front matter 示例：

```yaml
---
layout: post
title: "文章标题"
date: 2026-12-25 10:00:00 +08:00
tags:
  - 工作思考
---
```

注意：`date` 必须为当前或过去的时间，**未来日期的文章不会被 Jekyll 发布**。提交推送后，GitHub Actions 自动构建上线。

## 文章标签与栏目

文章按 `tags` 自动归入首页三栏栏目：**工作思考**、**生活随笔**、**技术实践**，标签与栏目名一致即可自动归档。

## 特别鸣谢（Acknowledgments）

感谢以下项目与工具（图标均取自官方站点 / CDN）：

<table>
  <tr>
    <td align="center"><a href="https://www.jetbrains.com/"><img src="assets/thanks/jetbrains.png" width="72" alt="JetBrains"><br><b>JetBrains</b></a><br>开发工具</td>
    <td align="center"><a href="https://nic.us.kg/"><img src="assets/thanks/uskg.png" width="72" alt="us.kg"><br><b>us.kg</b></a><br>域名注册</td>
    <td align="center"><a href="https://www.cloudflare.com/"><img src="assets/thanks/cloudflare.png" width="72" alt="Cloudflare"><br><b>Cloudflare</b></a><br>DNS 与 CDN</td>
    <td align="center"><a href="https://github.com/"><img src="assets/thanks/github.png" width="72" alt="GitHub"><br><b>GitHub</b></a><br>源码与部署</td>
    <td align="center"><a href="https://www.workbuddy.cn/"><img src="assets/thanks/workbuddy.png" width="72" alt="WorkBuddy"><br><b>WorkBuddy</b></a><br>AI 辅助搭建</td>
  </tr>
</table>
