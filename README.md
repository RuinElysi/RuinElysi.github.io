# 我的博客（GitHub Pages）

基于 Jekyll + minima 主题。**不需要本地安装任何东西**——GitHub 会自动构建。

## 发布步骤（只需做一次）

1. 打开 GitHub Desktop
2. `File` → `Add Local Repository...`
3. 选这个文件夹：
   `C:\Users\86156\Documents\deepseek-harness\default-workspace\RuinElysi.github.io`
4. 点右上角 `Publish repository`
5. **把 `Name` 改成 `RuinElysi.github.io`** ← 必须一模一样
6. **取消勾选 `Keep this code private`**（Pages 需要公开仓库）
7. 点 `Publish repository`

等 1~2 分钟，访问：

```
https://ruinelysi.github.io
```

> 仓库名必须是 `<你的用户名>.github.io`，这是 GitHub 用户站的硬性要求。
> 发布后 `Settings → Pages` 里应显示 `Your site is live at ...`。

## 写新文章

在 `_posts/` 下新建文件，文件名格式：

```
YYYY-MM-DD-英文短标题.md
```

文件开头必须有 front matter：

```yaml
---
layout: post
title: "文章标题"
date: 2026-12-08 10:00:00 +0800
categories: [engineering]
tags: [标签1, 标签2]
---
```

正文直接写 Markdown。**文件名里的日期和 front matter 的 date 要一致。**

## 改站点信息

| 想改什么 | 改哪里 |
|---|---|
| 站名、描述 | `_config.yml` 的 `title` / `description` |
| 顶部导航 | `_config.yml` 的 `header_pages` |
| 关于页 | `about.md` |
| 首页引言 | `index.md` |

## 本地预览（可选）

不需要。真要预览才装 Ruby + Jekyll：

```bash
gem install bundler jekyll
bundle exec jekyll serve
```

## 注意

- `_site/` 和 `.jekyll-cache/` 已被忽略，不要提交
- 图片放 `assets/` 下，Markdown 里用 `/assets/xxx.png` 引用
