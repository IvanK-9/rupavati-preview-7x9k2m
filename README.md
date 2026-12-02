# Food with Love • Editorial Web Showcase for Rupavati

> **Status:** Staging Preview (`Pre-launch`)  
> **Live Demo:** https://ivank-9.github.io/rupavati-preview-7x9k2m/

A fast editorial web showcase built for cookbook author and Ayurvedic practitioner Rupavati. The project translates the warmth of an illustrated culinary book into a calm digital experience focused on reader trust and effortless navigation across devices.

---

## Product & Engineering Highlights

- **Zero-Dependency Vanilla Stack:** Built with semantic HTML5, modular CSS3, and Vanilla JavaScript without frameworks or build tools. Loads quickly and runs cleanly on any static host.
- **Interactive Storytelling:**
  - 3D hardcover book preview and an interactive high-resolution spread gallery (*Look Inside*).
  - Flip-card author portrait revealing studio backstage photography.
  - 3-step *Ayurvedic Dosha Quiz* with keyboard shortcuts (`1/2/3`, `Enter`, arrow keys) and tailored dish recommendations from the book.
- **International Readiness:** Instant client-side switching across three languages (`RU`, `EN`, `UKR`), responsive layouts for desktop, tablet, and mobile, plus protected payment details for Europe and Ukraine.
- **Craft & Accessibility:** Custom inline SVG iconography, high-contrast warm palette tuned for readability, scraper-resistant contact masking, and `noindex` staging isolation ahead of custom domain launch.

---

## Repository Architecture (Agent & Developer Guide)

```text
├── index.html          # Semantic layout, trilingual data-ru/en/ua attributes, interactive modals
├── assets/
│   ├── style.css       # Design system (sage, saffron, warm linen), 3D transforms, responsive rules
│   ├── script.js       # Language switcher, Dosha quiz engine, recipe filters, clipboard protection
│   └── images/         # Web-optimized editorial spreads, dish photos, and author portraits
├── robots.txt          # Staging search indexing guard
└── .github/workflows/  # Automated GitHub Pages deployment from main
```

### Engineering Guardrails
1. Keep the zero-build Vanilla stack (`HTML` + `CSS` + `JS`).
2. Maintain the warm Ayurvedic palette (`--color-sage-dark`, `--color-saffron`, `--color-cream-bg`).
3. Use crisp inline SVG icons instead of Unicode emojis in markup.
4. Store local working drafts, media exports, and pre-release notes strictly in `_internal/` (excluded via `.gitignore`).

---

## Product Evolution Strategy

1. **Foundation (Current Stage):** Authoritative digital home for the cookbook, interactive Dosha discovery, recipe previews, and direct reader inquiries.
2. **Daily Engagement:** Lightweight dynamic modules based on Vedic rhythms, daily recipe discovery from the culinary archive, and short voice notes from the author.
3. **Educational Ecosystem:** Gradual expansion from a single-book showcase into structured seasonal courses on spices and herbalism, supported by automated international checkout and student onboarding.

---

## Author & Web Architecture

Designed, photographed, and engineered by **Ivan Kozyrev** (Web Architecture & Visual Production).
