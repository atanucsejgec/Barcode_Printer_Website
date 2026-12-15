<p align="center">
  <img src="docs/hero.svg" alt="A browser tool for retail barcode labels: fill in the store name, product, MRP and barcode data and both 38 by 38 mm stamps update live; switch between CODE128 and EAN-13; press Print and the TSC TE244 thermal printer feeds the 79 mm roll with two labels per row and a 3 mm gap" width="100%">
</p>

<div align="center">

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![JsBarcode](https://img.shields.io/badge/JsBarcode-3.11-111111?style=for-the-badge)](https://github.com/lindell/JsBarcode)
[![Printer](https://img.shields.io/badge/Printer-TSC%20TE244-2563EB?style=for-the-badge)](https://www.tscprinters.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**Barcode Printer: a one-page browser tool that prints retail price labels — store name, product, net weight, MRP and a CODE128 / EAN-13 barcode — two 38×38 mm stamps to a row on a TSC TE244 thermal printer**

<a href="https://atanu.tech/Barcode_Printer_Website/"><img src="docs/website.svg" alt="Visit the Barcode Printer website" width="266"></a>

[🌐 Visit Website](https://atanu.tech/Barcode_Printer_Website/) • [🐛 Report Bug](https://github.com/atanucsejgec/Barcode_Printer_Website/issues/new) • [💡 Request Feature](https://github.com/atanucsejgec/Barcode_Printer_Website/issues/new)

</div>

---

## ✨ Features

### 🏷️ A full retail label

<p align="center"><img src="docs/anatomy.svg" alt="One 38 by 38 mm label holds the store name, product details, a barcode (CODE128 or EAN-13), the human-readable number, the net weight and the MRP including taxes. CODE128 encodes any text; EAN-13 is a 13-digit retail GTIN" width="100%"></p>

### 🖨️ Two labels per row, tuned for the TSC TE244

<p align="center"><img src="docs/media.svg" alt="The 79 mm die-cut roll is two 38 mm labels with a fixed 3 mm gap. Set the stock to Barcode79x41 (79 by 38 mm, die-cut), keep the height at 38 not 41, tune darkness until bars are black, print at 50.80 mm per second, and calibrate after a new roll" width="100%"></p>

### 🧰 What it does

- **Live preview** of both 38×38 mm stamps as you type
- Fields: **store name, product, net weight, MRP, batch no., packed date, best before**
- **Four barcode formats**: EAN-13, UPC-A, CODE128, CODE39 — with an automatic fallback to CODE128 (and a warning) if the data doesn't fit the chosen format
- **Any number of copies**, laid out 2-up to fill the roll
- Tuned page geometry for the **TSC TE244 at 203 DPI** on a **79 mm × 38 mm** die-cut roll
- 100% in the browser, no backend, printed straight from Chrome's print dialog

---

## 📲 Setup

Open the [website](https://atanu.tech/Barcode_Printer_Website/) in Chrome — nothing to install for the generator itself. To print, you need a **TSC TE244** (or compatible thermal label printer) and its driver.

To run your own copy:

```bash
git clone https://github.com/atanucsejgec/Barcode_Printer_Website.git
cd Barcode_Printer_Website
```

Then open `index.html` in Chrome (double-click it, or `xdg-open index.html`).

### 1. Install the TSC TE244 driver

1. Download the driver from tscprinters.com → Support → Downloads → **TE244**.
2. Install it and plug the printer in via USB.
3. Check it appears under **Settings → Printers & scanners** as `TSC TE244`.

### 2. Configure Printing Preferences (one time)

Open **Settings → Printers & scanners → TSC TE244 → Printing preferences**.
There are 5 tabs — set each one as follows.

#### 📄 Page Setup tab
| Field | Value |
|---|---|
| Stock → Name | **Barcode79x41 (79.0 mm × 38.0 mm)** |
| Orientation | **Portrait** |

If the stock doesn't exist yet, click **New…** and use the values from the "Edit Stock" section below.

##### Edit Stock (click New or Edit under Stock)
| Field | Value |
|---|---|
| Name | `Barcode79x41` |
| Type | **Die-Cut Labels** |
| Width | **79.0 mm** |
| Height | **38.0 mm** &nbsp;⚠️ *label only, NOT 41* |
| Exposed Liner — Left | **1.3 mm** |
| Exposed Liner — Right | **1.3 mm** |

#### 🎨 Graphics tab
| Field | Value |
|---|---|
| Resolution | **8.0 dpmm × 8.0 dpmm** (= 203 DPI, only option on TE244) |
| Dithering | **None** ⚠️ *not Halftone or Error Diffusion — hard edges scan best* |
| Color Control | **Monochrome** |

#### 📦 Stock tab (Media Settings)
| Field | Value |
|---|---|
| Method | **Direct Thermal** ⚠️ *set to Thermal Transfer ONLY if you have a ribbon installed* |
| Type | **Labels With Gaps** |
| Gap Height | **3.0 mm** |
| Gap Offset | **0.0 mm** |
| Post-Print Action | **None** (or **Tear-Off** if you want auto-advance to tear line) |
| Feed Offset | **0.0 mm** (adjust ±0.5mm only if consistently printing high/low) |
| Position Adjustments → Use Current Printer Settings | ✔ checked |

#### ⚙️ Options tab
| Field | Value |
|---|---|
| Print Speed | **50.80 mm/sec** (= 2 ips — slowest, sharpest) |
| Darkness | **10–12** ⚠️ *NOT 15 — max darkness causes bar bleed & scan failures* |
| Direct to Buffer | Automatic |
| Stored Graphics | Automatic |
| Disable printer immediate commands | ☐ unchecked |
| Enable grayscale image printing | ☐ **unchecked** ⚠️ *turns barcodes into fuzzy grey, do not enable* |

Click **Apply** → **OK**.

---

### 3. Calibrate the roll (after loading a new roll)

The printer needs to learn where the gaps between labels are.

1. Load the roll and close the printer lid.
2. Power the printer **OFF**.
3. Hold down the **FEED** button.
4. While holding FEED, power the printer **ON**.
5. Release FEED after it feeds out **2–3 labels** and stops.

Status LED should be solid green. If it blinks red, re-open the printer, re-seat the roll straight, and repeat.

Before every print job, tap **FEED** once to park the roll at the start of a fresh label.

---

---

## 🚀 How to Use

1. Open the [website](https://atanu.tech/Barcode_Printer_Website/) (or `index.html`) in Chrome
2. Fill in the store name, product, net weight, MRP, batch and date
3. Pick the **barcode format** and type the **barcode data** (the preview warns if it doesn't fit)
4. Set the number of **copies**
5. Press **Print** and use the Chrome print settings below

### 4. Print from the browser

1. Open `index.html` in **Google Chrome** (Edge also works).
2. Fill in the form (see section 6 below for what each field means).
   - **Copies = number of rows.** Each row prints 2 stamps. So `Copies = 3` → 6 stamps.
3. Click **🖨️ Print Labels**.

#### Chrome print dialog — critical settings
| Setting | Value |
|---|---|
| Destination | **TSC TE244** |
| Paper size | **Barcode79x41** (the stock you created in step 2) |
| Copies | **1** ⚠️ *do NOT change this — copies are built into the document* |
| Margins | **None** |
| Scale | **Default (100)** — NOT "Fit to page" |
| Background graphics | **ON** (under "More settings") |
| Headers and footers | **OFF** |

Click **Print**.

---

### 5. Increasing Print Quality

Try these in order, cheapest first.

#### A. Clean the printhead (biggest gain)
Power off → open lid → wipe the thin black bar across the top with a **cotton swab dipped in 99% isopropyl alcohol**. Let it dry 30 seconds before closing. Do this every 1–2 rolls, or immediately if you see vertical white streaks.

#### B. Tune Darkness on the Options tab
- Start at **10**. Print one label.
- If bars look grey / text looks thin → raise by 1 and re-print.
- If bars start merging into each other or text edges look burnt / fat → lower by 1.
- Sweet spot on most rolls: **10–12**. Never leave it at 15 unless the paper is unusually thick.

#### C. Keep Speed at 50.80 mm/sec (2 ips)
Faster speeds = less time for the printhead to fully darken each dot. Only raise speed if you're printing hundreds of labels and quality is already perfect.

#### D. Match Method to your media
- If labels turn black when you scratch them hard with a fingernail → **Direct Thermal** media → set Method to Direct Thermal.
- If the labels came with a wax/resin ribbon cartridge → **Thermal Transfer** → install the ribbon and set Method to Thermal Transfer.
- Wrong Method = blank or extremely faint output.

#### E. Use good thermal paper
Cheap rolls fade to grey, print unevenly, and darken over time on the shelf. Look for **top-coated direct thermal** stock. Store rolls cool, dark, and sealed — heat & sunlight pre-darken the paper before you even print.

#### F. Increase barcode bar width in the HTML
In `index.html`, find the `barcodeOptions` object inside `generateLabels()`:
```js
const barcodeOptions = {
    format,
    width: (format === "EAN13" || format === "UPC") ? 1.15 : 1.35,  // ← module width in px
    height: 32,        // ← try 40 for taller bars
    displayValue: false,
    margin: 0
};
```
Raising `width` makes each bar thicker and easier to scan, but at some point the barcode overflows the 32mm SVG box. If you push it up, also reduce `.barcode-svg { width: 32mm; }` in the CSS to `28mm` so it still fits.

#### G. Keep text bold and at least 6pt
At 203 DPI the printhead can't resolve thin fonts under 6pt. Bold weights (700+) always print cleaner than regular weights at small sizes.

---

---

## ❓ FAQ & Troubleshooting

### Troubleshooting

#### Half-print / labels come out shifted
- Forgot calibration → redo step 3.
- Stock Height is set to 41 instead of 38 → fix in Edit Stock.
- Chrome Scale is "Fit to page" → change to Default (100).
- Chrome Copies > 1 → set to 1, use the app's Copies field instead.

#### A blank label prints between good ones
- Chrome Copies > 1 while the app already has copies. Set Chrome Copies to 1.
- Post-Print Action is set to something other than None/Tear-Off.

#### Print is blank or extremely faint
- **Method mismatch** — Direct Thermal media with Thermal Transfer mode selected (or vice versa). See section 5D.
- Printhead needs cleaning (section 5A).
- Ribbon exhausted (if using Thermal Transfer).

#### Vertical white streaks / lines through the barcode
- Printhead has debris on it → clean it (section 5A).
- If streaks persist after cleaning, the printhead has a dead pixel — needs replacement.

#### Bars are grey, not black
- Raise **Darkness** (10 → 12).
- Cheap or old thermal paper. Swap the roll.

#### Bars are merged / text looks fat and burnt
- Lower **Darkness** (15 → 11).
- Lower Speed if darkness alone can't fix it.

#### Barcode is at the very edge of the right stamp
The 3mm horizontal gap between stamps on each row is physical (roll can't change it). In `index.html` you can push barcodes further from that edge:
- `.label-left  { padding-right: 3mm; }` → increase to `4mm`
- `.label-right { padding-left:  3mm; }` → increase to `4mm`
- `.barcode-svg { width: 32mm; }` → decrease to `30mm`

#### Printer keeps beeping / red LED
- Roll loaded crooked or empty.
- Re-calibrate (step 3).

---

---

## 🏷️ Label fields & barcode formats

The generator produces a retail-grade label with all fields required for packaged consumer goods sold in India (and compatible with most global retail formats). Every field is optional in the sense that empty ones just print blank — but for a compliant label you should fill all of them.

### Label fields

| Field | What it is | Example |
|---|---|---|
| **Store Name** | Your brand or shop name. Prints bold at the top. | `MY STORE` |
| **Product Name** | Full product description. Up to 2 lines. | `Premium Basmati Rice` |
| **Net Weight / Qty** | Net contents in g / kg / ml / L / pcs. Legally required for packaged goods. | `100 g`, `1 kg`, `500 ml`, `12 pcs` |
| **MRP** | Maximum Retail Price, inclusive of all taxes. The `₹` symbol is safe on the TE244. | `₹199.00` |
| **Batch / Lot No.** | Traceability code so a batch can be recalled if needed. Keep it short (6–8 chars). | `B2607A` |
| **Packed / Mfg Date** | Month/year of packing or manufacture. | `07/2026` |
| **Best Before / Use By** | Shelf life expressed as an absolute date OR a duration from packing. | `07/2027` or `6 months from packing` |
| **Barcode Format** | See table below. Pick the standard your point-of-sale expects. | `CODE128` |
| **Barcode Data** | The number or text encoded in the bars. | `1234567890` |

### Barcode format guide

| Format | Use it when | Data rules |
|---|---|---|
| **EAN-13** | You sell products with a globally-registered GTIN and expect them to be scanned at any retail POS worldwide. **The retail standard outside North America.** | Exactly **12 digits** (app auto-computes the 13th checksum) or **13 digits** (uses as-is). Non-digits are stripped. |
| **UPC-A** | Same as EAN-13 but you're selling into US / Canadian retail. | **11 digits** (checksum auto-added) or **12 digits**. |
| **CODE128** | In-store SKU, internal inventory tag, or any alphanumeric code. Very compact, very reliable, no registration needed. **Default choice for shop-generated tags.** | Any ASCII text. |
| **CODE39** | You need to interoperate with older warehouse / industrial scanners that don't understand CODE128. | Uppercase letters, digits, and `- . $ / + % SPACE`. Lowercase is auto-uppercased. |

If you pick EAN-13 or UPC-A and the data isn't the right length, the app **automatically falls back to CODE128** and shows a warning below the format picker so nothing prints wrong.

### GTIN / EAN registration
Real EAN-13 numbers must be issued by GS1 (gs1india.org in India, gs1us.org in the US, etc.) — you can't invent them. If you make up an EAN-13, it will still scan, but it may collide with someone else's product at a POS. For in-store use with your own scanner, **use CODE128** and don't worry about registration.

---

## 🏗️ Tech Stack

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=html,css,js&theme=dark)](https://skillicons.dev)

</div>

| Part | What |
|---|---|
| HTML + CSS | The form and the print layout (`@media print`) |
| Vanilla JavaScript | Live preview, copies, format validation |
| [JsBarcode](https://github.com/lindell/JsBarcode) 3.11 | Renders the barcodes (CODE128, EAN-13, UPC-A, CODE39) |
| TSC TE244 (203 DPI) | The thermal printer, 79 mm × 38 mm die-cut roll |

---

## 📁 Project Structure

```text
Barcode_Printer_Website/
├── index.html    # the label generator + print layout (open in Chrome)
├── README.md     # this file
└── docs/         # README pictures (animated SVG)
```

---

## 🖥️ Hardware summary

- Printer: **TSC TE244** (203 DPI / 8 dpmm, direct thermal capable, also supports thermal transfer with ribbon)
- Media: 79mm-wide die-cut roll, 38×38mm labels, 3mm horizontal gap, 3mm vertical gap

---

## 👨‍💻 Developer

<div align="center">

**Atanu Biswas**

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/atanucsejgec)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/atanu-biswas-58aa0b28b/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/atanubiswas7450/)

</div>

---

## 👥 Contributors

<div align="center">

[![Contributors](https://contrib.rocks/image?repo=atanucsejgec/Barcode_Printer_Website)](https://github.com/atanucsejgec/Barcode_Printer_Website/graphs/contributors)

</div>

---

## 📄 License

Released under the [MIT License](LICENSE).

---

## 🙏 Acknowledgements

* [JsBarcode](https://github.com/lindell/JsBarcode), for the barcode rendering
* [TSC Printers](https://www.tscprinters.com/), for the TE244 and its driver

---

<div align="center">

⭐ If this tool helps you print labels, please star the repository! ⭐

[🌐 Visit Website](https://atanu.tech/Barcode_Printer_Website/) • [🐛 Report Bug](https://github.com/atanucsejgec/Barcode_Printer_Website/issues/new)

</div>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563EB,100:111111&height=120&section=footer&animation=fadeIn" width="100%"/>
</p>
