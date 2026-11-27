# Dawnwalker Companion Tools

Lightweight, offline-ready, ad-free browser utilities and reference companions for ***The Blood of Dawnwalker*** — built by the maintainer of [Dawnwalker Wiki](https://dawnwalker.org/).

> **Unofficial fan project:** Not affiliated with, endorsed by, or sponsored by Rebel Wolves or Bandai Namco. All stats and mechanics reflect verified PC builds (Update 1.1 Build `25915545` and Patch 1.2 Build `26580083`).

---

## Live Interactive Tools & Browser Extension

| Tool | What It Does | Live URL |
| --- | --- | --- |
| **Microsoft Edge Extension (MV3)** | 100% offline popup combining the 30-day rescue clock, Patch 1.2 Lv 1–100 stat comparator, and 10-region matcher | [Install from Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/dawnwalker-clock-ng-st/mmhggmenpjailfhihnikpmlglknmomcb) |
| **Vale Sangora Expedition Readiness Toolkit** | Interactive region readiness checker and Day/Night preparation planner hosted on GitHub Pages | [aufarfathoni.github.io/dawnwalker-companion-tools](https://aufarfathoni.github.io/dawnwalker-companion-tools/) |
| **30-Day Rescue Clock & Segment Planner** | Budget quest steps across the 480-segment rescue window (30 days × 16 Daytime/Nighttime segments) with local browser persistence & JSON export | [dawnwalker-clock-planner.vercel.app](https://dawnwalker-clock-planner.vercel.app/) |
| **Patch 1.2 NG+ Stat Calculator & Region Matcher** | Compare exact verified player base stats from Level 1 to Level 100 (`Health`, `Blood/Seg`, `Melee`, `Ability`, `Vampire`, `Claws`) and check readiness across all 10 Vale Sangora regions | [dawnwalker-ngplus-calc.netlify.app](https://dawnwalker-ngplus-calc.netlify.app/) |
| **Skill Training Budget & Zero-Segment Planner** | Plan skill rank prerequisites, training time costs, and zero-segment routes without wasting rescue clock segments | [dawnwalker-training-planner.onrender.com](https://dawnwalker-training-planner.onrender.com/) |
| **Vale Sangora Level Filter (Static Reference)** | Fast zero-ad static region level filter and Patch 1.2 milestone chart | [dawnwalker-wiki.nekoweb.org](https://dawnwalker-wiki.nekoweb.org/) |
| **Full Interactive Vale Sangora Map & Wiki** | 1,250+ searchable map locations, Build Planner, Skill Planner, Respec Planner, and full quest guides | [dawnwalker.org/maps/vale-sangora](https://dawnwalker.org/maps/vale-sangora) |

---

## Companion Reference Guides & Presentation Decks

Quick-reference companions published across lightweight web hosts and slide decks for players who want fast single-topic checklists:

- **Weapons, Armor & Patch 1.2 Loadout Guide (Framer):** [dawnwalker-gear-guide.framer.website](https://dawnwalker-gear-guide.framer.website/)
- **Abilities, Skill Ranks & Vampire Powers Guide (Webflow):** [dawnwalker-skills-guide.webflow.io](https://dawnwalker-skills-guide.webflow.io/)
- **Bosses, Creatures & Vale Sangora Prep Deck (Slides.com):** [slides.com/dawnwalkerwiki/dawnwalker-vale-sangora-boss-prep](https://slides.com/dawnwalkerwiki/dawnwalker-vale-sangora-boss-prep)
- **Crafting, Alchemy & Respec Companion (Nicepage):** [dawnwalker-wiki.nicepage.io](https://dawnwalker-wiki.nicepage.io/)
- **Quests, Endings & 30-Day Paths Companion (SimDif):** [dawnwalker-wiki.simdif.com](https://dawnwalker-wiki.simdif.com/)
- **Build & Skill Planning Companion (WebStarts):** [dawnwalker-wiki.yourwebsitespace.com](https://dawnwalker-wiki.yourwebsitespace.com/)
- **Dawnwalker Wiki Creator Hub (Fourthwall):** [dawnwalker-wiki-shop.fourthwall.com](https://dawnwalker-wiki-shop.fourthwall.com/)
- **Dawnwalker Reference Overview (Big Cartel):** [dawnwalker-wiki.bigcartel.com](https://dawnwalker-wiki.bigcartel.com/)
- **Quick Navigation & Gear Reference (SITE123):** [6b07a2a6b76ac.site123.me](https://6b07a2a6b76ac.site123.me/)
- **Wiki Tools Overview (Google Sites):** [sites.google.com/view/dawnwalker-wiki-tools](https://sites.google.com/view/dawnwalker-wiki-tools)
- **Engineering Notes & Companion Index (Hashnode):** [dawnwalker-wiki.hashnode.dev/dawnwalker-wiki-connecting-guides-maps-and-build-planning-in-nuxt](https://dawnwalker-wiki.hashnode.dev/dawnwalker-wiki-connecting-guides-maps-and-build-planning-in-nuxt)

---

## Core Wiki Sections

- [Dawnwalker Wiki Home](https://dawnwalker.org/)
- [Vale Sangora Interactive Map](https://dawnwalker.org/maps/vale-sangora)
- [30-Day Time System Guide](https://dawnwalker.org/guides/time-system)
- [Patch 1.2 Leveling & NG+ Guide](https://dawnwalker.org/guides/leveling)
- [Weapons Reference](https://dawnwalker.org/weapons)
- [Armor Reference](https://dawnwalker.org/armor)
- [Build Planner & Swap Lab](https://dawnwalker.org/tools/build-planner)
- [Skill Planner](https://dawnwalker.org/tools/skill-planner)
- [Respec Planner](https://dawnwalker.org/tools/respec-planner)
- [Adventure Journal & NG+ Tracker](https://dawnwalker.org/tools/journey)

---

## Repository Contents

All standalone HTML tools in this repository have **zero runtime dependencies**, make **zero network requests**, and can be opened directly from disk in any modern browser:

- `index.html` — Vale Sangora Expedition Readiness & Companion Toolkit (published on GitHub Pages)
- `clock-planner.html` — Single-file 30-Day Rescue Clock & 480-Segment Budget Planner (Update 1.1 verified tiers)
- `ngplus-calculator.html` — Single-file Patch 1.2 Level 1–100 Stat Comparator & Vale Sangora 10-Region Matcher
- `render-training-planner/` — Skill Training Budget & Zero-Segment Planner (published on Render Static Sites)
- `sitemap.xml` — Sitemap for the GitHub Pages toolkit
- `LICENSE` — MIT License

### Run Locally

```bash
# No build step required — double-click any HTML file to open offline in any browser, or serve locally:
npx serve .
```

## License

MIT — see [LICENSE](./LICENSE). Game names, locations, and base stats belong to their respective owners; this repository is an independent fan utility.
