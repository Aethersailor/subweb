<div align="center">
  <h1>✨ SubWeb</h1>
  <p><strong>A polished web frontend for converting subscriptions with subconverter</strong></p>
  <p>English · <a href="README-zh-CN.md">简体中文</a></p>

[![GitHub stars](https://img.shields.io/github/stars/Aethersailor/subweb?style=flat-square&logo=github)](https://github.com/Aethersailor/subweb/stargazers)
[![Docker Pulls](https://img.shields.io/docker/pulls/aethersailor/subweb?style=flat-square&logo=docker)](https://hub.docker.com/r/aethersailor/subweb)
[![License](https://img.shields.io/github/license/Aethersailor/subweb?style=flat-square)](LICENSE)

  <p>
    <a href="https://sub.asailor.org">🌐 Live Demo</a> •
    <a href="#quick-start">🚀 Quick Start</a> •
    <a href="#deployment">📦 Deployment</a> •
    <a href="DEPLOY_CLOUDFLARE.md">☁️ Cloudflare Pages Deployment</a>
  </p>
</div>

---

## 📖 Overview

SubWeb is a lightweight **Vue 3** frontend for [subconverter](https://github.com/tindy2013/subconverter) that helps you generate subscription links for Clash, Surge, Quantumult X, and other clients.

> This project is a fork of [stilleshan/subweb](https://github.com/stilleshan/subweb) with bug fixes and feature enhancements.

### ✨ Highlights

- 🎨 **Modern interface** built with Vue 3, with a responsive layout, keyboard navigation, and dark mode.
- ☁️ **Cloudflare Pages first**. The static frontend and runtime configuration are served at the edge. Conversion requests go directly to the selected backend.
- 🔍 **Backend capability detection**. SubWeb distinguishes SubConverter-Extended from legacy backends and displays the corresponding targets and options.
- 🧩 **Structured source options**. Specify a tag, provider name, update interval, and provider download route for each SubConverter-Extended source. The frontend formats these as source parameters.
- 🔗 **Configurable short links**. Short links are disabled by default. Operators can configure their own short-link service as needed.
- 🐳 **One-command Docker deployment**. Images are available for x86 and ARM.
- ⚙️ **Customizable settings** for the backend API, remote configurations, site name, and more.

---

## 🧩 Related Projects

| Project | Description |
| :--- | :--- |
| [Aethersailor/subweb](https://github.com/Aethersailor/subweb) | 📌 This project's subscription conversion frontend |
| [Aethersailor/SubConverter-Extended](https://github.com/Aethersailor/SubConverter-Extended) | 🔗 Companion backend with additional features |
| [Aethersailor/cf-shortlink-worker](https://github.com/Aethersailor/cf-shortlink-worker) | 🔗 Companion short-link service deployable on Cloudflare Workers |
| [Aethersailor/Custom_OpenClash_Rules](https://github.com/Aethersailor/Custom_OpenClash_Rules) | 📜 Custom routing rules for OpenClash |

---

<a id="quick-start"></a>

## 🚀 Quick Start

### Try It Online

Open the live demo to try subscription conversion.

**👉 [https://sub.asailor.org](https://sub.asailor.org)**

---

<a id="deployment"></a>

## 📦 Deployment

### Option 1. Cloudflare Pages (Recommended)

> Pages hosts the frontend and runtime configuration. Subscription conversion still requires a publicly accessible SubConverter-Extended or legacy backend.

See [DEPLOY_CLOUDFLARE.md](DEPLOY_CLOUDFLARE.md) for the full deployment guide in Chinese.

1. Fork this project to your GitHub account.
2. Connect your repository to Cloudflare Pages.
3. Set the build command to `npm run build` and the output directory to `dist`.
4. Optionally, customize the configuration through environment variables.

---

### Option 2. Docker

#### 🟢 Quick Local Deployment

```bash
docker run -d --name subweb --restart always \
  -p 18080:80 \
  aethersailor/subweb:latest
```

Open `http://127.0.0.1:18080`.

#### 🔧 Deployment with Custom Settings

Mount a configuration directory to customize the site name, backend API, short-link service, and other settings.

```bash
docker run -d --name subweb --restart always \
  -p 18080:80 \
  -v /your/path/conf:/usr/share/nginx/html/conf \
  -e API_URL='https://api.example.com' \
  -e SITE_NAME='My Subscription Converter' \
  aethersailor/subweb:latest
```

When no configuration environment variables are supplied, the startup script writes the default configuration only if the mounted directory has no `config.js`. It preserves any existing configuration. When you supply `API_URL`, `SITE_NAME`, `SHORT_URL`, or `ENABLE_SHORT_URL`, the script regenerates the configuration atomically at each startup so environment variable changes take effect reliably.

The image is published for both `linux/amd64` and `linux/arm64`. It serves the static frontend. GitHub Actions builds the frontend ahead of time, so the host does not need to compile it at runtime.

The image is published to both Docker Hub (`aethersailor/subweb:latest`) and GitHub Container Registry (`ghcr.io/aethersailor/subweb:latest`). You can use either registry. Once a stable release is published, you can replace `latest` with its corresponding `v*` tag.

> 💡 **Recommended.** Use Nginx as a reverse proxy and configure HTTPS.

---

## ⚙️ Configuration

Example `config.js` file.

```javascript
window.config = {
  // Site title
  siteName: 'Subconverter Web',

  // Backend APIs
  apiBackends: [
    {
      name: 'Aethersailor Backend',
      url: 'https://api.asailor.org',
      type: 'subconverter-extended',
    },
    {
      name: 'Feiyang Enhanced Backend',
      url: 'https://api.v1.mk',
      type: 'auto',
    },
  ],

  // Enable short links
  // Off by default. Enabling it sends the full conversion URL to the short-link service.
  enableShortUrl: false,

  // Short-link service URL
  shortUrl: '',

  // Home page menu
  menuItem: [
    {
      title: 'Custom_OpenClash_Rules',
      link: 'https://github.com/Aethersailor/Custom_OpenClash_Rules',
      target: '_blank',
    },
  ],

  // Remote configuration options
  remoteConfigOptions: [
    {
      value:
        'https://raw.githubusercontent.com/Aethersailor/Custom_OpenClash_Rules/refs/heads/main/cfg/Custom_Clash.ini',
      text: 'Aethersailor Rules Standard',
    },
    {
      value:
        'https://raw.githubusercontent.com/Aethersailor/Custom_OpenClash_Rules/refs/heads/main/cfg/Custom_Clash_Lite.ini',
      text: 'Aethersailor Rules Lite',
    },
    {
      value:
        'https://raw.githubusercontent.com/Aethersailor/Custom_OpenClash_Rules/refs/heads/main/cfg/Custom_Clash_GFW.ini',
      text: 'Aethersailor Rules Minimal GFW',
    },
    {
      value:
        'https://raw.githubusercontent.com/Aethersailor/Custom_OpenClash_Rules/refs/heads/main/cfg/Custom_Clash_Full.ini',
      text: 'Aethersailor Rules Full Routing',
    },
  ],
};
```

---

## 🔗 Acknowledgments

Thanks to the upstream project.

- [stilleshan/subweb](https://github.com/stilleshan/subweb), the upstream project

---

## 📄 License

This project is open source under the [GPL-3.0](LICENSE) license.

---

<div align="center">
  <sub>Made with ❤️ by <a href="https://github.com/Aethersailor">Aethersailor</a></sub>
</div>
