# Design System Specification: The Curated Workspace

## 1. Overview & Creative North Star
This design system moves beyond the utility of a standard HR tool to create a "High-End Editorial" experience for the modern employee. The Creative North Star is **The Digital Curator**. 

In most enterprise portals, information is trapped in rigid boxes and heavy borders. This system breaks the "template" look by treating the UI as a series of sophisticated, layered surfaces. We utilize intentional white space, high-contrast typography scales, and a "No-Line" philosophy to create a workspace that feels breathing and organic rather than mechanical. The goal is to provide a sense of calm authority and premium clarity.

---

## 2. Colors & Tonal Depth
The palette is anchored by a vibrant Indigo (`primary`) and a sophisticated Teal (`secondary`). However, the soul of the system lies in its neutral "Surface" tokens, which define the architecture of the portal without the need for structural lines.

### The "No-Line" Rule
Designers are strictly prohibited from using 1px solid borders to section off content. Boundaries must be defined solely through:
- **Background Color Shifts:** Placing a `surface-container-low` element against a `surface` background.
- **Tonal Transitions:** Using depth and spacing to signal the end of one context and the start of another.

### Surface Hierarchy & Nesting
Treat the UI as a physical stack of fine paper or frosted glass.
- **Base Layer:** `surface` (#f7fafc).
- **Secondary Layout Layer:** `surface-container-low` (#f1f4f6) for sidebar or background groupings.
- **Component Layer:** `surface-container-lowest` (#ffffff) for primary cards and content areas.
- **Interaction Layer:** `surface-container-high` (#e5e9eb) for hover states or active selections.

### The "Glass & Gradient" Rule
To elevate the experience from "standard" to "premium," floating elements (modals, dropdowns) should utilize **Glassmorphism**.
- **Implementation:** Use a semi-transparent `surface` color with a `backdrop-filter: blur(20px)`.
- **Signature Textures:** Apply a subtle linear gradient from `primary` (#1b31e7) to `primary-container` (#3e51ff) on main CTAs and hero headers. This adds "visual soul" and depth that a flat hex code cannot achieve.

---

## 3. Typography: The Editorial Contrast
We use a dual-font strategy to balance high-end personality with extreme readability.

*   **Display & Headlines (Manrope):** Chosen for its geometric, modern structure. Large headings (`display-lg` to `headline-sm`) should feel like an editorial magazine—bold, spacious, and authoritative.
*   **Body & Labels (Inter):** The workhorse. `body-md` and `body-sm` provide maximum legibility for data-heavy employee records and policy documents.

**Typography as Brand:**
Use `headline-lg` with tight letter-spacing for page titles to create a "Signature" look. Contrast this with `label-md` in all-caps with increased letter-spacing for status indicators to create a hierarchy that feels intentional and designed.

---

## 4. Elevation & Depth
Hierarchy is achieved through **Tonal Layering** rather than traditional drop shadows.

*   **The Layering Principle:** Instead of adding a shadow to a card, place a `surface-container-lowest` card on top of a `surface-container-low` background. The subtle shift in hex value creates a soft, natural lift.
*   **Ambient Shadows:** For elements that must "float" (e.g., active notifications), use a diffused shadow: `box-shadow: 0 12px 40px rgba(24, 28, 30, 0.06)`. The shadow color is a low-opacity version of `on-surface` (#181c1e) to mimic natural light.
*   **The "Ghost Border" Fallback:** If a container requires definition against a similar background, use a "Ghost Border": `outline-variant` (#c5c5d9) at 20% opacity. Never use 100% opaque borders.

---

## 5. Components

### Buttons
- **Primary:** Gradient fill (`primary` to `primary-container`), `on-primary` text, `xl` (0.75rem) roundedness.
- **Secondary:** `secondary-container` fill with `on-secondary-container` text.
- **Tertiary:** No background; `primary` text with a `surface-container-high` background only on hover.

### Cards & Lists
- **Rule:** Forbid divider lines.
- **Cards:** Use `surface-container-lowest` with `xl` rounding. Separate grouped content using 24px–32px of vertical white space.
- **Lists:** Differentiate rows using alternating `surface-container-low` backgrounds or a 4px `primary` left-border on the active item only.

### Data Tables
- **Header:** `surface-container-low` background, `label-md` typography.
- **Rows:** `surface` background. Use `body-md` for data.
- **Separation:** Use a subtle `surface-variant` background shift on hover rather than horizontal lines.

### Status Badges
- Use `tertiary-container` (#506d7b) for neutral statuses and `secondary-fixed` (#93f2f2) for "active" or "success" states. Badges must use `full` rounding (pill-shaped) and `label-sm` font.

### Input Fields
- Use `surface-container-lowest` with a `ghost-border` (20% `outline-variant`). On focus, the border transitions to a 2px `primary` stroke. Helper text should always use `label-md` in `on-surface-variant`.

---

## 6. Do’s and Don’ts

### Do
- **Do** embrace asymmetry. Align a large `display-md` headline to the left with significant white space to the right to create an editorial feel.
- **Do** use `surface-container` tiers to create depth. A profile section might be `surface-container-low`, while the individual data cards inside it are `surface-container-lowest`.
- **Do** ensure all text/background combinations meet WCAG AA contrast ratios, especially in Dark Mode where `on-surface` must remain crisp against `surface-dim`.

### Don’t
- **Don't** use 1px solid borders to separate sections. It clutters the UI and feels like a legacy application.
- **Don't** use pure black (#000000) for shadows or text. Use `on-surface` (#181c1e) to maintain a premium, soft-touch aesthetic.
- **Don't** cram information. If a page feels full, increase the padding values from the `xl` scale. The "Digital Curator" aesthetic requires room to breathe.