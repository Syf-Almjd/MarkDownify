# MarkDownify

**Convert PDFs, Word, Excel, PowerPoint, EPUB, HTML, images and ZIP archives into clean, compact Markdown, entirely in your browser, to cut the noise you paste into LLM prompts.**

[![Live app](https://img.shields.io/badge/live-markdownify.qzz.io-00dc82)](https://markdownify.qzz.io/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/MarkDownify)](https://github.com/Syf-Almjd/MarkDownify/commits/main)
[![Stars](https://img.shields.io/github/stars/Syf-Almjd/MarkDownify?style=flat)](https://github.com/Syf-Almjd/MarkDownify/stargazers)
[![Nuxt 4](https://img.shields.io/badge/Nuxt-4-00dc82?logo=nuxtdotjs&logoColor=white)](https://nuxt.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node 22](https://img.shields.io/badge/node-22-339933?logo=nodedotjs&logoColor=white)](.nvmrc)

<p align="center">
  <img src="public/og-image.png" alt="MarkDownify: DOCX, PDF, XLSX and PPTX files flowing into one Markdown document" width="360">
</p>

**Try it:** https://markdownify.qzz.io/

## What it does

LLM context windows fill up with layout noise: styling metadata, long URLs, runs of blank lines, padded table cells. MarkDownify parses a document on your machine, writes it out as plain structural Markdown, and lets you tighten it further with per-file rules while a live token counter shows the effect. There is no upload step and no backend: the app is a static single-page Nuxt app (`ssr: false`).

> **A note on the numbers.** The app's headline "up to 70% fewer tokens" and its API-cost calculator rest on an *assumed* 70% reduction ratio written into the code, not on a published benchmark. Actual savings depend heavily on the document. Treat the calculator as an estimate.

## Features

- **Many input formats**: PDF, DOCX, XLSX/XLS/CSV, PPTX, EPUB, HTML, JSON/XML, plain text and source code, images (metadata, plus optional OCR), audio/video (file metadata and duration only, no transcription), and ZIP archives (each entry converted recursively and merged).
- **Runs in the browser**: parsing uses `mammoth`, `xlsx`, `pdfjs-dist`, `jszip`, `turndown` and `tesseract.js` client-side. Files are not sent to a server by this app.
- **Per-document optimization rules**: *Strip images* (`![alt](url)` becomes `[Image: alt]`), *Strip hyperlink URLs* (keep anchor text), *Collapse whitespace*, *Compact tables*.
- **Prompt packaging**: wrap output in an XML `<document_context>` block or prepend a system-prompt preset.
- **Persistent workspace**: conversion history is kept in the browser's `localStorage`, with automatic pruning of the oldest items when the quota is hit.
- **Export**: copy, download `.md`, or download everything as a ZIP.
- **Installable PWA** with a web manifest, plus SEO and crawler metadata (`robots.txt`, `sitemap.xml`, `ai.txt`).
- **Companion MCP server**: the same idea as a Claude Desktop/CLI tool lives in [cli-doc2md-mcp](https://github.com/Syf-Almjd/cli-doc2md-mcp).

## Architecture

```mermaid
flowchart LR
    U["User: drop, paste or pick files"] --> DZ["DropZone.vue"]
    DZ --> CF["convertFile() in converter.ts"]
    CF -->|"docx"| W["mammoth"]
    CF -->|"xlsx / xls / csv"| X["xlsx"]
    CF -->|"pptx / epub / zip"| Z["jszip"]
    CF -->|"pdf"| P["pdfjs-dist"]
    CF -->|"png / jpg, OCR on"| O["tesseract.js"]
    CF -->|"html"| T["turndown"]
    CF -->|"text / code / json / xml"| TX["plain text formatter"]
    W --> M["Markdown"]
    X --> M
    Z --> M
    P --> M
    O --> M
    T --> M
    TX --> M
    M --> OPT["optimizeMarkdownContent(): strip images, strip links, compact tables, collapse whitespace"]
    OPT --> FP["FilePreview.vue: live token view, XML wrapper, prompt presets"]
    FP --> OUT["Copy / download .md / ZIP"]
    FP -.-> LS[("localStorage workspace")]
```

## Tech stack

| Area | Technology |
|---|---|
| Framework | Nuxt 4 (Vue 3, SPA mode), TypeScript |
| UI | Nuxt UI 4, Tailwind CSS 4, Lucide and Simple Icons via Iconify |
| Document parsing | mammoth, SheetJS (`xlsx`), pdf.js (`pdfjs-dist`), JSZip, Turndown, marked |
| OCR | tesseract.js (English language data is fetched from a CDN on first use, then cached by the browser) |
| Tooling | pnpm, ESLint (`@nuxt/eslint`), `nuxt typecheck`, Renovate |
| Delivery | Static build or Node server (`.output`), Dockerfile (Node 22 Alpine), GitHub Actions (lint and typecheck) |

## Project structure

```text
MarkDownify/
├── app/
│   ├── pages/index.vue          # workspace, history, cost calculator, FAQ
│   ├── components/
│   │   ├── DropZone.vue         # drag-and-drop and clipboard paste input
│   │   └── FilePreview.vue      # per-file preview, rules, XML/prompt packaging
│   └── utils/converter.ts       # the conversion and optimization engine
├── public/                      # favicon, manifest, og-image, robots/sitemap/ai.txt
├── nuxt.config.ts               # SPA mode, SEO metadata
├── Dockerfile
└── .github/workflows/ci.yml     # lint + typecheck
```

## Getting started

Prerequisites: Node.js 22 (see `.nvmrc`) and [pnpm](https://pnpm.io/) 10.

```bash
git clone https://github.com/Syf-Almjd/MarkDownify.git
cd MarkDownify
pnpm install
pnpm dev          # http://localhost:3000
```

Other scripts (from `package.json`):

```bash
pnpm build        # production build
pnpm preview      # preview the production build
pnpm lint         # ESLint
pnpm typecheck    # nuxt typecheck
```

With Docker:

```bash
docker build -t markdownify .
docker run -p 3000:3000 markdownify
```

## Troubleshooting

- **Very large spreadsheets freeze the tab.** Enable *Compact Tables*, or split the workbook into smaller files before uploading.
- **OCR does not start.** The first OCR run needs a network connection to fetch the English language data; afterwards the browser caches it.
- **"Workspace could not save" warnings.** `localStorage` is limited (about 5 MB). MarkDownify prunes the oldest history entries automatically; use *Clear Workspace* to reset.

## Prompt presets

<details>
<summary>Example system prompts to pair with MarkDownify output</summary>

**Spreadsheets and numeric tables**

```text
You are an expert financial analyst and data scientist.
The following is an optimized, compressed markdown grid extracted from a local spreadsheet.
Please digest the tables inside `<document_context>`.
1. Double-check all row/column headers before aggregating numeric metrics.
2. If calculations are requested, write down the formula step by step.
3. Keep answers tabular whenever comparing multiple columns.
```

**Long PDFs and technical specifications**

```text
You are a senior system architect reviewing a technical specification.
The context below has been stripped of margins, blank layouts and repeated footers to save tokens.
Extract the hard requirements, API parameters and typing schemas, and the non-functional
performance and scale requirements. Cite page and section numbers when quoting parameters.
```

**Codebase ZIP archives**

```text
You are a principal software engineer auditing a codebase.
The following markdown merges code files extracted from a ZIP archive.
Identify security vulnerabilities or unhandled exceptions, the files that handle routing and state
management, and any modular reuse issues.
```

</details>

## Contributing: adding an optimization rule

1. Add a flag to the `OptimizationRules` interface in `app/utils/converter.ts`.
2. Implement it in `optimizeMarkdownContent()`.
3. Bind a checkbox for it in `app/components/FilePreview.vue`.

Run `pnpm lint && pnpm typecheck` before opening a pull request.

## Status

Actively used as a personal developer tool and a public web app. Audio/video support is metadata-only, and the token-saving figures shown in the UI are estimates (see the note above).

## License

[MIT](LICENSE). The project started from the Nuxt UI starter template, whose copyright notice is preserved in the license file.

## More projects

- [Ravel](https://github.com/Syf-Almjd/Ravel): zero-trust security gateway for LLM agents
- [agentic-clean-coded](https://github.com/Syf-Almjd/agentic-clean-coded): template where people and AI agents ship together
- [flutter_clean_coded](https://github.com/Syf-Almjd/flutter_clean_coded): feature-first Clean Architecture starter
- [dart_secure](https://github.com/Syf-Almjd/dart_secure): Flutter security toolkit on pub.dev

## Author

Built by **Saif Almajd**, full-stack and AI engineer. GitHub: [@Syf-Almjd](https://github.com/Syf-Almjd). [Sponsor on GitHub](https://github.com/sponsors/Syf-Almjd).
