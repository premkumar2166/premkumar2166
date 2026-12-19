# GitHub Profile Quality Assurance Report — `premkumar2166` (Midnight Gold Edition)

**QA Date:** 2026-12-19  
**Repository:** `https://github.com/premkumar2166/premkumar2166.git` (Branch: `main`)  
**Files Validated:** `README.md`, `assets/midnight-gold-banner.svg`

---

## 1. Tests Performed

1. **SVG XML & Safety Validation (`python` `xml.etree.ElementTree` + static checks):**
   - Parsed `assets/midnight-gold-banner.svg` as valid XML (`XML_PARSE_OK`).
   - Verified presence of `<svg xmlns=...>` root and closing `</svg>`.
   - Verified absence of `<script>`, `<foreignObject>`, and external `@import` rules.
   - Verified exact banner copy (`PREMKUMAR`, `FULL-STACK DEVELOPER | AI ENGINEER`, `Building Intelligent Digital Experiences`).
2. **GitHub Compatibility & Accessibility Validation (`qa_validate.mjs`):**
   - Checked `README.md` for prohibited markup (`<script>`, `<style>`, `<iframe>`, `style=` inline CSS).
   - Verified every `<img>` tag (`28` total) has non-empty `alt` text (`0` missing).
   - Verified relative asset path `./assets/midnight-gold-banner.svg` resolves on disk.
3. **Content & Accuracy Validation (`qa_validate.mjs` + manual diff against Phase 2 plan):**
   - Verified confirmed username (`premkumar2166`), title (`Full-Stack Developer | AI Engineer`), education (`Bachelor of Computer Applications (BCA), Second Year — Takshashila University`), skills (6 categories, zero percentages), verified projects (`RAG Chatbot`, `HEALTHLINK`, `Raider-world`), omitted projects (`IMAGE-Detection`, `HostelHub`), and exact links (`LinkedIn`, `LeetCode`, `premkumar.k55544@gmail.com`).
4. **Live HTTP Endpoint Validation (`qa_urls_retry.mjs`):**
   - Tested all `33` unique `https://` URLs present in `README.md` (with `250ms` pacing and 1 retry on transient error).

---

## 2. Passed Checks

- **Content Validation:**
  - GitHub username `premkumar2166` and LeetCode username `premkumar55544` verified across all links and dynamic cards.
  - Education (`BCA, Second Year — Takshashila University`) and personal-projects-only experience accurately stated; zero fabricated employment or certifications.
  - `RAG Chatbot` accurately lists `Python`, `FastAPI`, `ChromaDB`, `Sentence Transformers`, `OpenAI API`, `pypdf`, `HTML5`, `CSS3`, `JavaScript` (does **not** claim LangChain).
  - `HEALTHLINK` accurately describes dual portals, REST APIs, Recharts, Three.js, Vitest, and explicit safety guardrails refusing autonomous diagnosis/prescribing.
  - `Raider-world` accurately describes multi-page storefront, `localStorage` cart, and Leaflet.js mapping.
  - `IMAGE-Detection` and `HostelHub`/`hostel-room` omitted; no portfolio link displayed.
  - Email `mailto:premkumar.k55544@gmail.com` verified.
- **Technical Validation:**
  - `XML_PARSE_OK` on `assets/midnight-gold-banner.svg`.
  - `./assets/midnight-gold-banner.svg` exists and resolves cleanly.
  - Zero prohibited `<script>`, `<style>`, `<iframe>`, or inline `style=` attributes in `README.md`.
  - `28/28` `<img>` tags carry descriptive `alt` attributes.
  - `31/33` URLs returned **HTTP 200** with valid HTML or `<svg>` XML payloads:
    - `https://github.com/premkumar2166` (`HTTP 200`)
    - `https://github.com/premkumar2166/RAG-chatbot` (`HTTP 200`)
    - `https://github.com/premkumar2166/HEALTH-LINK` (`HTTP 200`)
    - `https://github.com/premkumar2166/Raider-world` (`HTTP 200`)
    - `https://readme-typing-svg.demolab.com?...` (`HTTP 200`, `image/svg+xml`)
    - `https://ghchart.rshah.org/D4AF37/premkumar2166` (`HTTP 200`, `image/svg+xml`)
    - `https://github-readme-stats.vercel.app/api?...` (`HTTP 200`, `image/svg+xml`)
    - `https://github-readme-stats.vercel.app/api/top-langs/?...` (`HTTP 200`, `image/svg+xml`)
    - `https://leetcard.jacoblin.cool/premkumar55544?theme=dark` (`HTTP 200`, `image/svg+xml`)
    - `https://komarev.com/ghpvc/?username=premkumar2166&...` (`HTTP 200`, `image/svg+xml`)
    - All `21/21` `img.shields.io` skill and contact badges (`HTTP 200`, `image/svg+xml`)
