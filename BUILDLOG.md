# Portfolio Architectural Build Log & Evolution

**Repository**: `notSmart-Fr/Portfolio`  
**Site**: [https://saminyasir.dev](https://saminyasir.dev)  
**Theme**: PaperMod (Hugo Extended)  
**Date**: October 2026  

---

## 1. Baseline: What Existed in This Codebase

Prior to this session, the codebase was structured around a customized PaperMod installation:

```text
Portfolio/
├── config/
│   └── _default/
│       └── hugo.yaml              # Single source of site configuration (YAML)
├── layouts/
│   ├── index.html                 # Custom homepage template (single-page hybrid)
│   └── partials/
│       ├── featured-work.html     # Loops through .Site.Data.projects.projects
│       ├── project-card.html      # Renders each project card
│       ├── engineering-logs.html  # Embeds recent articles
│       ├── contact-form.html      # Web3Forms submission form
│       └── credentials.html       # FlyRank accreditation container
├── data/
│   ├── projects.yaml              # Contained ONLY 1 project: "social-media-studio"
│   └── credentials.yaml           # Contained placeholder FlyRank ID & svg badge link
└── content/
    ├── _index.md                  # Homepage title/description front matter
    ├── projects/
    │   └── social-media-studio.md # The single capstone case study (no _index.md existed)
    └── posts/
        ├── domain-driven-elixir-architectures.md
        └── enforcing-idempotent-delivery.md  # (no _index.md existed)
```

### Key Architectural Characteristics
1. **Data-Driven Homepage Hybrid**: The landing page (`layouts/index.html`) did not use PaperMod's standard blog listing; it loaded directly from structured YAML data files (`data/projects.yaml`) to show featured cards and engineering logs above the fold.
2. **Missing Section Manifests**: Neither `content/projects/_index.md` nor `content/posts/_index.md` existed. Direct navigation to `/projects/` or `/posts/` rendered default unstyled list views with empty headers.
3. **Isolated Content Files**: Individual Markdown articles had zero cross-linking between theory (engineering logs) and practical implementation (the capstone case study).

---

## 2. Where AI Generated Problematic Advice (And Why It Failed)

When consulting LLM assistants during earlier phases, several generic recommendations were suggested that did not match this actual repository:

### Pitfall 1: Attempting to Replace `config/_default/hugo.yaml` with Root `hugo.toml`
* **AI Proposal**: The AI suggested placing a top-level `hugo.toml` in the repository root.
* **Why it failed**: This repository was architected around Hugo's modern directory-based configuration (`config/_default/hugo.yaml`). Overwriting or shadowing it with a root `hugo.toml` creates conflicting sources of truth and strips site-specific parameters (such as `cloudflareAnalytics` tokens, `web3forms` keys, and custom profileMode settings).
* **Correction**: Maintained `config/_default/hugo.yaml` as the authoritative configuration.

### Pitfall 2: Schema Drift in `data/projects.yaml`
* **AI Proposal**: The AI suggested adding `rx-generator` to `data/projects.yaml` using disparate keys (`tagline`, `tags`, `links.deep_dive`, `links.repo`, and plain-text string arrays for `highlights`).
* **Why it failed**: `layouts/partials/project-card.html` strictly expected `outcome`, `stack`, `links.case_study`, `links.github`, and structured dictionary highlights (`{title: "...", description: "..."}`). Passing the AI-generated schema caused Hugo to render blank badge tags and broken or missing action buttons.
* **Correction**: 
  1. Updated [`layouts/partials/project-card.html`](layouts/partials/project-card.html) with fallback evaluation (e.g., `.outcome | default .tagline`, `.stack | default .tags`, `.links.case_study | default .links.deep_dive`, and dynamic checking via `reflect.IsMap` for highlights).
  2. Supplied both legacy and new key variants in `data/projects.yaml` to ensure zero rendering regressions.

### Pitfall 3: Broken Assumption Regarding Single vs. Multi-Page Structure
* **AI Proposal**: AI workflows assumed standard PaperMod routing where visitors only see projects by clicking `/projects/`.
* **Why it failed**: Our hiring thesis requires recruiters to see core systems accomplishments within 30 seconds on the landing page without navigating away.
* **Correction**: Preserved the single-page hybrid in `layouts/index.html` while concurrently fixing the dedicated `/projects/` section view.

---

## 3. Why We Modified Internal References to Hugo's `relref`

### The Problem With Raw Links
In static documentation, writing raw relative paths or hardcoded URLs causes two major failure modes:
1. **Hardcoded URLs (`/projects/social-media-studio/`)**: Break in local sub-path previews, staging preview branches (e.g. Cloudflare Pages preview URLs), or if the site base URL changes.
2. **Relative File Paths (`../projects/rx-generator.md`)**: The Markdown renderer outputs the raw file path rather than the compiled HTML permalink, breaking visitor navigation on static hosting.
3. **Silent 404s**: Standard markdown links `[Title](/path)` are not checked by Hugo during compilation. If a file is moved or renamed, the build succeeds and deploys broken links.

### The Solution: `{{< relref >}}`
Hugo's built-in `relref` shortcode resolves the canonical path at compile time. If the target markdown file does not exist, **the Hugo compiler throws an immediate build error**:

* **In `content/projects/social-media-studio.md`**:
  ```markdown
  ## Next System Build
  Read the architectural blueprint for my next project: [RxGenerator: Edge-Native Clinical eRx Engine]({{< relref "projects/rx-generator.md" >}}).
  ```
* **In `content/posts/enforcing-idempotent-delivery.md`**:
  ```markdown
  This pattern was validated in the [Social Media Studio Capstone]({{< relref "projects/social-media-studio.md" >}}).
  ```

This anchors the technical articles directly to the production capstone and establishes bidirectional navigation that is compile-time guaranteed.

---

## 4. Exact Modifications Made in This Pass

| File | Change | Reason |
| :--- | :--- | :--- |
| [`content/projects/_index.md`](content/projects/_index.md) | **Created** | Sets branch bundle title (*"Featured Systems & Architectural Case Studies"*) and description for `/projects/`. |
| [`content/posts/_index.md`](content/posts/_index.md) | **Created** | Sets branch bundle title (*"Engineering Logs"*) and description for `/posts/`. |
| [`content/projects/rx-generator.md`](content/projects/rx-generator.md) | **Created** | Dedicated deep dive for the upcoming edge-native clinical engine (Ash 3.0, DFA lexer, SQLite FTS5/vec, Ed25519). |
| [`data/projects.yaml`](data/projects.yaml) | **Modified** | Added `rx-generator` entry so the card renders on the homepage; ensured all link keys and highlights match partial expectations. |
| [`layouts/partials/project-card.html`](layouts/partials/project-card.html) | **Modified** | Hardened template logic to handle `.stack`/`.tags`, `.outcome`/`.tagline`, `.case_study`/`.deep_dive`, and mixed highlight formats. |
| [`content/projects/social-media-studio.md`](content/projects/social-media-studio.md) | **Modified** | Added "Next System Build" section linking to `projects/rx-generator.md` via `relref`. |
| [`content/posts/enforcing-idempotent-delivery.md`](content/posts/enforcing-idempotent-delivery.md) | **Modified** | Added cross-reference back to `projects/social-media-studio.md` via `relref`. |
| [`layouts/partials/credentials.html`](layouts/partials/credentials.html) | **Modified** | Replaced image badge with verified FlyRank Graduate badge (`FR-D11-B7849-27021`). |
| [`data/credentials.yaml`](data/credentials.yaml) | **Modified** | Synchronized FlyRank verification URL and credential ID. |

---

## 6. WCAG 2.2 AA & Week 10 Capstone Hardening Pass (November 2026)

1. **Metadata & Theme Integration**:
   - Moved `images` and `social.twitter` into `config/_default/hugo.yaml` and pruned duplicate canonical/OG/Twitter tags from `layouts/partials/extend_head.html` so `twitter:card` remains `summary_large_image` with `og:image` intact.
   - Enabled `markup.highlight.noClasses: false` in `config/_default/hugo.yaml` and added WCAG AA Chroma overrides in `assets/css/extended/custom.css`.
2. **Week 10 Capstone Alignment & Bug Fixes**:
   - Updated credential ID to `FR-D11-B7849-27021` (`https://internship.flyrank.ai/verify/FR-D11-B7849-27021?first_name=Samin`) in `data/credentials.yaml` and moved the FlyRank badge into `<footer>` via `layouts/_partials/footer.html` on every page.
   - Fixed broken `Rx_generator` repo URL (`https://github.com/notSmart-Fr/Rx_generator`) in `data/projects.yaml` and `content/projects/rx-generator.md`.
   - Removed duplicate `<h1>`, replaced raw `$\longrightarrow$` with `→`, and tagged Bengali text with `<span lang="bn">` in `content/projects/rx-generator.md`.
   - Removed raw HTML `YOUR_YOUTUBE_OR_LOOM_URL_HERE` placeholder from `content/projects/social-media-studio.md` and added accessible `demo-video` shortcode (`layouts/shortcodes/demo-video.html`).
   - Added `build: { render: never, list: never }` to empty `content/posts/_index.md` until the first Engineering Log is published.
3. **WCAG 2.2 Level AA Accessibility Hardening**:
   - Added skip link + `#main-content` target (`layouts/baseof.html`), `aria-label="Primary"` (`layouts/_partials/header.html`), accessible heading permalinks (`layouts/_partials/anchored_headings.html` eliminating `aria-hidden-focus`), disambiguated project card links (`layouts/partials/project-card.html`), and clean social icon labels (`layouts/_partials/social_icons.html`).
   - Upgraded `layouts/partials/contact-form.html` and `assets/css/extended/custom.css` with `:user-invalid` + dynamic `aria-invalid` / `aria-describedby` sync, high-contrast light/dark tokens (`>= 4.5:1` text, `>= 3:1` UI borders), `>= 24x24px` / `>= 44x44px` tap targets, `scroll-padding-top`, and `@media (forced-colors: active)` support.

---

## 5. Build Verification

Build executed locally via Hugo v0.167.0:

```powershell
hugo --minify
```

* **Exit Status**: `0` (Success in 108 ms).
* **Pages Generated**: 41 total pages.
* **Integrity**: Zero broken `relref` errors; both homepage and archive sections render cleanly with full dark/light theme compatibility.
