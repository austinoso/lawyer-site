# Vega & Associates — Design System & Decisions

> Living document. Updated as we iterate on the design.

---

## Purpose

This is a demo/portfolio site for selling web design services to immigration lawyers. It must look like a **$10k+ agency-built site** — trustworthy, authoritative, and premium — not a template.

---

## Design Principles

1. **Authority over decoration** — No ornamental elements for their own sake. Every visual choice should signal competence and confidence.
2. **Squared, not rounded** — Sharp corners on buttons, CTAs, icon boxes. Rounds feel friendly/casual; squares feel institutional and commanding.
3. **Left-aligned hierarchy** — Text defaults to left-alignment. Centered text is reserved sparingly (testimonials, footer notices). Left-aligned signals editorial authority.
4. **Typography does the work** — Large serif headlines (Cormorant Garamond) carry the visual weight. Decorative elements are minimal.
5. **Visible imagery** — Background photos should be clearly visible, not buried under heavy overlays. Use directional gradients to protect text while revealing the image.
6. **No template patterns** — Avoid: floating glass cards, ornamental gold lines, scroll indicators, diamond dividers, pill-shaped tags, numbered card grids.
7. **Static authority** — No float-up/slide-in scroll animations. Content fades in with opacity only. Authority is _present_, not arriving. Stagger delays kept short (80ms increments).

---

## Color Palette

| Token           | Hex       | Usage                             |
| --------------- | --------- | --------------------------------- |
| `navy-deep`     | `#070E18` | Hero background, darkest surfaces |
| `navy`          | `#0B1420` | Primary background                |
| `navy-surface`  | `#0F1D33` | Cards, elevated surfaces          |
| `navy-elevated` | `#152640` | Hover states on surfaces          |
| `gold`          | `#C4A265` | Primary accent, CTAs, highlights  |
| `gold-light`    | `#D4B97E` | Hover state for gold elements     |
| `gold-dark`     | `#A88B50` | Gold on light backgrounds         |
| `cream`         | `#FAF6EE` | Light section background          |
| `heading`       | `#F0EBE0` | Headline text on dark             |
| `body`          | `#C8C2B6` | Body copy on dark                 |
| `muted`         | `#6E7F96` | Secondary/label text              |
| `muted-light`   | `#8A98AB` | Service labels, tertiary text     |
| `dark-text`     | `#1A2234` | Headlines on light backgrounds    |
| `dark-muted`    | `#5A6478` | Body copy on light backgrounds    |

---

## Typography

| Role    | Font               | Weight  | Usage                      |
| ------- | ------------------ | ------- | -------------------------- |
| Heading | Cormorant Garamond | 300–700 | H1–H3, stats, blockquotes  |
| Body    | Plus Jakarta Sans  | 300–700 | Body copy, buttons, labels |

**Key sizing:**

- Hero H1: `clamp(3.2rem, 7vw, 6rem)`, leading `0.95`
- Section H2: `text-4xl lg:text-[3.4rem]`, leading `1.05`
- Body copy: `text-[0.9rem]` to `text-lg`, leading `1.625`–`1.75`
- Labels/tags: `text-[0.65rem]`–`text-[0.7rem]`, uppercase, tracked

---

## Component Patterns

### Buttons / CTAs

- **Primary**: Gold fill, dark text, no border-radius, uppercase, bold, tracked
- **Secondary**: Transparent with `border-white/15`, no border-radius, lighter weight
- **Arrow boxes**: `w-12 h-12` square, border only → gold fill on hover

### Section Headers

- Gold bar (`w-10 h-[2px]`) + uppercase label pattern for consistency
- Two-column header layout (title left, supporting copy right) when section needs context

### Practice Areas (Asymmetric Grid)

- Two-panel asymmetric layout: featured panel (7/12 width) + two stacked secondary panels (5/12)
- Featured panel is image-backed with gradient overlay, content pinned to bottom
- Secondary panels use `bg-navy-surface` with gold wash on hover
- All panels are squared (no border-radius), clickable links
- Service labels above title, arrow CTA at bottom
- Hover: title goes gold, subtle border highlights

### Stats (Hero)

- Inline with hero content, below CTAs
- Separated by `border-t border-white/[0.08]`
- Flex row with vertical dividers

---

## Sections — Current Status

| Section            | Status        | Notes                                                                                                                      |
| ------------------ | ------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Header**         | ✅ Updated    | Squared CTA button, clean nav, staggered mobile menu reveal                                                                |
| **Hero**           | ✅ Redesigned | Left-aligned, BG image visible, auto-height, no scroll indicator                                                           |
| **Practice Areas** | ✅ Redesigned | Asymmetric grid: image-backed featured + two stacked secondary panels                                                      |
| **Results**        | ✅ Redesigned | Editorial asymmetric: hero stat (2,400+) large, secondary stats stacked left, testimonial integrated right with quote mark |
| **About**          | ✅ Redesigned | Moved to cream background for rhythm. Credentials as editorial horizontal bar, not uniform card grid                       |
| **FAQ**            | ✅ Updated    | Squared toggle icons, tighter spacing (py-20 lg:py-24)                                                                     |
| **Contact**        | ✅ Updated    | Generous spacing (py-24 lg:py-36), squared inputs, gold glow focus states                                                  |
| **Footer**         | ✅ Updated    | Squared social icons, exclusivity notice integrated as left-aligned block at top                                           |
| **Mobile Bar**     | ✅ Updated    | Squared buttons, consistent with design system                                                                             |
| **Sub-pages**      | ✅ Updated    | All rounded buttons → squared, process step circles → squared                                                              |

---

## Remaining Design Debt

1. **Color hex refinement** — Palette direction approved, individual hex values may need further tuning for contrast and warmth.
2. **Contact form** — Consider adding label float animation on focus for premium feel.
3. **Mobile menu** — Stagger animation added, could be refined further with easing curves.
4. **Sub-page hero** — family-green-cards hero uses centered layout vs. homepage left-aligned. Consider aligning approaches.

---

## Section Rhythm / Pacing

The page now alternates dark → dark → light → light → dark → dark → dark to create two distinct "chapters":

- **Chapter 1** (Hero → Practice Areas): Dark, authoritative, the hook
- **Chapter 2** (Results → About): Light cream, warm relief, the proof
- **Chapter 3** (FAQ → Contact → Footer): Dark, directive, the close

Spacing varies intentionally:

- Practice Areas: `py-24 lg:py-32` (standard)
- Results: `py-20 lg:py-28` (tighter, same-chapter as About)
- About: `py-20 lg:py-28` (tighter, paired with Results)
- FAQ: `py-20 lg:py-24` (compact, transitional)
- Contact: `py-24 lg:py-36` (generous, final conversion section)
