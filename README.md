# Client-Side Image, PDF & QR Tools — Reference Guide

A curated technical reference guide and quick-launch directory for **[PandaToolDesk](https://pandatooldesk.com)** — **44 free browser-based utilities (67 interactive tool pages)** for images, PDFs, and QR codes that run **100% locally in your browser** using HTML5 Canvas, binary JFIF/pHYs header writers, `pdf-lib`, `PDF.js`, `Tesseract.js`, `Cropper.js`, and `heic2any`.

Unlike cloud file converters, **zero file bytes are uploaded to any server** — you can verify this in 30 seconds by opening DevTools → Network tab while processing any file.

## Why Client-Side Processing Matters
Read the full technical breakdown: **[Client-Side vs. Cloud PDF & Image Tools: Privacy Comparison](https://pandatooldesk.com/blog/client-side-vs-cloud-file-tools/)**

- **Zero uploads:** Sensitive documents (bank statements, tax forms, IDs, signed contracts, passport photos) stay strictly in local browser memory.
- **No sign-ups, no watermarks, no daily task caps.**
- **Fast static delivery** via Cloudflare Pages with on-demand lazy-loaded JS/WASM libraries.

---

## Quick Reference: Target-KB Photo & Signature Compression
Auto-fit strict exam, visa, and job portal limits without blurry faces using our binary-search local quality solver:

| Target Limit | Common Use Case | Direct Browser Tool |
|---|---|---|
| **Under 20 KB** | Scanned signatures & small thumbnails | [Compress Image to 20 KB](https://pandatooldesk.com/compress-image-to-20kb/) · [Resize Signature 6×2 cm (<20 KB)](https://pandatooldesk.com/resize-signature-20kb/) |
| **Under 50 KB** | Government & exam portal headshots | [Compress Image to 50 KB](https://pandatooldesk.com/compress-image-to-50kb/) · [Resize 3.5×4.5 cm (300 DPI)](https://pandatooldesk.com/resize-image-3-5x4-5-cm/) |
| **Under 100 KB** | Passport/ID scans & strict web forms | [Compress Image to 100 KB](https://pandatooldesk.com/compress-image-to-100kb/) |
| **Under 200 KB** | High-clarity portraits & full-page scans | [Compress Image to 200 KB](https://pandatooldesk.com/compress-image-to-200kb/) |

---

## Quick Reference: Target-KB PDF Compression (Adaptive DPI + Grayscale Solver)
Full guide: **[How to Reduce PDF Size Under 200 KB, 500 KB or 1 MB](https://pandatooldesk.com/blog/reduce-pdf-size-under-200kb-500kb-1mb/)**

| Portal Limit | Best For | Direct Browser Tool |
|---|---|---|
| **Under 100 KB** | 1–2 page certificates & KYC letters | [Compress PDF to 100 KB](https://pandatooldesk.com/compress-pdf-to-100kb/) |
| **Under 200 KB** | 1–4 page resumes, transcripts & tax PDFs | [Compress PDF to 200 KB](https://pandatooldesk.com/compress-pdf-to-200kb/) |
| **Under 500 KB** | 3–10 page visa packets & bank statements | [Compress PDF to 500 KB](https://pandatooldesk.com/compress-pdf-to-500kb/) |
| **Under 1 MB** | 5–20 page scanned contracts & reports | [Compress PDF to 1 MB](https://pandatooldesk.com/compress-pdf-to-1mb/) |

---

## Quick Reference: 300 DPI & Physical Units (`cm` / `mm` / `in` → Pixels)
Full chart & binary JFIF / PNG `pHYs` guide: **[Change Image to 300 DPI or Resize in cm & mm](https://pandatooldesk.com/blog/change-image-dpi-to-300-and-resize-cm-mm/)**

| Standard Size | Exact Pixels at 300 DPI | Direct Browser Tool |
|---|---|---|
| **3.5 × 4.5 cm** (`35 × 45 mm` UK / EU / Schengen / Exam) | `413 × 531 px` | [35×45 mm Passport Maker](https://pandatooldesk.com/passport-photo-35x45-mm/) · [Resize 3.5×4.5 cm](https://pandatooldesk.com/resize-image-3-5x4-5-cm/) |
| **2 × 2 inches** (`51 × 51 mm` US / India Passport) | `600 × 600 px` | [US 2×2 Passport Photo Maker](https://pandatooldesk.com/passport-photo-us-2x2/) |
| **6 × 2 cm** (Standard Exam Signature Box) | `709 × 236 px` | [Resize Signature to 20 KB](https://pandatooldesk.com/resize-signature-20kb/) |
| **Lossless 72 → 300 DPI Header Patch** | Original px untouched | [Convert Image to 300 DPI](https://pandatooldesk.com/convert-image-to-300-dpi/) · [Change Image DPI](https://pandatooldesk.com/change-image-dpi/) |

Full 50+ country biometric dimensions: **[Passport Photo Sizes by Country Chart](https://pandatooldesk.com/blog/passport-photo-sizes-by-country/)**

---

## Complete Client-Side Tools Directory (44 Core Tools)

### PDF Tools (17 Tools — 100% Local)
- [Compress PDF](https://pandatooldesk.com/compress-pdf/) (Light / Balanced / Strong + Automatic Target-KB & Grayscale solver) · [PDF to Black & White (Grayscale)](https://pandatooldesk.com/pdf-to-grayscale/)
- [Crop PDF](https://pandatooldesk.com/crop-pdf/) (Lossless vector CropBox + one-click Auto-trim white margins) · [Extract Images from PDF](https://pandatooldesk.com/extract-images-from-pdf/) (Native resolution + ZIP)
- [Flatten PDF](https://pandatooldesk.com/flatten-pdf/) (Lock fillable form fields & annotations) · [HEIC to PDF](https://pandatooldesk.com/heic-to-pdf/)
- [Merge PDF](https://pandatooldesk.com/merge-pdf/) · [Split PDF](https://pandatooldesk.com/split-pdf/) · [Rotate PDF](https://pandatooldesk.com/rotate-pdf/) · [Delete PDF Pages](https://pandatooldesk.com/delete-pdf-pages/) · [Reorder PDF Pages](https://pandatooldesk.com/reorder-pdf-pages/)
- [PDF to JPG](https://pandatooldesk.com/pdf-to-jpg/) · [PDF to PNG](https://pandatooldesk.com/pdf-to-png/) · [JPG to PDF](https://pandatooldesk.com/jpg-to-pdf/) · [PNG to PDF](https://pandatooldesk.com/png-to-pdf/)
- [Sign PDF](https://pandatooldesk.com/sign-pdf/) · [Protect PDF](https://pandatooldesk.com/protect-pdf/) · [Watermark PDF](https://pandatooldesk.com/watermark-pdf/) · [Add Page Numbers](https://pandatooldesk.com/add-page-numbers/) · [PDF to Text](https://pandatooldesk.com/pdf-to-text/)

### Image Tools (21 Tools — 100% Local)
- [Image Compressor](https://pandatooldesk.com/compress-image/) · [Image Resizer](https://pandatooldesk.com/resize-image/) · [Resize Image in cm & mm](https://pandatooldesk.com/resize-image-cm-mm/) · [Change Image DPI](https://pandatooldesk.com/change-image-dpi/)
- [Crop Image](https://pandatooldesk.com/crop-image/) · [Circle Crop Image](https://pandatooldesk.com/circle-crop-image/) (Transparent PNG avatar + border ring) · [Merge Images](https://pandatooldesk.com/merge-images/) (Side-by-side / Vertical) · [Rotate & Flip](https://pandatooldesk.com/rotate-image/)
- [HEIC to JPG](https://pandatooldesk.com/heic-to-jpg/) · [HEIC to PNG](https://pandatooldesk.com/heic-to-png/) · [AVIF to JPG](https://pandatooldesk.com/avif-to-jpg/) · [AVIF to PNG](https://pandatooldesk.com/avif-to-png/) · [SVG to PNG](https://pandatooldesk.com/svg-to-png/) · [WebP to JPG](https://pandatooldesk.com/webp-to-jpg/) · [WebP to PNG](https://pandatooldesk.com/webp-to-png/) · [JPG to WebP](https://pandatooldesk.com/jpg-to-webp/)
- [Remove EXIF / GPS Data](https://pandatooldesk.com/remove-exif-data/) · [Image to Text (15-Language OCR)](https://pandatooldesk.com/image-to-text/) · [Blur / Redact Image](https://pandatooldesk.com/blur-image/) · [Watermark Image](https://pandatooldesk.com/watermark-image/) · [Color Picker](https://pandatooldesk.com/color-picker/) · [Passport Photo Maker](https://pandatooldesk.com/passport-photo/)

### QR, Signature & Developer Utilities (6 Tools — 100% Local)
- [Transparent Signature Maker](https://pandatooldesk.com/signature-maker/) (Draw or paper photo background removal + `<20 KB` JPG)
- [QR Code Generator](https://pandatooldesk.com/qr-code-generator/) · [Wi-Fi QR Code Generator](https://pandatooldesk.com/wifi-qr-code-generator/) · [WhatsApp QR Code Generator](https://pandatooldesk.com/whatsapp-qr-code-generator/) · [QR Code Scanner](https://pandatooldesk.com/qr-code-scanner/)
- [Favicon Generator](https://pandatooldesk.com/favicon-generator/) · [Image to Base64](https://pandatooldesk.com/image-to-base64/) · [Screenshot to PDF](https://pandatooldesk.com/screenshot-to-pdf/)

---

## Featured Technical & Practical Guides (39 Guides Total)
- [How to Crop PDF Pages & Auto-Trim White Margins](https://pandatooldesk.com/blog/how-to-crop-pdf-pages-and-trim-white-margins/)
- [How to Extract Images from a PDF at Full Quality](https://pandatooldesk.com/blog/how-to-extract-images-from-pdf-without-losing-quality/)
- [How to Add Page Numbers to a PDF Online Free](https://pandatooldesk.com/blog/how-to-add-page-numbers-to-pdf-online/)
- [Fix Filled PDF Forms Showing Up Blank When Sent](https://pandatooldesk.com/blog/fix-filled-pdf-form-showing-blank-when-sent/)
- [Open iPhone HEIC Photos on Windows 11 Free Without Paying](https://pandatooldesk.com/blog/open-heic-on-windows-11-free-without-paying/)
- [How to Combine Front & Back of an ID Card on One Page](https://pandatooldesk.com/blog/combine-front-and-back-of-id-card-one-page/)

## Links
- Website: https://pandatooldesk.com
- All 39 Guides & Tutorials: https://pandatooldesk.com/blog/
- AI / LLM Documentation: https://pandatooldesk.com/llms.txt
