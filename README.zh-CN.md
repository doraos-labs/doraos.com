<p align="center">
  <img src="./assets/doraos-horizontal-cobalt.svg" alt="DoraOS" height="44">
</p>

<p align="center">
  <strong>以开源为底座，融万核之力，启具身万物。</strong><br>
  生来更开放 · 运行更实时 · 行动更可靠
</p>

<p align="center">
  <a href="./README.md">English</a> | 简体中文
</p>

<p align="center">
  <a href="https://doraos.com"><strong>官方网站：doraos.com</strong></a> ·
  <a href="https://atomgit.com/doraos/DoraOS">AtomGit 主仓</a> ·
  <a href="https://github.com/doraos-labs/DoraOS">GitHub 仓库</a> ·
  <a href="https://www.apache.org/licenses/LICENSE-2.0">Apache-2.0</a>
</p>

---

## 项目简介

本仓库为 **[DoraOS](https://doraos.com)**（面向具身智能机器人的开源操作系统，采用 **Apache License 2.0** 开源协议）的官方网站源码仓库。

- **官方网站**：[https://doraos.com](https://doraos.com)（已通过 GitHub Pages 部署上线）
- **DoraOS 核心源码仓库**：
  - AtomGit（开发主仓 / 国内高速直连）：[https://atomgit.com/doraos/DoraOS](https://atomgit.com/doraos/DoraOS)
  - GitHub（国际同步镜像）：[https://github.com/doraos-labs/DoraOS](https://github.com/doraos-labs/DoraOS)

## 网站特性

- **纯原生实现**：原生 HTML / CSS / JavaScript，无任何 CSS/JS 框架与构建依赖，加载极快。
- **Design Tokens 与浅色/深色双模式**：全站颜色统一由 CSS 自定义属性管理，支持浅色与深色模式一键切换，文字对比度满足 WCAG AA 标准。
- **南北向交互式架构图**：支持点击切换北向模型类别、DoraOS 核心边界（具身工具链 + DORA 零拷贝中间件 + 以麒麟 XKernel 为重点的多内核底座）与南向硬件/算力/星闪，支持「北→南 执行」与「南→北 数据」动态流向切换。
- **中英双语 & 全端响应式**：内置中英文一键切换与双仓库智能分流（中文默认主推 AtomGit，英文默认主推 GitHub），完整适配桌面端与移动端。

## 目录结构

```text
.
├── index.html                                # 官网单页主文件（中英双语 + 浅/深色）
├── assets/
│   ├── doraos-horizontal-cobalt.svg          # 浅色模式主 Logo
│   ├── doraos-horizontal-cobalt-inverse.svg  # 深色模式反白 Logo
│   └── doraos-icon-cobalt.svg                # Favicon / 品牌图标
├── README.md                                 # 英文说明（默认）
└── README.zh-CN.md                           # 简体中文说明
```

## 本地预览

无需安装依赖，直接用浏览器打开 `index.html`，或在项目目录下启动本地静态服务：

```bash
python3 -m http.server 8080
```

随后在浏览器访问 `http://localhost:8080` 即可预览。

## 部署与同步

- 通过 **GitHub Pages** 从 `main` 分支发布至自定义域名 **[https://doraos.com](https://doraos.com)**。
- 网站源码同时托管于 AtomGit（`git@atomgit.com:doraos/doraos.com.git`）与 GitHub（`git@github.com:doraos-labs/doraos.com.git`）。

## 开源协议

本项目基于 [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) 协议开源。
