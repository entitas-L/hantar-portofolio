<div align="center">

# HANTAR

**UI/UX Case Study & Interactive Prototype — Everyday Food Delivery with Built-In Expense Tracking**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Dependencies](https://img.shields.io/badge/Dependencies-0-14532D?style=flat-square)
![WCAG AA](https://img.shields.io/badge/WCAG_AA_Contrast-0_Failures-22C55E?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-0F172A?style=flat-square)

<br>

<img src="assets/hantar-logo-board.png" alt="Hantar Logo Exploration — Three geometric vector concepts and wordmark lockups" width="880">

<br>

[Core Screens](#core-screens) · [Interactive Prototypes](#interactive-prototype-modes) · [Accessibility Audit](#accessibility--design-audit-before--after) · [Design Credits](#design-inspiration--credits)

</div>

---

## Overview

**Hantar** is an end-to-end mobile UI/UX case study for a daily food-delivery application designed around two core user goals: **frictionless browse-first ordering** (no upfront login wall) and **built-in weekly/monthly meal budget tracking** directly in the primary navigation bar.

This showcase site is built in pure **HTML, CSS, and vanilla JavaScript** with zero external frameworks or build dependencies, making it lightweight, fast, and deployable anywhere (Vercel, Netlify, or GitHub Pages).

---

## Core Screens

All 21 mobile screens and 2 overlays were designed in **FigCraft** and exported at `2x` PNG resolution:

| 01. Home (Browse-First) | 05. Order Confirmation | 10. Live Tracking | 13. Expense Summary |
| :---: | :---: | :---: | :---: |
| <img src="assets/hantar-home.png" alt="01. Hantar Home screen" width="190"> | <img src="assets/hantar-checkout.png" alt="05. Hantar Order Confirmation screen" width="190"> | <img src="assets/hantar-tracking.png" alt="10. Hantar Live Tracking screen" width="190"> | <img src="assets/hantar-rekap.png" alt="13. Hantar Weekly Expense Summary screen" width="190"> |

---

## Showcase Highlights

- **Precision Drafting Aesthetic:** `0px` architectural corners, `1px` hairline grid, `+` crosshair registration marks, and an instant **Dark / Light** theme toggle.
- **Hero Orbital Canvas:** 60fps HTML5 2D Canvas rendering concentric dashed dial rings and orbiting screen tiles (respects `prefers-reduced-motion`).
- **Calibrated Ruler Rail (`60px`):** Fixed right-edge vertical ruler displaying live scroll percentage (`000%–100%`), calibrated ticks, and clickable section jumps (`00–05`).
- **Sticky Section Index Bars & Scrollytelling:** Section headers lock beneath the navbar as you read, paired with a sticky phone frame that transitions screens in sync with scroll.
- **Accessible Lightbox Inspector:** Full-resolution screen viewer with keyboard support (`Esc`, `←`, `→`) and focus restoration.

---

## Interactive Prototype Modes

The **`#prototipe`** section provides three ways to experience **Hantar** directly in the browser:

1. **Local Clickable Prototype (11 Screens):** Zero-latency interactive hotspot navigation across the full user journey (*Home → Search → Restaurant Detail → Cart → Voucher → Checkout → Payment Success → Live Tracking → Messages → Expense Summary → Profile*), complete with a `HOTSPOT: ON/OFF` toggle and real Back history.
2. **Live Mini-Demo (State Engine):** A working Checkout → Weekly Expense Summary simulation:
   - Adjust item quantities (`+` / `−`) with empty-cart validation.
   - Switch vouchers (*Rp 10,000 Delivery Discount* / *30% Off up to Rp 25,000*) with live minimum-spend checks.
   - Click **Pay Now** to commit the order directly into the Weekly Expense Summary, updating total spend, budget progress bar (`Rp 600,000` cap), and today's chart bar in real time.
3. **Figma Embed (`iframe`):** Ready to load any public Figma Prototype URL exported from [Hantar-WireFlow.fig](Hantar-WireFlow.fig).

---

## Accessibility & Design Audit (Before → After)

All 21 screens were audited for WCAG contrast, typography legibility, layout spacing, and UX flow logic before publication:

| Audit Dimension | Before | After | Summary of Fixes |
| :--- | :---: | :---: | :--- |
| **WCAG 4.5:1 Color Contrast** | 14 failures | **0 failures** | Darkened amber `#D97706` → `#B45309` / `#92400E` and secondary slate `#94A3B8` → `#64748B` |
| **Undersized Text (`10px`)** | 43 layers | **0 layers** | Raised all body/metadata labels to `11px–12px` with zero clipping |
| **4px Grid, Radii & Borders** | 84 issues | **0 issues** | Snapped spacing, corner radii, and border opacities to a consistent scale |
| **Registration & OTP Flow** | Mixed on 1 screen | **2 clear steps** | Separated premature OTP inputs into the post-submit verification step |

---

## Project Structure

```text
hantar-portofolio/
├── index.html             # Main showcase, 3 prototype modes, scrollytelling & lightbox
├── styles.css             # Dark/Light tokens, drafting grid, ruler rail & mini-demo UI
├── script.js              # Orbital canvas, ruler rail, hotspot player & live state engine
├── Hantar-WireFlow.fig    # Exported .fig source file from FigCraft (Figma-compatible)
└── assets/                # 12 Hantar mobile screens + logo exploration board (2x PNG)
```

---

## Local Development

```bash
git clone https://github.com/entitas-L/hantar-portofolio.git
cd hantar-portofolio
python3 -m http.server 8124
```

Open **`http://localhost:8124`** in your browser.

## Deployment

- **Vercel:** Import `entitas-L/hantar-portofolio` with Framework Preset **`Other`** and leave Build/Output settings empty.
- **GitHub Pages:** Go to **Settings → Pages → Build and deployment**, select **Branch: `main`** and folder **`/ (root)`**, then click **Save**.

---

## Design Inspiration & Credits

- **Web Showcase Aesthetic:** The precision drafting layout, `1px` architectural hairline grid, orbital hero dial, and right-edge calibrated ruler rail are inspired by **[ArtCraft](https://getartcraft.com)**.
- **UI/UX Design Tooling:** Mobile screens, wireflows, and logo concepts were crafted using **FigCraft** (part of the ArtCraft ecosystem).

---

## License

This project is open source and licensed under the **[MIT License](LICENSE)** — anyone is free to clone, modify, learn from, and build upon it.
