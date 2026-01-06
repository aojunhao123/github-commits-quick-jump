# GitHub Commits Quick Jump

中文 | [English](./README.md)

> 🚀 一键跳转到 GitHub 项目的第一个 commit，探索项目最初的样子

## 功能

在 GitHub commits 历史页面添加两个快捷按钮：

- **⏮ First** - 跳转到最新的 commits（第一页）
- **Last ⏭** - 跳转到最早的 commit（最后一页）

## 安装

### 前置要求

安装浏览器扩展（任选其一）：
- [Tampermonkey](https://www.tampermonkey.net/) (推荐，支持 Chrome/Firefox/Edge/Safari)
- [Greasemonkey](https://www.greasespot.net/) (Firefox)
- [Violentmonkey](https://violentmonkey.github.io/)

### 安装脚本

**方式一：从 Greasy Fork 安装（推荐）**

[![Install from Greasy Fork](https://img.shields.io/badge/Install-Greasy%20Fork-red)](https://greasyfork.org/scripts/561623-github-commits-quick-jump)

**方式二：从 GitHub 直接安装**

点击下方链接，扩展会自动识别并提示安装：

👉 [安装脚本](https://raw.githubusercontent.com/aojunhao123/github-commits-quick-jump/main/index.js)

## 使用方法

1. 访问任意 GitHub 仓库主页（脚本会自动获取 commit 总数）
2. 进入 commits 历史页面
3. 在分页区域会出现 **⏮ First** 和 **Last ⏭** 按钮
4. 点击即可跳转

## 为什么需要这个？

GitHub 没有提供直接跳转到最后一页的功能。对于像 [ant-design](https://github.com/ant-design/ant-design)（3万+ commits）这样的大型项目，想查看第一个 commit 需要点击无数次分页按钮。

这个脚本让你一键穿越到项目诞生的那一刻 ✨

## License

MIT
