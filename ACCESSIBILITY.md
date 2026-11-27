# Accessibility (a11y) Guidelines

This portfolio targets **WCAG 2.2 Level AA** compliance as a baseline. Accessibility is treated as a core engineering and design requirement, not an afterthought.

---

## 1. Semantic HTML & Document Structure

- **Landmarks**: Use native HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<footer>`) with distinguishable `aria-label`s when multiple `<nav>` regions appear (`Primary`, `Breadcrumb`).
- **Heading Hierarchy**: Use a single `<h1>` per page for the primary title, followed by logical `<h2>`–`<h4>` nesting without skipping levels.
- **Native Elements First**: Use `<button type="button|submit">` for actions, `<a href="...">` for navigation, and `<ul>`/`<ol>` for lists. Never hide focusable anchors with `aria-hidden="true"`.
- **Language Attributes**: Set `<html lang="en">` on every page (WCAG 3.1.1) and `<span lang="...">` for inline non-English phrases such as Bengali text (WCAG 3.1.2).

---

## 2. Keyboard Navigation & Focus Management

- **Full Keyboard Operability**: Every interactive element (links, buttons, theme toggle, heading permalinks, forms) must be reachable and operable via `Tab`, `Shift+Tab`, `Enter`, and `Space`.
- **Skip Link**: Include a visually hidden "Skip to main content" link as the first focusable element in `<body>` pointing to `#main-content` (`tabindex="-1"`), becoming visible on focus.
- **Visible Focus Indicators & Focus Not Obscured (WCAG 2.4.7, 2.4.11)**: Never remove `outline` without providing a high-contrast replacement (`3px solid var(--focus-ring)`, `outline-offset: 2px` on `:focus-visible`). Maintain `scroll-padding-top` and `scroll-margin-top` so focused elements are never hidden behind headers or floating buttons.
- **Logical Tab Order**: Ensure DOM order matches visual order; avoid positive `tabindex` values (`tabindex > 0`).

---

## 3. Color Contrast & Visual Design

- **Text Contrast (WCAG 1.4.3)**:
  - Normal text (`< 18pt` or `< 14pt` bold): Minimum **4.5:1** contrast ratio against its background in both light and dark themes, including syntax-highlighted code comments and tags.
  - Large text (`>= 18pt` or `>= 14pt` bold): Minimum **3:1** contrast ratio.
- **UI & Graphics Contrast (WCAG 1.4.11)**: Interactive borders (inputs, cards, tags), icons, and focus rings must maintain at least **3:1** contrast against adjacent colors.
- **Color Independence & Forced Colors Mode (WCAG 1.4.1)**: Never rely on color alone to convey state, links, or errors. Pair color with icons/text prefixes and provide `@media (forced-colors: active)` border/outline fallbacks.

---

## 4. Target Sizes, Images & Media

- **Target Size Minimum (WCAG 2.5.8)**: All interactive controls must meet at least **24×24 CSS pixels** (with primary buttons, inputs, social links, back-to-top button, and coarse-pointer targets sized at **>= 44×44px**).
- **Meaningful Images & Icons**: Provide concise `alt` text on informative images, `alt=""` on decorative images, and `aria-hidden="true"` on decorative SVGs.
- **Media & Embedded Video**: Provide descriptive `title` attributes on every `<iframe>`, avoid `overflow: hidden` or `scrolling="no"` on iframe wrappers, and include captions/transcripts via `<details>`.

---

## 5. Forms & Interactive Controls

- **Labels & Instructions**: Every form input must have a programmatically associated `<label for="...">`, `autocomplete`, and `enterkeyhint` where appropriate. Mark required `*` indicators with `aria-hidden="true"` and rely on native `required`.
- **Accessible Error Announcement**: Initialize `aria-invalid="false"` on fields, sync `aria-invalid="true"` and `aria-describedby` dynamically only when a field is invalid after interaction (`blur`/submit), announce blur errors via a centralized `aria-live="polite"` region, and move focus to the first invalid field on failed submit.
- **Status Updates (WCAG 4.1.3)**: Use `role="status"` / `aria-live="polite"` for submission confirmation and failure messages.

---

## 6. Motion & User Preferences

- **Reduced Motion**: Honor `@media (prefers-reduced-motion: reduce)` for transitions, animations, and smooth scrolling.
- **Zoom & Reflow (WCAG 1.4.4, 1.4.10)**: Keep layouts usable without horizontal page scrolling at **200%–400% browser zoom** (minimum `320px` viewport width).

---

## 7. Testing Checklist

Before shipping changes:
1. **Keyboard Pass**: Navigate the entire page using only `Tab`, `Shift+Tab`, `Enter`, and `Space`.
2. **Automated Audit**: Run Lighthouse Accessibility & Agentic Browsing audits across homepage and case studies (target score: 100 / 0 violations).
3. **Zoom, Contrast & Forced Colors**: Verify 200% zoom reflow, light/dark mode contrast ratios, and `@media (forced-colors: active)` borders/outlines.
4. **Screen Reader Spot-Check**: Verify landmarks, skip link, single `<h1>`, disambiguated project link names, and form error announcements.
