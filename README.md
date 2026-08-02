# ✍️ Lightweight Web Markdown Editor (`md-editor`)

<p align="center">
  <a href="https://github.com/zyekhabdul/md-editor/actions/workflows/ci.yml">
    <img src="https://github.com/zyekhabdul/md-editor/actions/workflows/ci.yml/badge.svg" alt="CI Build Status">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT">
  </a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript">
    <img src="https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E.svg?logo=javascript&logoColor=black" alt="JavaScript ES6+">
  </a>
  <a href="https://zyekh.com/tools/markdown.html">
    <img src="https://img.shields.io/badge/Live-Demo-brightgreen.svg" alt="Live Demo">
  </a>
</p>

Fast, zero-dependency browser-based Markdown editor with real-time side-by-side preview, syntax highlighting, and technical documentation templates.

---

## 🏗️ Markdown Parsing & Rendering Pipeline

```mermaid
graph TD
    A["Raw User Markdown Input"] --> B["Live Keypress Listener & Debounce Buffer"]
    
    B --> C["GitHub Flavored Markdown (GFM) Lexer"]
    C --> D["AST Token Generator & HTML Sanitizer"]
    
    D --> E["Side-by-Side Live Preview Pane"]
    D --> F["Code Block Syntax Highlighting Engine"]
    
    E --> G["One-Click HTML / MD Exporter"]
    F --> G
```

---

## 💻 Features

- ⚡ **Real-Time Live Preview**: Instantly renders GitHub Flavored Markdown (GFM) as you type.
- 🎨 **Syntax Highlighting**: Pre-configured code block formatting for 20+ programming languages.
- 🔒 **Client-Side & Offline First**: Zero server round-trips; your document text remains entirely in local browser storage.
- 📄 **HTML & Markdown Export**: One-click download of processed HTML or formatted `.md` files.

---

## 📜 License

MIT License © 2026 Zyekh Abdul Qadir Jailani.
