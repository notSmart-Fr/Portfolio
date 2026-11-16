# Accessibility (a11y) Guidelines

This portfolio targets **WCAG 2.1 Level AA** compliance as a baseline. Accessibility is treated as a core engineering and design requirement, not an afterthought.

---

## 1. Semantic HTML & Document Structure

- **Landmarks**: Use native HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<footer>`) so screen reader users can navigate by region.
- **Heading Hierarchy**: Use a single `<h1>` per page for the primary title, followed by logical `<h2>`–`<h4>` nesting without skipping levels.
- **Native Elements First**: Use `<button>` for actions, `<a href="...">` for navigation, and `<ul>`/`<ol>` for lists. Avoid clickable `<div>` or `<span>` elements.
- **Language Attribute**: Set `<html lang="en">` (or the appropriate locale) on every page.

---

## 2. Keyboard Navigation & Focus Management

- **Full Keyboard Operability**: Every interactive element (links, buttons, theme toggles, filters, modals, forms) must be reachable and operable via `Tab`, `Shift+Tab`, `Enter`, `Space`, and `Escape`.
- **Skip Link**: Include a visually hidden "Skip to main content" link as the first focusable element in `<body>` that becomes visible on focus.
- **Visible Focus Indicators**: Never remove `outline` without providing a high-contrast replacement. Prefer `:focus-visible` with a clear `2px–3px` outline and offset (`outline-offset: 2px`).
- **Logical Tab Order**: Ensure DOM order matches visual order; avoid positive `tabindex` values (`tabindex > 0`).
- **Modals / Drawers** (if used): Trap focus while open, close on `Escape`, and return focus to the triggering element on close.

---

## 3. Color Contrast & Visual Design

- **Text Contrast**:
  - Normal text (`< 18pt` or `< 14pt bold`): Minimum **4.5:1** contrast ratio against its background.
  - Large text (`>= 18pt` or `>= 14pt bold`): Minimum **3:1** contrast ratio.
- **UI & Graphics Contrast**: Interactive borders, icons, focus rings, and form controls must have at least **3:1** contrast against adjacent colors.
- **Color Independence**: Never rely on color alone to convey state, links, or errors. Pair color with underlines, icons, or text labels.

---

## 4. Images, Icons & Media

- **Meaningful Images**: Provide concise, descriptive `alt` text that conveys the image's purpose in context (not "image of..." or filenames).
- **Decorative Images & Icons**: Use `alt=""` on decorative images and `aria-hidden="true"` on decorative SVGs/icons.
- **Icon-Only Buttons**: Always provide an accessible name via `aria-label` or visually hidden text (e.g., `.sr-only`).
- **Media**: Provide captions or transcripts for any embedded video/audio, and avoid auto-playing media with sound.

---

## 5. Forms & Interactive Controls

- **Labels**: Every form input must have a programmatically associated `<label for="...">` (do not rely on `placeholder` as a label).
- **Error Handling**: Clearly identify invalid fields with `aria-invalid="true"` and descriptive error messages linked via `aria-describedby`.
- **Dynamic Updates**: Use `aria-live="polite"` for non-intrusive status updates (e.g., form submission confirmation, theme change, filter count).

---

## 6. Motion & User Preferences

- **Reduced Motion**: Wrap animations and smooth scrolling in `@media (prefers-reduced-motion: no-preference)` or disable them under `@media (prefers-reduced-motion: reduce)`.
- **Zoom & Reflow**: Ensure the layout remains usable and free of horizontal scrolling at **200%–400% browser zoom** (minimum `320px` viewport width).

---

## 7. Testing Checklist

Before shipping changes:
1. **Keyboard Pass**: Navigate the entire page using only `Tab`, `Shift+Tab`, `Enter`, `Space`, and `Escape`.
2. **Automated Audit**: Run Lighthouse Accessibility and/or axe DevTools (target score: 100 / 0 critical violations).
3. **Zoom & Contrast**: Verify 200% zoom reflow and check both light and dark mode contrast ratios.
4. **Screen Reader Spot-Check**: Verify headings, landmarks, links, and form labels using VoiceOver, NVDA, or Narrator.