- **Design & Mobile Validation:**
  - Midnight Gold palette (`#080A0F`, `#11141C`, `#1C2230`, `#5C451D`, `#B8860B`, `#D4AF37`, `#F4D58D`, `#F3EBDD`, `#A7ACB8`) applied consistently across banner SVG, stats cards, contribution chart, badges, and typing animation.
  - Responsive banner (`width="100%"`), stacked project cards, and wrapping `<p align="center">` badge/stats blocks avoid horizontal overflow on narrow mobile viewports.

---

## 3. Failed Checks & Automated-Fetch Warnings

| URL | Observed Response | Assessment |
| :--- | :--- | :--- |
| `https://leetcode.com/premkumar55544/` | `HTTP 403` to automated `fetch` | **Expected anti-bot challenge** (Cloudflare) for non-browser CLI requests; profile activity is independently confirmed live via `https://leetcard.jacoblin.cool/premkumar55544?theme=dark` returning `HTTP 200` with real `premkumar55544` stats SVG. |
| `https://www.linkedin.com/in/prem-kumar-4558633b0/` | `HTTP 999` to automated `fetch` | **Expected anti-bot/auth wall** returned by LinkedIn to non-browser clients; URL matches user-confirmed profile link verbatim. |

*(Zero broken images, zero missing local assets, zero SVG syntax errors, and zero content mismatches.)*

---

## 4. Warnings & Service Substitutions Made During Implementation

- **Contribution Graph Endpoint Substitution:** `github-readme-activity-graph.vercel.app` returned `HTTP 402 (Payment required / DEPLOYMENT_DISABLED)` during Phase 3 live testing. Per the Phase 2 fallback plan, it was replaced with `https://ghchart.rshah.org/D4AF37/premkumar2166` (`HTTP 200`, Classic Gold `#D4AF37` contribution chart) plus a clickable fallback link to `https://github.com/premkumar2166`.
- **Transient Burst Rate-Limiting:** During unpaced rapid sequential HTTP checks, `img.shields.io` and `github.com` briefly timed out; re-testing with `250ms` pacing succeeded (`HTTP 200` across all 21 badges and all 4 GitHub URLs). GitHub's production `camo` proxy caches README assets, mitigating client-side bursts.

---

## 5. Remaining Limitations

1. **Third-Party Widget Availability:** Dynamic external services (`readme-typing-svg.demolab.com`, `github-readme-stats.vercel.app`, `ghchart.rshah.org`, `leetcard.jacoblin.cool`, `komarev.com`) depend on third-party uptime and rate limits. Static `alt` text and direct fallback text/profile links are present for each section.
2. **GitHub Rendered Visual Preview:** Exact live rendering inside GitHub's web/mobile UI can only be observed after pushing to `origin/main` on GitHub.
3. **Local Git Push TLS Note:** Local Windows `schannel` previously returned `SEC_E_UNTRUSTED_ROOT`; pushing requires `-c http.sslBackend=openssl` (and valid GitHub push authentication on the host).

---

## 6. Final Quality Assessment

**PASS — Ready for Phase 5 Review & Publishing Approval.**  
All Phase 2 requirements, Midnight Gold visual specifications, accuracy constraints, and GitHub Markdown/SVG compatibility rules are satisfied. Awaiting explicit user confirmation to stage, commit, and push to `https://github.com/premkumar2166/premkumar2166.git`.
