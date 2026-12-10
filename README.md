# TokenSweep Local Pro — Figma Design Token Cleaner & Tailwind CSS v4 Exporter

[![Get TokenSweep Local Pro ($19 Lifetime)](https://img.shields.io/badge/Gumroad-Get%20Lifetime%20Pro%20(%2419)-ff90e8?style=for-the-badge&logo=gumroad)](https://zhuyeqing3.gumroad.com/l/tokensweep-figma-pro)
[![Live Interactive Playground](https://img.shields.io/badge/Live%20Demo-Interactive%20Token%20Playground-38bdf8?style=for-the-badge)](https://yeqing-1971.github.io/tokensweep-figma/)
[![Zero Network Access](https://img.shields.io/badge/Figma%20Manifest-networkAccess%3A%20none-34d399?style=for-the-badge)](#100-local-privacy)

**Stop paying $10–$15/month subscriptions just to clean Figma tokens and export Tailwind CSS v4 `@theme` variables.**

**TokenSweep Local Pro** is a zero-server, zero-telemetry Figma & FigJam plugin (`networkAccess.allowedDomains: ["none"]`) that audits your local Variables, Paint/Text/Effect Styles, and selected frames — catches duplicate hex colors, WCAG 2.1 contrast failures, orphan variables, and inconsistent naming — and exports production-ready code in 1 click for a **one-time $19 lifetime license**.

---

## Try the Live Interactive Playground (No Figma Required)

Paste your own Figma Variables JSON or test the pre-loaded SaaS Design System (with Light/Dark modes, intentional duplicate hexes & WCAG contrast failures):
👉 **[https://yeqing-1971.github.io/tokensweep-figma/](https://yeqing-1971.github.io/tokensweep-figma/)**

---

## Why TokenSweep Local Pro vs Monthly Subscription Figma Plugins

| Feature | Subscription Token Plugins | TokenSweep Local Pro |
|---|---|---|
| **Pricing** | $10 – $15 / month per seat | **$19 one-time lifetime** |
| **Network Privacy** | Syncs design systems to third-party clouds | Strictly **`networkAccess: ["none"]`** (100% local) |
| **Tailwind CSS v4** | Often stuck on legacy v3 config | **Native Tailwind v4 `@theme` + `@layer theme` dark mode** |
| **W3C DTCG JSON** | Often gated behind Team/Enterprise tiers | **Spec-compliant `$value` / `$type` / `$description` + multi-mode** |
| **Design Hygiene Audit** | Separate paid plugins | **Duplicate hexes + Orphan variables + WCAG 2.1 AA/AAA + Batch kebab-case rename** |
| **Developer Handoff** | Manual copy-paste | **1-Click `DESIGN-TOKENS.md` with contrast table** |

---

## 100% Local Privacy

TokenSweep declares zero network domains in its Figma `manifest.json`:

```json
{
  "api": "1.0.0",
  "editorType": ["figma", "figjam"],
  "documentAccess": "dynamic-page",
  "networkAccess": {
    "allowedDomains": ["none"]
  }
}
```

- Verified end-to-end across **96 automated unit & mocked Figma Plugin API tests** (0 failures)
- Zero external scripts, zero remote telemetry, zero cloud lock-in

---

## Quick Install (10 Seconds)

1. Get the release ZIP (`TokenSweep-Figma-Pro-v1.0.zip`) on Gumroad:  
   👉 **[Download TokenSweep Local Pro ($19 Lifetime)](https://zhuyeqing3.gumroad.com/l/tokensweep-figma-pro)**
2. Unzip locally.
3. Open **Figma Desktop** → **Plugins** → **Development** → **Import plugin from manifest...** → choose `manifest.json`.
4. Run on any Figma/FigJam file to audit, batch-clean, and export!

---

## Also Built by Us
- **[TableForge Local Pro ($14.90 Lifetime)](https://zhuyeqing3.gumroad.com/l/tableforge-local-pro)** — Zero-subscription Chrome/Edge/Firefox web table & list extractor ([Live Demo](https://yeqing-1971.github.io/tableforge-local/)).
- **[Production n8n AI Automation Suite ($69 One-Time)](https://zhuyeqing3.gumroad.com/l/n8n-production-ai-suite)** — 3 error-proof production AI workflows (53 nodes) + free open-source [n8n Workflow Linter CLI](https://github.com/yeqing-1971/n8n-production-ai-workflows).
- Storefront: **[zhuyeqing3.gumroad.com](https://zhuyeqing3.gumroad.com/)**
