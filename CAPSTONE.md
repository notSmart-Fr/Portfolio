# Week 10 Capstone Package — Send the Link

This file summarizes the remaining Week 10 capstone deliverables and launch checklist for `https://saminyasir.dev/`. (It sits at the repository root and is not published as a Hugo page.)

---

## 1. Build Write-Up (Ready to Submit / Adapt)

- **Stack Chosen & Why**:
  - **Hugo Extended + PaperMod** on **Cloudflare Pages**: Chosen for sub-150ms deterministic static builds, zero runtime server maintenance, global edge TLS/HTTP3, and clean Markdown-driven case studies (`{{< relref >}}` compile-time link verification).
  - **Web3Forms + progressive `mailto:` fallback**: Delivers real contact form submissions to `contact@saminyasir.dev` on a zero-cost free tier without running an email backend, while still falling back gracefully if JavaScript is disabled or the endpoint fails.
  - **Cloudflare Web Analytics**: Cookieless visitor telemetry without cookie banners.
- **Hardest Things That Broke (and How They Were Fixed)**:
  1. **Schema drift & silent template drops**: Adding a second project (`Rx_generator`) with slightly different YAML keys caused missing badges/buttons until `layouts/partials/project-card.html` was hardened with fallback evaluation.
  2. **Raw HTML & metadata collisions**: Hugo stripped a raw `<iframe>` demo placeholder silently, and `extend_head.html` duplicated PaperMod's Open Graph/Twitter tags, overwriting `twitter:card` back to `summary`. Moving OG defaults into `config/_default/hugo.yaml` and creating an accessible `demo-video` shortcode resolved both.
  3. **Subpage accessibility regressions**: PaperMod's `hidden aria-hidden="true"` heading anchors conflicted with CSS overrides (`aria-hidden-focus`), and Monokai code comments/dark-mode tags failed WCAG AA contrast (`2.75:1` / `4.24:1`). Overriding `anchored_headings.html` and adding WCAG 2.2 AA color/focus/target tokens brought every page to 100 Accessibility.
- **What I Would Build Next**:
  - Complete the live **RxGenerator** (`https://github.com/notSmart-Fr/Rx_generator`) end-to-end demo clip, publish the build-in-public story as the first Engineering Log under `/posts/`, and expand interactive architecture diagrams on project case studies.

---

## 2. Plan to Keep Building

- **Next Named Case Study**: **RxGenerator: Edge-Native Clinical eRx Engine** (`https://github.com/notSmart-Fr/Rx_generator`) — upgrade from "In Active Development" architectural blueprint to shipped milestone metrics, benchmark numbers, and walkthrough video.
- **Repeatable 30-Minute Steps to Add a New Case Study**:
  1. Create `content/projects/<slug>.md` using the three-beat structure: *The Problem → Invariants & Architecture → Verification & Trade-offs*.
  2. Add the summary card entry in `data/projects.yaml` (`featured: true`, `stack`, `outcome`, `highlights`, `links.case_study`, `links.github`).
  3. Cross-link from the previous project via `{{< relref "projects/<slug>.md" >}}` and embed any walkthrough video with `{{< demo-video src="..." title="..." >}}`.
  4. Run `hugo --gc --minify`, verify zero broken `relref`s and 100 Lighthouse Accessibility, then `git push` to deploy automatically on Cloudflare Pages.
- **Concrete Reminder**: Calendar reminder set for **the first Friday after RxGenerator's next tagged release (within 2 weeks)** to add benchmark results and demo capture.

---

## 3. Final Launch & Submission Checklist (External Actions)

1. **Deploy code changes**: Commit and `git push` to trigger the Cloudflare Pages build for `saminyasir.dev`.
2. **Fix Cloudflare Web Analytics CORS console error**:
   - In the **Cloudflare Dashboard → Web Analytics / Pages → saminyasir.dev**, remove any duplicate/misconfigured automatic JS beacon injection (the live site currently injects two different `cloudflareinsights.com/beacon.min.js` scripts, causing a `cdn-cgi/rum` CORS console error). Leave only one active site token matching `saminyasir.dev`.
3. **Record & Embed the 3–5 Minute Demo Video**:
   - Walk through `https://saminyasir.dev/` live.
   - Submit a fresh test message through the contact form (`#contact`) and show it succeeding.
   - Demo **Social Media Studio** (`https://github.com/notSmart-Fr/flyrank-capstone-social-studio`) running and point out one specific place AI did heavy lifting (e.g., variant generation + grounding audit or test/accessibility hardening).
   - Once uploaded to YouTube/Loom, paste the embed URL into `content/projects/social-media-studio.md` using `{{< demo-video src="..." title="Social Media Studio live demo" >}}` and set `demo_video` in `data/projects.yaml`.
4. **Publish the Build-in-Public Story (200–300 words)**:
   - Include **one real win** (where AI did heavy lifting) and **one real limitation/break** (e.g., schema drift, duplicate OG tags, or form/a11y bugs caught during testing).
5. **Submit to FlyRank**:
   - Verify the footer badge (`FR-D11-B7849-27021`) links to `https://internship.flyrank.ai/verify/FR-D11-B7849-27021?first_name=Samin`.
   - Submit `https://saminyasir.dev/`, the demo video link, the build write-up, and the build-in-public story to the **internship portal** (`https://internship.flyrank.ai`) and **FlyRank Showcase**.
