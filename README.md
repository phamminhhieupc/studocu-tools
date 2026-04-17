# Studocu Tools

<p align="center">
  <img src="icons/icon128.png" width="80" alt="Studocu Tools logo">
</p>

<p align="center">
  A Chrome extension that bypasses watermarks, removes blur overlays, and exports clean PDFs from <a href="https://www.studocu.com">Studocu</a> documents.
</p>

<p align="center">
  <a href="https://github.com/phamminhhieupc/studocu-tools/releases/latest">
    <img src="https://img.shields.io/github/v/release/phamminhhieupc/studocu-tools?style=flat-square&color=f97316" alt="Latest Release">
  </a>
  <img src="https://img.shields.io/badge/Manifest-v3-blue?style=flat-square" alt="Manifest v3">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License">
</p>

---

## ✨ Features

| Feature | Description |
|---|---|
| 📄 **Export PDF** | Injects a viewer into the page that clones all document pages, auto-scales them to A4 size, and opens the browser print dialog to save a clean PDF |
| 🧹 **Bypass blur & watermark** | Deletes all Studocu cookies and reloads the page — resets the view limit that causes documents to blur after reading too many pages |
| 🛡️ **Auto content cleaning** | Content script runs on every Studocu page at load time: removes paywall overlays, strips blur filters, replaces blurred image URLs, and watches for React re-injection via MutationObserver |

---

## 📦 Installation

### Option 1 — Download the Release (recommended)

1. Go to [**Releases**](https://github.com/phamminhhieupc/studocu-tools/releases/latest)
2. Download **`studocu-tools-vX.X.zip`**
3. Unzip to a folder
4. Open Chrome → navigate to `chrome://extensions/`
5. Enable **Developer mode** (top-right toggle)
6. Click **Load unpacked** and select the unzipped folder

### Option 2 — Clone the source

```bash
git clone [https://github.com/phamminhhieupc/studocu-tools.git](https://github.com/phamminhhieupc/studocu-tools.git)
