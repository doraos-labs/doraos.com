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
  <a href="https://atomgit.com/doraos/DoraOS">AtomGit</a> ·
  <a href="https://github.com/doraos-labs/DoraOS">GitHub</a> ·
  <a href="https://www.apache.org/licenses/LICENSE-2.0">Apache-2.0</a>
</p>

---

## 项目简介

**[DoraOS](https://doraos.com)**（面向具身智能机器人的开源操作系统，采用 **Apache License 2.0** 协议）官方网站。

- **官方网站**：[https://doraos.com](https://doraos.com)
- **DoraOS 源码仓库**：
  - AtomGit：[https://atomgit.com/doraos/DoraOS](https://atomgit.com/doraos/DoraOS)
  - GitHub：[https://github.com/doraos-labs/DoraOS](https://github.com/doraos-labs/DoraOS)

## 网站特性

- **纯原生静态架构**：原生 HTML / CSS / JavaScript 实现，无框架依赖，加载迅速。
- **Design Tokens 与浅色/深色双模式**：CSS 自定义属性统一管理配色，支持浅色与深色模式切换，满足 WCAG AA 对比度标准。
- **南北向交互式架构图**：直观展示北向模型类别、DoraOS 核心范围（具身工具链、DORA 零拷贝中间件及以麒麟 XKernel 为重点的多内核底座）与南向算力芯片、星闪联接及机器人本体，支持双向数据流切换。
- **中英双语 & 全端适配**：支持中英文一键切换，适配桌面端与移动端浏览。

## 目录结构

```text
.
├── index.html                                # 官网主页面
├── assets/
│   ├── doraos-horizontal-cobalt.svg          # 浅色模式 Logo
│   ├── doraos-horizontal-cobalt-inverse.svg  # 深色模式 Logo
│   └── doraos-icon-cobalt.svg                # 品牌图标 / Favicon
├── README.md                                 # 英文说明
└── README.zh-CN.md                           # 简体中文说明
```

## 本地预览

直接用浏览器打开 `index.html`，或在项目根目录启动本地静态服务：

```bash
python3 -m http.server 8080
```

随后访问 `http://localhost:8080` 即可预览。

## 开源协议

本项目基于 [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) 协议开源。
