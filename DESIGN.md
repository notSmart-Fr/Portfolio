# Design System & Guidelines

This document defines the visual design principles, layout structure, typography, color system, and component standards for the portfolio.

---

## 1. Design Principles

- **Clarity First**: Content (projects, case studies, writing, and contact info) takes precedence over decorative UI. Every visual element should serve a clear purpose.
- **Scannable Hierarchy**: Visitors—especially recruiters and hiring managers—often skim in 15–30 seconds. Use strong typographic contrast, concise summaries, and clear visual grouping.
- **Consistent Rhythm**: Maintain predictable spacing, alignment, and proportions across all pages and breakpoints.
- **Performance as Design**: Fast page loads, minimal layout shift (CLS), and responsive interactions are core to perceived quality.
- **Progressive Enhancement**: Core content and navigation must work without heavy client-side JavaScript.

---

## 2. Layout & Grid

- **Max Content Width**: Constrain reading and main content containers (e.g., `65ch–75ch` for prose, `1100px–1280px` for multi-column grids) so lines remain comfortable to read.
- **Spacing Scale**: Use a consistent 4px / 8px base spacing scale (`4, 8, 12, 16, 24, 32, 48, 64, 96px`) via CSS custom properties.
- **Responsive Breakpoints**:
  - Mobile-first base styles (`< 640px`)
  - Tablet (`>= 768px`)
  - Desktop (`>= 1024px`)
  - Wide (`>= 1280px`)
- **Whitespace**: Generous vertical breathing room between sections (`64px–96px` on desktop, `40px–56px` on mobile) to separate distinct ideas cleanly.

---

## 3. Typography

- **Font Pairing**:
  - **Headings**: Clean geometric or humanist sans-serif (or expressive display face) with tight tracking (`-0.02em` to `-0.03em`) and strong weight contrast.
  - **Body**: Highly legible sans-serif or serif at `16px–18px` (`1rem–1.125rem`) with `1.6–1.75` line-height.
  - **Monospace**: Used for code snippets, technical tags, dates, or metadata (`0.875rem`).
- **Fluid Type Scale**: Use `clamp()` or responsive steps so headings scale smoothly between mobile and desktop without jarring jumps.
- **Line Length**: Keep prose blocks between `55` and `75` characters per line.

---

## 4. Color System

Define semantic tokens (via CSS custom properties) rather than hardcoding hex values:

- **Surface Tokens**: `--bg-primary`, `--bg-secondary`, `--bg-elevated`
- **Text Tokens**: `--text-primary`, `--text-secondary`, `--text-muted`
- **Brand / Accent Tokens**: `--accent-primary`, `--accent-hover`, `--accent-subtle`
- **Border & Divider Tokens**: `--border-subtle`, `--border-strong`
- **Semantic Status**: `--status-success`, `--status-warning`, `--status-error`

### Dark & Light Mode
- Support `prefers-color-scheme` by default, and optionally provide a persistent manual theme toggle.
- Avoid pure `#000000` or `#FFFFFF` for large surfaces; use slightly softened neutrals (e.g., `#0B0D10` / `#FAFAFA`) to reduce eye strain.
- Ensure all color pairs meet WCAG AA contrast requirements (see [ACCESSIBILITY.md](./ACCESSIBILITY.md)).

---

## 5. Portfolio-Specific Components

### Hero Section
- Clear name/role statement and concise value proposition (1–2 sentences).
- Primary call-to-action (e.g., "View Projects" or "Get in Touch") and secondary action (e.g., Resume/GitHub).

### Project Cards & Case Studies
- **Card**: Thumbnail/preview image (with consistent aspect ratio, e.g., `16:10` or `16:9`), title, 1–2 line summary, role/year, and key tech/skills tags.
- **Case Study Page**:
  - Context & Problem Statement
  - Role, Timeline, and Constraints
  - Process / Architecture / Key Decisions
  - Outcome / Impact (metrics or concrete results)
  - Live Demo & Source links

### Navigation & Footer
- **Header**: Minimal top bar with logo/name, 3–5 primary links (Projects, About, Writing/Blog, Contact), and theme toggle if applicable.
- **Footer**: Copyright, social/professional links (GitHub, LinkedIn, Email), and optional RSS/colophon.

---

## 6. Imagery & Media

- **Aspect Ratios**: Enforce explicit `width` and `height` (or CSS `aspect-ratio`) on all images and embeds to prevent Cumulative Layout Shift (CLS).
- **Modern Formats**: Serve WebP/AVIF with fallbacks; use responsive `srcset` and `sizes`.
- **Lazy Loading**: Apply `loading="lazy"` to below-the-fold images; keep above-the-fold hero media eager (`fetchpriority="high"`).

---

## 7. Motion & Micro-interactions

- Keep transitions subtle and fast (`150ms–250ms`, `ease-out`).
- Animate only GPU-composited properties (`transform`, `opacity`) to maintain 60fps.
- Always respect `@media (prefers-reduced-motion: reduce)` by disabling or minimizing non-essential animations.
