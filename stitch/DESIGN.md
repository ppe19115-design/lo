# Design System Specification: The Academic Curator

## 1. Overview & Creative North Star
The Creative North Star for this design system is **"The Scholarly Social."** 

We are moving away from the rigid, sterile grids of traditional Learning Management Systems (LMS) and the chaotic energy of standard social media. Instead, we embrace an editorial layout that feels like a premium, modern campus. This system uses **intentional asymmetry** and **tonal layering** to create a sense of architectural depth. By overlapping elements and using extreme shifts in typographic scale, we transform a simple tutoring app into a high-end, curated educational experience. The goal is to make the user feel like they are entering a prestigious yet welcoming university library lounge.

---

## 2. Colors: Tonal Depth & The "No-Line" Rule

The palette is anchored in authoritative Navy and warm, encouraging Amber. However, the sophistication lies in how these colors are layered rather than how they are outlined.

### The "No-Line" Rule
**Explicit Instruction:** Do not use 1px solid borders to section content. Boundaries must be defined solely through background color shifts. For example, a `surface-container-low` section should sit on a `surface` background to create a "zone" without a restrictive line.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. Use the surface-container tiers to define importance:
- **Base Layer:** `surface` (#f8f9fa) – The canvas for the entire experience.
- **Sectional Layer:** `surface-container-low` (#f3f4f5) – Use for secondary sidebars or background groupings.
- **Content Layer:** `surface-container-lowest` (#ffffff) – Use for primary cards and interaction areas to make them "pop" forward.

### The "Glass & Gradient" Rule
To avoid a "flat" or "generic" look:
- **Glassmorphism:** For floating navigation bars or modal overlays, use `surface` at 80% opacity with a `backdrop-blur` of 12px.
- **Signature Gradients:** For primary CTAs and hero headers, utilize a subtle linear gradient from `primary` (#000666) to `primary_container` (#1a237e). This adds a "soul" and professional polish that flat navy cannot achieve alone.

---

## 3. Typography: Editorial Authority

We use a dual-typeface system to balance academic prestige with modern accessibility.

*   **Display & Headlines:** **Plus Jakarta Sans.** This typeface offers a contemporary, geometric feel that breaks the "standard" mold. Use `display-lg` (3.5rem) for hero moments to create an editorial, magazine-like impact.
*   **Body & Labels:** **Inter.** Chosen for its mathematical precision and exceptional readability at small scales.

### Typographic Hierarchy
- **The Power Gap:** Create high contrast by pairing a `headline-lg` title with a `body-md` description. The "gap" in scale emphasizes the hierarchy and makes the information feel curated.
- **Tonal Type:** Use `on_surface_variant` (#454652) for body text to reduce eye strain, reserving `on_surface` (#191c1d) for high-importance headlines.

---

## 4. Elevation & Depth: Tonal Layering

Traditional shadows are often a crutch for poor layout. In this design system, we prioritize **Tonal Layering.**

*   **The Layering Principle:** Place a `surface-container-lowest` card on top of a `surface-container-low` background. This creates a natural "lift" through color value rather than structural lines.
*   **Ambient Shadows:** If an element must float (e.g., a "Start Tutoring" FAB), use an extra-diffused shadow: `box-shadow: 0 12px 32px rgba(0, 7, 103, 0.06)`. Note the 6% opacity and the navy tint—never use pure black or grey for shadows.
*   **The "Ghost Border" Fallback:** If accessibility requires a container edge, use a "Ghost Border": the `outline-variant` token (#c6c5d4) at 20% opacity. **100% opaque borders are strictly forbidden.**

---

## 5. Components: Bespoke Educational Primitives

### Buttons
- **Primary:** `primary` (#000666) background with a subtle gradient to `primary_container`. Roundedness: `md` (0.75rem).
- **Secondary (The Amber Highlight):** `secondary_container` (#ffbf00) background. This is our "soft amber" for high-conversion highlights.
- **Tertiary:** No background. Use `primary` text with a `surface-container-high` background on hover.

### Cards & Lists (The Divider-Free Approach)
- **Rule:** Forbid the use of divider lines. 
- **Execution:** Separate list items using `spacing-4` (1rem) of vertical white space or by alternating background tones between `surface-container-lowest` and `surface-container-low`.
- **Roundedness:** All cards must use `lg` (1rem) rounded corners to feel friendly and modern.

### Input Fields
- **Design:** Instead of a box, use a "Plinth" style. A `surface-container-high` background with a slightly darker `outline-variant` (20% opacity) bottom-only border. This mimics high-end stationery.

### Education-Specific Components
- **The "Knowledge Chip":** Use `secondary_fixed` (#ffdfa0) with `on_secondary_fixed` (#261a00) text for tags like "Mathematics" or "Verified Tutor."
- **Focus Sessions:** Use a `primary_container` full-bleed section with a backdrop-blur overlay to signify a "Deep Work" state.

---

## 6. Do’s and Don’ts

### Do
- **Do** use negative space aggressively. If a layout feels crowded, increase the spacing from `8` (2rem) to `12` (3rem).
- **Do** overlap elements. Let an icon or an image slightly break the boundary of its container to create a bespoke, non-templated feel.
- **Do** use icons as "Illustrative Anchors." A book or lightbulb icon should be large, using `primary_fixed` (#e0e0ff) as a circular backing.

### Don't
- **Don't** use 1px solid borders. It shatters the premium, editorial illusion.
- **Don't** use pure black (#000000) for text or shadows. It is too harsh for an "accessible" social vibe.
- **Don't** align everything to a strict vertical center. Use "Top-Weighted" alignment for a more professional, intentional look.