# DiffLocal — 100% Offline Word (.docx) ↔ PDF Contract Diff in One HTML File
> **Live on Product Hunt (Dec 14, 2026):** Feedback welcome on [Product Hunt](https://www.producthunt.com/products/difflocal?launch=difflocal) — launch week code `PHLAUNCH` takes $10 off Pro ($29 one-time, first 50 makers through Dec 31).

![DiffLocal Pro 6-Second Offline Demo](https://raw.githubusercontent.com/mscsupport2026-lab/difflocal-demo/main/assets/demo_difflocal_en.gif)

> **▶ Try Free Offline (0 Bytes Sent):** [1-Click Live Web Demo](https://mscsupport2026-lab.github.io/difflocal-demo/) · [Download Free Lite ($0) or Pro (Early-Bird $19 (51% off $39, first 20) + Free Lite ($0)) on Gumroad](https://mscassist.gumroad.com/l/difflocal-pro?code=PHLAUNCH)

**Compare confidential NDAs, MSAs, SOWs, and client redlines directly in your browser — with zero cloud uploads, zero installs, and zero monthly subscriptions.**

- 🚀 **[Try the Free 1-Click Live Demo (No Signup · First 40 Paragraphs)](https://mscsupport2026-lab.github.io/difflocal-demo/)**
- 🆓 **[Grab Free Offline Lite HTML ($0+ on Gumroad — enter `0` for free)](https://mscassist.gumroad.com/l/difflocal-lite)**
- 🎉 **[Get DiffLocal Pro — $29 Launch Offer ($10 Off $39 w/ code `PHLAUNCH` through Dec 31)](https://mscassist.gumroad.com/l/difflocal-pro?code=PHLAUNCH)**

![DiffLocal 0 Network Requests Proven Locally in Chrome DevTools](assets/zero-network-proof.png)

---

## Verify Zero Cloud Uploads Yourself in 5 Seconds

Don't trust a "100% client-side" marketing badge. Every edition of DiffLocal is a **3.1 MB self-contained single HTML file** (`548`-line zero-dependency pure-JS diff/PKZIP core + inline Mozilla PDF.js Apache-2.0) enforced by:

```html
<meta http-equiv="Content-Security-Policy"
  content="default-src 'none'; script-src 'unsafe-inline' blob:; worker-src blob:; style-src 'unsafe-inline'; img-src data:; connect-src 'none'; base-uri 'none'; form-action 'none';">
```

1. Open the **[Live Demo](https://mscsupport2026-lab.github.io/difflocal-demo/)** (or open the downloaded Lite/Pro `.html` file from `file://` in Airplane Mode).
2. Open **DevTools → Network → Clear**.
3. Click **"Try 1-Click Sample Contract"** (or drop your own `.docx` / `.pdf` files).
4. Verify **0 outbound requests & 0 bytes sent** — zero analytics, zero cookie banners, zero remote fonts.

---

## Why We Built This

When a client returns a redlined PDF against your original Word (`.docx`) draft, freelancers and small teams usually face two bad options:

1. Drop a confidential NDA or MSA into a free online diff website (third-party server risk).
2. Pay for **Adobe Acrobat Pro** (`$239.88–$359.88/yr`, since Acrobat Standard excludes Compare Files — plus up to a **50% early cancellation fee** on annual plans) or **Draftable Desktop** (`$129–$261/yr`, Windows only).

*(Comparing full PDF suites vs. diff-only? Try our verified Dec 2026 **[PDF & Contract Comparison 3-Year Cost Watch](https://mscsupport2026-lab.github.io/pdf-compare-cost-watch/)**.)*

---

## Engineering Highlights

- **Pure-JS `.docx` parser (no JSZip):** Reads ZIP End of Central Directory (`0x06054b50`) to handle Google Docs / Word Data Descriptors (`compressedSize = 0` in Local File Headers) and inflates `word/document.xml` via native `DecompressionStream("deflate-raw")`.
- **Word Track Changes ghost-text removal:** Strips `<w:del>...</w:del>` blocks before single-pass `<w:t>` / `<w:tab/>` / `<w:br/>` extraction so deleted old prices never reappear as false changes.
- **Smart Word ↔ PDF normalization:** Reconstructs spaces from PDF text-run x/y coordinates and normalizes curly quotes, em-dashes, non-breaking spaces, and `fi`/`fl` PDF ligatures.
- **Two-stage LCS diff:** Aligns paragraphs first, then highlights inline word & currency token edits (`$5,000 Net 15` → `$4,500 Net 45`, IP shifts, hidden non-competes).

---

## Free Demo & Lite ($0+) vs. Full Offline Pro ($39 · $29 w/ `PHLAUNCH`)

| Feature | Free Demo / Offline Lite ($0+) | DiffLocal Pro ($39 One-Time · $29 `PHLAUNCH`) |
| :--- | :---: | :---: |
| 100% Browser-Local / Zero Cloud Uploads (`connect-src 'none'`) | Yes | Yes |
| Compare Word (`.docx`) ↔ PDF ↔ Plain Text (Mixed Formats) | Yes | Yes |
| `<w:del>` Deletion Stripping & Word↔PDF Normalization | Yes | Yes |
| 1-Click Sample Consulting Agreement (5 Hidden Edits) | Yes | Yes |
| Document Length Limit | First 40 paragraphs | **Unlimited** |
| **Printable Audit HTML Report** (Share / Print to PDF) | — | **Yes** |
| **Excel / Google Sheets Review Checklist CSV Export** | — | **Yes** |
| Standalone Offline `.html` File (Win / Mac / Linux · Free v1.x Updates) | Lite HTML ($0+) | **Pro HTML + 14-Day Bug-Fix or Refund Guarantee** |

---

## Honest Limitations & Disclaimer

- **Text-layer PDFs only:** Scanned image-only PDFs (without OCR text) are intentionally out of scope — DiffLocal detects missing text layers and warns you explicitly instead of showing a fake "0 changes" result.
- **Not a full PDF editor:** Built strictly for contract/document comparison (legacy binary `.doc`, headers/footers, and margin comments are currently out of scope).
- Uses Mozilla PDF.js (Apache-2.0) bundled locally. Strictly a text comparison utility — does not provide legal advice.

---

## More Zero-Network Tools by MG Ventures (14 Free-to-Try Tools)

- 📊 **[PDF & Contract Comparison 3-Year Cost Watch (Adobe Pro 50% Cancel Fee / Draftable / Foxit / Nitro)](https://mscsupport2026-lab.github.io/pdf-compare-cost-watch/)**
- ✍️ **[E-Signature 4-Vendor 3-Year Cost & Envelope Trap Watch (DocuSign / Dropbox Sign / PandaDoc / SignWell)](https://mscsupport2026-lab.github.io/esign-cost-watch/)**
- 🛠️ **[MG Ventures Offline Local Tools Hub (All 14 Free-to-Try Tools)](https://mscsupport2026-lab.github.io/?lang=en)**
