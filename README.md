<p align="center">
  <a href="https://notareum.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/notareum/.github/main/assets/lockup_horizontal_dark.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/notareum/.github/main/assets/lockup_horizontal_light.png" />
      <img src="https://raw.githubusercontent.com/notareum/.github/main/assets/lockup_horizontal_light.png" alt="Notareum" width="320" />
    </picture>
  </a>
</p>

<h1 align="center">Notareum Website</h1>

<p align="center">
  The source of <a href="https://notareum.com">notareum.com</a>, the public site of the Notareum Protocol:<br />
  an open standard for sharing blockchain resources safely, on every chain.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-14-black?logo=next.js" alt="Next.js 14" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript 5" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS 3" />
  <img src="https://img.shields.io/badge/output-static%20export-lightgrey" alt="Static export" />
</p>

<p align="center">
  <a href="https://notareum.com">Live site</a> ·
  <a href="https://app.notareum.com">App</a> ·
  <a href="https://docs.notareum.com">Docs</a> ·
  <a href="https://notareum.com/whitepaper">Whitepaper</a> ·
  <a href="https://github.com/notareum/protocol">Protocol spec</a>
</p>

---

## Overview

This is the marketing site for Notareum. It explains the protocol's architecture, the `.nota` file format, the developer SDKs, the ecosystem, the NOTA token, and the use cases, for builders, partners, and anyone new to the project.

It is a Next.js App Router project built as a fully static export, so it can be hosted anywhere that serves files.

### Pages

| Route | Description |
| --- | --- |
| `/` | Landing page: hero, the problem and the solution, architecture, the `.nota` format, process, SDK, ecosystem, use cases, token |
| `/protocol` | Protocol architecture in depth |
| `/developers` | Developer SDKs and resources |
| `/ecosystem` | Ecosystem partners and integrations |
| `/token` | NOTA token utility and distribution |
| `/whitepaper` | Whitepaper viewer and download |
| `/about` | About Notareum Labs |
| `/privacy`, `/privacy-policy` | Privacy policy |
| `/terms` | Terms of service |

## Tech stack

| Technology | Purpose |
| --- | --- |
| **Next.js 14** | React framework (App Router, static export) |
| **TypeScript 5** | Type safety |
| **Tailwind CSS 3** | Styling |
| **next-themes** | Dark and light mode |
| **Inter** | Typeface, loaded with `next/font` |
| **ESLint** | Linting |

## Project structure

```
├── .github/workflows/     Production deploy workflow
├── docs/                  Project notes and goals
├── public/                Static assets, robots.txt, web manifest, .htaccess
├── src/
│   ├── app/               App Router pages and layouts
│   │   ├── layout.tsx     Root layout: metadata, fonts, theme
│   │   ├── page.tsx       Home page composition
│   │   ├── globals.css    Global styles and CSS custom properties
│   │   ├── sitemap.ts     Sitemap generation
│   │   └── */page.tsx     One directory per route
│   └── components/        Page sections and shared UI
├── tailwind.config.ts     Theme tokens
├── next.config.js         Static export and image settings
└── package.json
```

## Getting started

Requires Node.js 18 or newer and npm 9 or newer.

```bash
git clone https://github.com/notareum/website.git
cd website
npm install
```

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Pages refresh as you save.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build the static export into `out/` |
| `npm run start` | Serve a production build locally |
| `npm run lint` | Run ESLint |

## Deployment

`next.config.js` sets `output: 'export'`, so `npm run build` produces a self-contained `out/` directory. URLs end in a trailing slash, and images are served unoptimized because there is no image server at runtime.

### Automated

A push to the `prod/deploy` branch runs [`.github/workflows/deploy-prod.yml`](.github/workflows/deploy-prod.yml), which builds the site and uploads `out/` to the host over FTP. The workflow can also be started by hand from the Actions tab.

Secrets it needs:

| Secret | Description |
| --- | --- |
| `FTP_SERVER` | FTP hostname |
| `FTP_USERNAME` | FTP username |
| `FTP_PASSWORD` | FTP password |

Optional variable:

| Variable | Description | Default |
| --- | --- | --- |
| `FTP_SERVER_DIR` | Remote directory to upload into | `/public_html/` |

### Manual

```bash
npm run build
```

Then upload the contents of `out/` to your host.

## Contributing

1. Branch from `master`.
2. Follow [Conventional Commits](https://www.conventionalcommits.org/), one logical change per commit.
3. Run `npm run lint` before opening a pull request.
4. Open the pull request against `master`. Production is released separately by updating `prod/deploy`.

## License

Copyright © Notareum Labs. All rights reserved. This repository does not carry an open-source license.
