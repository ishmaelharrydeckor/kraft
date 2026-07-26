# Master Design System — KRAFT Studio One-Pager

This document defines the core styling, typography, spacing, depth, and motion guidelines for the KRAFT Studio one-pager portfolio piece.

---

## 1. Aesthetic Direction
- **Vibe**: High-fidelity, ultra-minimal, Vercel-inspired engineering aesthetics.
- **Inspiration**: Clean lines, expansive matte paper surfaces, strict grid structures.
- **Theme Paradigm**: Deep Dark Mode with technical high contrast.

---

## 2. Color Palette (Electric Blue)
Designed specifically for a sleek dark mode with one deliberate, restrained electric blue accent color.

| Token | CSS Variable | Hex Value | Purpose |
| :--- | :--- | :--- | :--- |
| **Background (Base)** | `--background` | `#030303` (Pure pitch black) | Page background |
| **Background (Surface)**| `--surface` | `#09090b` (Card / Section Surface) | Cards, inputs, sections |
| **Background (Muted)**  | `--surface-muted` | `#18181b` | Borders, subtle highlights |
| **Foreground (Primary)**| `--foreground` | `#ffffff` (Pure white) | Primary headlines, body copy |
| **Foreground (Muted)**  | `--foreground-muted`| `#a1a1aa` (Zinc-400) | Sub-headlines, descriptions |
| **Accent (Primary)**    | `--accent` | `#0066ff` (Electric Blue) | Interactive focus, CTAs, tags |
| **Accent (Glow)**       | `--accent-glow` | `rgba(0, 102, 255, 0.12)` | Glowing highlights, soft borders |

---

## 3. Typography
- **Headlines / Display**: Plus Jakarta Sans
  - *Rules*: Tight letter-spacing (`tracking-tight` or `-0.03em`) on large headlines. Significant jumps between sizes.
- **Body / Interface**: Inter
  - *Rules*: Highly legible, standard tracking, neutral zinc/grey coloring.

```css
/* Typography variables */
--font-display: var(--font-display), sans-serif;
--font-sans: var(--font-sans), sans-serif;
```

---

## 4. Spacing & Layout
- **Whitespace**: Generous and deliberate. Sections have double the default padding.
  - Desktop sections: `py-36` or `py-48` (144px - 192px).
  - Mobile sections: `py-24` (96px).
- **Grid Layouts**:
  - Tight grid of 3 offerings/projects: 3-column desktop (`grid-cols-3`), 1-column mobile (`grid-cols-1`). Gap size: `gap-12` (48px).

---

## 5. Depth, Borders & Glassmorphism
- **Borders**: Avoid default heavy shadows. Use subtle 1px borders for structure.
  - Card borders: `border border-zinc-900 hover:border-blue-500/20 transition-all duration-300`
- **Glassmorphism**: Use backdrop-blur (`backdrop-blur-md bg-black/60`) strictly for the main navigation header and the CTA hero overlay. Keep other surfaces solid for high contrast.

---

## 6. Motion & Interaction Guidelines
- **Scroll Animations**: GSAP ScrollTrigger.
  - *Entry*: Subtle fade-ups of 8px to 16px. Never use large slide transitions.
  - *Stagger*: Lists and grids must stagger entry by `50ms` per item.
- **Hover States**: Every interactive element needs a micro-interaction.
  - Buttons: Subtle scaling (`hover:scale-[1.02] hover:shadow-[0_0_20px_rgba(0,102,255,0.12)]`).
  - Cards: Soft border color shift.
- **Signature Interactive Moment**:
  - A React Three Fiber (R3F) interactive floating 3D glass torus in the hero section, responding to mouse position (displacement) and scroll.

---

## 7. Tailwind CSS v4 Theme Integration
To hook this system into Tailwind v4, add these variable assignments to `src/app/globals.css`:

```css
@theme {
  --color-background: #030303;
  --color-surface: #09090b;
  --color-surface-muted: #18181b;
  --color-foreground: #ffffff;
  --color-foreground-muted: #a1a1aa;
  
  --color-accent: #0066ff;
  --color-accent-glow: rgba(0, 102, 255, 0.12);
  
  --font-sans: var(--font-sans), sans-serif;
  --font-display: var(--font-display), sans-serif;
}
```
