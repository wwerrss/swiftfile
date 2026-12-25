# SwiftFile

**Private, Zero-Upload Image, PDF, Word (`.docx`) & Document Security Tools Powered by Rust WebAssembly**

**Live App:** https://swiftfile-tools.pages.dev/

![SwiftFile — Local Rust WebAssembly File Tools](docs/swiftfile-home.png)

> **Privacy by architecture, not promises.** Every file is processed locally inside your browser using compiled **Rust WebAssembly** inside dedicated Web Workers — **12 local tools, 0 bytes uploaded to processing servers, offline-ready, and free forever.**

---

## All 12 Local Tools

| Category | Tool | What It Does | Direct Link |
| :--- | :--- | :--- | :--- |
| **Image Studio** | **Compress Images** | Shrink PNG, JPG, and WebP locally with batch queues & Target KB mode | [Open Tool](https://swiftfile-tools.pages.dev/compress-image/) |
| **Image Studio** | **Convert & Resize** | Bulk convert WebP, PNG, JPG, GIF, BMP & ICO with resize presets | [Open Tool](https://swiftfile-tools.pages.dev/convert-image/) |
| **Image Studio** | **AI Background Remover** | Client-side subject cutout using local AI segmentation (`RMBG-1.4`) | [Open Tool](https://swiftfile-tools.pages.dev/remove-background/) |
| **PDF & Word** | **PDF to Word (`.docx`)** | Convert text-based PDFs into editable Word documents locally | [Open Tool](https://swiftfile-tools.pages.dev/pdf-to-word/) |
| **PDF & Word** | **Merge PDF** | Combine and reorder multiple PDF documents in custom sequence | [Open Tool](https://swiftfile-tools.pages.dev/merge-pdf/) |
| **PDF & Word** | **Split & Rotate PDF** | Extract selected pages/ranges and adjust orientation | [Open Tool](https://swiftfile-tools.pages.dev/split-pdf/) |
| **PDF & Word** | **Compress PDF** | Reduce PDF size with Safe Lossless, Balanced, and compact presets | [Open Tool](https://swiftfile-tools.pages.dev/compress-pdf/) |
| **PDF & Word** | **Images to PDF** | Pack photos into ordered A4, US Letter, or Fit-Image PDFs | [Open Tool](https://swiftfile-tools.pages.dev/images-to-pdf/) |
| **Privacy & Security** | **Protect & Unlock PDF** | Lock or unlock PDF files locally with AES-256 encryption | [Open Tool](https://swiftfile-tools.pages.dev/protect-pdf/) |
| **Privacy & Security** | **Remove Photo Location (EXIF)** | Scrub GPS coordinates and camera metadata before sharing | [Open Tool](https://swiftfile-tools.pages.dev/strip-exif-metadata/) |
| **Privacy & Security** | **Censor & Watermark ID** | Permanently black out sensitive regions and apply protective watermarks | [Open Tool](https://swiftfile-tools.pages.dev/redact-id-watermark/) |
| **Utilities** | **Offline QR Studio** | Generate clean, static, tracking-free QR codes offline | [Open Tool](https://swiftfile-tools.pages.dev/qr-generator/) |

---

## Technical Architecture

- **Pure-Rust WebAssembly Engine:** Core image quantization, PDF assembly/compression, Word `.docx` packaging, EXIF scrubbing, and QR generation written in Rust and compiled to WebAssembly (`wasm-bindgen` / `wasm-pack`) with size-optimized LTO builds.
- **Dedicated Web Workers:** All compute-heavy Rust WASM calls execute off the main UI thread so drag-and-drop batches, before/after previews, and redaction canvases stay responsive.
- **Client-Side AI Background Segmentation:** Lazy-loads `briaai/RMBG-1.4` via Transformers.js inside a separate worker so initial page loads stay fast while background removal still runs 100% on-device.
- **Zero-Bloat Static Edge Hosting:** Editorial multi-page HTML5 / CSS3 / ES Modules frontend deployed globally on **Cloudflare Pages** with manifest/offline support and zero server-side file retention.

---

## Repository Notice

This public repository serves as the product showcase and documentation for **[SwiftFile](https://swiftfile-tools.pages.dev/)**. The Rust WebAssembly crates, worker modules, and build pipeline are maintained in a private studio repository.
