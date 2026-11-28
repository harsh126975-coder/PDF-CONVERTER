# OmniPDF - All-in-One Online PDF Web Platform (Phase 1 Launch)

OmniPDF is a high-performance, modern, and privacy-focused all-in-one PDF utility platform built to achieve feature parity with leading PDF suites (referencing the **Nov 28, 2026 SRS** by @KRISHNA).

---

## 🎨 Brand Identity & Logo
- **Brand Name**: OmniPDF (All-in-One PDF Platform)
- **Vector Logo**: Located at `assets/logo.svg`
- **Rendered Logo Art**: Located at `assets/logo.jpg`
- **Design Philosophy**: Smooth folded document + infinity loop ribbon in deep indigo (`#4F46E5`) to crimson red (`#E11D48`) gradient.

---

## 🚀 Key Highlights & SRS Conformance

1. **Word $\leftrightarrow$ PDF Priority (P1 Core)**:
   - **Word to PDF (`FR-V02`)**: Directly parses `.docx` XML packages (headings, styled paragraphs, data tables with borders, and multi-page flows) and renders standard A4/Letter PDFs.
   - **PDF to Word (`FR-V07`)**: Extracts text coordinates, font weights, and headings via PDF.js to generate editable Microsoft Word documents (`.doc` XML layout).
2. **Bilingual Interface (`FR-5.1`)**:
   - Seamless one-click switching between **English** and **Hindi (हिन्दी)** with persistent storage.
3. **Phase 1 Priority Tools Suite**:
   - **Organize**: Merge (`FR-O01`), Split (`FR-O02`), Remove Pages (`FR-O04`), Extract Pages (`FR-O05`), Rotate (`FR-E01`).
   - **Optimize & Convert**: Word to PDF (`FR-V02`), PDF to Word (`FR-V07`), Compress PDF with size comparison (`FR-P01`), JPG to PDF (`FR-V01`), PDF to JPG (`FR-V06`).
   - **Security & Edit**: Protect (`FR-S01`), Unlock (`FR-S02`), Watermark (`FR-E03`), Page Numbers (`FR-E02`), eSign (`FR-S03`), OCR Scan (`FR-P03`).
4. **Instant File Scrubbing & Privacy (`FR-C07` & `NFR-11`)**:
   - Dedicated **Delete Now** button to permanently wipe all memory buffers and input/output references instantly.
   - Compliant with **India's DPDP Act 2023** and **GDPR**.
5. **Tool Chaining Workflow (`FR-C10`)**:
   - Directly pass processed outputs into subsequent tools (e.g. Word-to-PDF &rarr; Protect or Watermark) without re-uploading.

---

## 💻 How to Run Locally

Since OmniPDF runs client-side inside standard browser sandboxes:

```bash
# Option 1: Python local server
python -m http.server 8000

# Option 2: Node.js
npx serve .
```

Open `http://localhost:8000` (or simply open `index.html` in Chrome, Firefox, Safari, or Edge).
