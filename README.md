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
  <a href="https://doraos.com"><strong>Live Website: doraos.com</strong></a> ·
  <a href="https://github.com/doraos-labs/DoraOS">GitHub Repo</a> ·
  <a href="https://atomgit.com/doraos/DoraOS">AtomGit Repo</a> ·
  <a href="https://www.apache.org/licenses/LICENSE-2.0">Apache-2.0</a>
</p>

---

## About

This repository hosts the official website for **[DoraOS](https://doraos.com)** — an open-source operating system for embodied AI robots licensed under **Apache License 2.0**.

- **Website**: [https://doraos.com](https://doraos.com) (deployed via GitHub Pages)
- **Core Source Repositories**:
  - GitHub: [https://github.com/doraos-labs/DoraOS](https://github.com/doraos-labs/DoraOS)
  - AtomGit (Primary Development & China Fast Access): [https://atomgit.com/doraos/DoraOS](https://atomgit.com/doraos/DoraOS)

## Highlights

- **Pure Native Stack**: Built with vanilla HTML, CSS, and JavaScript — zero frameworks, zero build step, fast static delivery.
- **Design Tokens & Dual Theme**: Managed via CSS Custom Properties with Light / Dark mode switching and WCAG AA contrast compliance.
- **Interactive North–South Architecture**: Explore northbound embodied AI layers, the DoraOS core scope (Toolchains + DORA zero-copy middleware + pluggable OS kernels led by Kylin XKernel, Linux, and OpenHarmony), and southbound silicon, NearLink, sensors, and robot bodies.
- **Bilingual (ZH / EN) & Responsive**: Full Chinese/English switching with smart repository routing (AtomGit primary in Chinese, GitHub primary in English) and mobile-first responsive layouts.

## Project Structure

```text
.
├── index.html                                # Main bilingual single-page website
├── assets/
│   ├── doraos-horizontal-cobalt.svg          # Primary light-theme lockup
│   ├── doraos-horizontal-cobalt-inverse.svg  # Dark-theme inverse lockup
│   └── doraos-icon-cobalt.svg                # Favicon / brand mark
├── README.md                                 # English README (default)
└── README.zh-CN.md                           # Simplified Chinese README
```

## Local Preview

Since the website is pure static HTML/CSS/JS, you can open `index.html` directly in your browser or serve it locally:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deployment

- Automatically published via **GitHub Pages** to **[https://doraos.com](https://doraos.com)** from the `main` branch.
- Mirrored across GitHub (`git@github.com:doraos-labs/doraos.com.git`) and AtomGit (`git@atomgit.com:doraos/doraos.com.git`).

## License

Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
