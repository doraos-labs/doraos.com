<p align="center">
  <img src="./assets/doraos-horizontal-cobalt.svg" alt="DoraOS" height="44">
</p>

<p align="center">
  <strong>One Open Foundation. Across Every Kernel. Into Every Body.</strong><br>
  Open by Design · Real-Time at Core · Built to Act
</p>

<p align="center">
  English | <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://doraos.com"><strong>doraos.com</strong></a> ·
  <a href="https://github.com/doraos-labs/DoraOS">GitHub</a> ·
  <a href="https://atomgit.com/doraos/DoraOS">AtomGit</a> ·
  <a href="https://www.apache.org/licenses/LICENSE-2.0">Apache-2.0</a>
</p>

---

## Overview

Official website of **[DoraOS](https://doraos.com)** — an open-source operating system for embodied AI robots under the **Apache License 2.0**.

- **Website**: [https://doraos.com](https://doraos.com)
- **DoraOS Source Code**:
  - GitHub: [https://github.com/doraos-labs/DoraOS](https://github.com/doraos-labs/DoraOS)
  - AtomGit: [https://atomgit.com/doraos/DoraOS](https://atomgit.com/doraos/DoraOS)

## Key Features

- **Native Static Architecture**: Built with pure HTML, CSS, and JavaScript with zero framework overhead.
- **Design Tokens & Dual Theme**: Unified CSS custom properties supporting Light and Dark modes with WCAG AA contrast.
- **Interactive North–South Architecture**: Visualizes northbound embodied AI models, the DoraOS core scope (Toolchains, DORA zero-copy middleware, and pluggable OS kernels including Kylin XKernel, Linux, and OpenHarmony), and southbound silicon, NearLink, sensors, and robot bodies.
- **Bilingual & Responsive**: Full English and Chinese support across desktop and mobile viewports.

## Project Structure

```text
.
├── index.html                                # Website entry page
├── assets/
│   ├── doraos-horizontal-cobalt.svg          # Light-theme logo
│   ├── doraos-horizontal-cobalt-inverse.svg  # Dark-theme logo
│   └── doraos-icon-cobalt.svg                # Brand icon / favicon
├── README.md                                 # English README
└── README.zh-CN.md                           # Simplified Chinese README
```

## Local Preview

Open `index.html` directly in a browser, or run a local static server:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## License

Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
