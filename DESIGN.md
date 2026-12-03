---
name: "Tony Shaker Career Coaching"
description: "A warm, candid editorial system for practical career and leadership coaching."
colors:
  pine: "#375e47"
  moss: "#768d63"
  sage: "#a7b88f"
  amber: "#e0a84a"
  terracotta: "#c86f4d"
  clay: "#b95d46"
  rust: "#a64b3a"
  sunflower: "#f2c15d"
  sky: "#9fc5d8"
  lilac: "#bda7d9"
  berry: "#8d4c5f"
  sand: "#efe1d1"
  cream: "#faf5ee"
  dusk: "#2b2a27"
  olive: "#586e4a"
  coral: "#ef7a5a"
  forest: "#1d352d"
  action: "#d77b4a"
  action-hover: "#c96d4d"
  warm-card: "#f8f2e9"
  warm-border: "#d8c4a7"
typography:
  display:
    fontFamily: "Cormorant Garamond, Georgia, serif"
    fontSize: "clamp(3rem, 6vw, 4.5rem)"
    fontWeight: 600
    lineHeight: 0.95
    letterSpacing: "-0.04em"
  headline:
    fontFamily: "Cormorant Garamond, Georgia, serif"
    fontSize: "clamp(2.25rem, 4vw, 3.75rem)"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "-0.04em"
  title:
    fontFamily: "Cormorant Garamond, Georgia, serif"
    fontSize: "2rem"
    fontWeight: 600
    lineHeight: 1.1
  body:
    fontFamily: "Inter, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.7
  label:
    fontFamily: "Inter, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "0.28em"
rounded:
  sm: "16px"
  md: "24px"
  lg: "28px"
  xl: "30px"
  pill: "9999px"
spacing:
  xs: "8px"
  sm: "16px"
  md: "24px"
  lg: "32px"
  xl: "48px"
  section-mobile: "80px"
  section-desktop: "112px"
components:
  button-primary:
    backgroundColor: "{colors.action}"
    textColor: "#ffffff"
    rounded: "{rounded.pill}"
    padding: "14px 28px"
  button-primary-hover:
    backgroundColor: "{colors.action-hover}"
    textColor: "#ffffff"
    rounded: "{rounded.pill}"
  button-secondary:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.dusk}"
    rounded: "{rounded.pill}"
    padding: "10px 20px"
  card-warm:
    backgroundColor: "{colors.warm-card}"
    textColor: "{colors.dusk}"
    rounded: "{rounded.xl}"
    padding: "32px"
  card-pine:
    backgroundColor: "{colors.pine}"
    textColor: "#ffffff"
    rounded: "{rounded.lg}"
    padding: "32px"
  nav-control:
    backgroundColor: "transparent"
    textColor: "#ffffff"
    rounded: "{rounded.pill}"
---

# Design System: Tony Shaker Career Coaching

## Overview

**Creative North Star: "Ted Lasso with a Field Guide"**

This system should feel like a coach who cares deeply about helping people become their best selves, on and off the field. It is warm, candid, grounded, experiential, and practical. The visual language mixes editorial confidence with the openness of a coach's notebook: human portraits and lived experience lead, while clear structure makes difficult decisions easier to navigate.

The palette is forest and hearth: forest greens establish trust and steadiness, cream and sand create hospitality, and terracotta adds purposeful warmth at moments of action. Soft geometry, generous cards, and visible breathing room make the system feel approachable rather than institutional.

**Key Characteristics:**
- Warm editorial typography paired with direct, readable interface copy
- Pine, cream, sand, and terracotta as the dominant emotional palette
- Generous rounded panels that remain spacious and conversational
- Soft ambient elevation used for physical, tactile hierarchy
- Clear calls to action without hype, urgency, or metric theater

This design is explicitly not corporate coldness, luxury minimalism, or startup hyperbole. It should feel deeply human, principled, compassionate, and practical.

## Colors

The palette is led by deep green and warm natural surfaces, with terracotta and sunlit accents reserved for emphasis and action.

### Primary
- **Steady Pine** (`#375e47`): The brand's primary structural color for navigation, major panels, dark section anchors, icons, and buttons.
- **Deep Forest** (`#1d352d`): A darker alternate for deepest surfaces and maximum contrast.
- **Terracotta Hearth** (`#c86f4d`): The primary warm accent; currently used for highlights, icons, and considered calls to action.
- **Consultation Orange** (`#d77b4a`): The dominant action color for free-consult and bottom-CTA surfaces.

### Secondary
- **Moss** (`#768d63`): Organic secondary green for process and soft supporting surfaces.
- **Sage** (`#a7b88f`): Muted botanical accent for quieter sections and status-like color blocks.
- **Amber** (`#e0a84a`): Warm golden emphasis used sparingly.
- **Sky** (`#9fc5d8`): Cool secondary color for distinction and visual relief.
- **Coral** (`#ef7a5a`): Expressive warm accent for secondary moments.

### Neutral
- **Warm Sand** (`#efe1d1`): The primary page background across the interior routes.
- **Porcelain Cream** (`#faf5ee`): Clean light surface and navigation/portrait contrast.
- **Warm Card** (`#f8f2e9`): The default card and editorial panel surface.
- **Dusk Charcoal** (`#2b2a27`): Primary text and the darkest neutral section background.
- **Warm Border** (`#d8c4a7`): The recurring hairline and boundary tone for warm cards.

### Named Rules
**The Warmth Rule.** Cream, sand, and warm card surfaces carry most of the canvas. Pure white is used for functional contrast, not as a default page field.

**The One-Action Rule.** Terracotta and consultation orange are action and emphasis colors. They should not become competing headline gradients or all-purpose accent colors.

## Typography

**Display Font:** Cormorant Garamond (with Georgia and serif fallbacks)

**Body Font:** Inter (with sans-serif fallback)

**Character:** Cormorant Garamond gives the experience an editorial, human, and thoughtful voice. Inter provides directness, clarity, and practical legibility for navigation, calls to action, and longer interface copy.

### Hierarchy
- **Display** (`600`, `clamp(3rem, 6vw, 4.5rem)`, `line-height 0.95`): Hero and major declaration headings.
- **Headline** (`600`, `clamp(2.25rem, 4vw, 3.75rem)`, `line-height 1`): Section headlines and decisive page titles.
- **Title** (`600`, `2rem`, `line-height 1.1`): Card titles, journey steps, and service names.
- **Body** (`400`, `1.125rem`, `line-height 1.7`): Primary reading copy, kept within approximately 65–75 characters where practical.
- **Label** (`600`, `0.75rem`, `letter-spacing 0.28em`): Uppercase context labels and concise navigation emphasis.

### Named Rules
**The Human Scale Rule.** Display type should feel personal and assured, never oversized for spectacle. Desktop display copy should remain below 6rem.

**The Tight-and-Open Rule.** Editorial headings use strong negative tracking and tight line height, while body copy gets generous line height and clear paragraph separation.

## Layout

The system uses a centered, responsive max-width of 1280px for the homepage and 1024px for service, company, pricing, and legal pages. Section padding is 80px vertically on mobile and 112px on desktop, with 20–48px of horizontal page padding depending on breakpoint.

Content is built from simple top-level sequences: a full-bleed hero or warm editorial header, then generous reading sections, restrained grids, and a high-contrast closing CTA. The homepage uses asymmetric layouts for the bio and feature storytelling; cards use 2-column and 3-column grids without turning every section into a uniform dashboard.

Mobile stacks grids, keeps action groups full-width where needed, and prioritizes fixed information order over ornamental rearrangement. Sticky media is reserved for desktop editorial layouts where it supports the story.

### Named Rules
**The Breathing-Room Rule.** Separate major sections with at least 80px vertically. Separate tight groups from their surrounding section with 32px or more.

**The Reading Rule.** Long-form prose uses comfortable measure and a clear hierarchy rather than compressed columns or dense sidebars.

## Elevation & Depth

Depth is softly lifted and tactile rather than flat or dramatic. Warm editorial cards use broad, low-contrast shadows to feel like physical surfaces on the page. Tonal fields, borders, and backdrop blur provide lighter depth within navigation and image-led areas.

### Shadow Vocabulary
- **Warm Card** (`0 25px 60px rgba(43,42,39,0.15)`): Default major card and panel elevation.
- **Small Lift** (`0 10px 25px rgba(43,42,39,0.10)`): Compact surfaces and emphasized controls.
- **Action Lift** (`0 10px 25px rgba(215,123,74,0.30)`): Terracotta consultation controls; paired with a small upward hover movement.

### Named Rules
**The Soft-Lift Rule.** Shadows should feel ambient and natural. Avoid hard offset shadows, heavy glows, and decorative multi-shadow stacks.

## Shapes

The form language is open and gently rounded. Editorial cards commonly use 28px–34px corners, compact panels use 24px–30px corners, and controls use 16px corners or fully rounded pills. Circular forms identify the coach's portrait, numbered process steps, icons, and progress dots.

Warm cards use hairline borders in `#d8c4a7` or `#e7dfd6` rather than heavy strokes. Dark pine containers remain broad and calm, usually with 28px–34px corners. Pills are reserved for navigation, labels, and clear CTAs rather than every data point.

## Components

### Buttons
- **Primary:** Consultation orange (`#d77b4a`), white text, pill radius, 14px vertical and 28px horizontal padding.
- **Hover:** Shift to `#c96d4d`, lift by 2px, and retain the warm action shadow.
- **Secondary:** White or cream, pine text, pill or 16px radius, fine border where needed.
- **Ghost / Utility:** No heavy fill; use text, underline, or transparent dark/white surface with a clear focus ring.

### Cards / Containers
- **Warm Card:** `#f8f2e9` surface, `#d8c4a7` border, 30px radius, 32px internal padding, and warm ambient shadow.
- **Pine Card:** `#375e47` surface, white text, 28px–34px radius, and the same warm shadow vocabulary.
- **Compact Card:** 24px–28px radius, 28px padding, tonal cream, sage, sky, gold, or clay surface as context requires.

### Navigation
- The desktop header is restrained and horizontal, with pine or transparent textured backgrounds depending on page context.
- Active links use sunflower or text weight to establish state without color-heavy UI.
- Mobile navigation becomes a readable pine dropdown with generous row spacing and a clearly separated consultation CTA.
- Keyboard focus uses visible sunflower or pine rings, with sufficient offset and contrast.

### FAQ Disclosure
- FAQ rows use large Cormorant Garamond titles, a fine warm border, and open state indicated through content and an icon rather than a heavy fill.
- Copy remains in Inter for legibility and stays comfortably readable on narrow screens.

### Process / Journey
- Process moments are presented as open steps or 2-column/4-column cards rather than a decorative dashboard timeline.
- Number circles, when used, carry a soft warm or botanical fill and remain subordinate to the card title.

## Do's and Don'ts

- **Do** preserve Cormorant Garamond for display voice and Inter for reading and controls.
- **Do** use warm card surfaces and pine anchors as the primary visual rhythm.
- **Do** give major sections at least 80px of vertical separation and generous internal padding.
- **Do** use soft rounded panels for content; reserve pill controls for actions and compact labels.
- **Do** keep contrast, focus rings, and touch targets explicit in every state.
- **Don't** introduce corporate coldness through sterile grids, abstract SaaS dashboards, or clinical blue-gray surfaces.
- **Don't** use luxury minimalism to strip away warmth, approachability, or useful context.
- **Don't** use startup hyperbole, metric theater, urgent countdown language, or glossy gradient effects.
- **Don't** add glossy glass, heavy blur, hard offset shadows, or giant decorative gradients.
- **Don't** scatter multiple accent colors across a single section; let one warm or botanical role lead.
- **Don't** replace the existing face pairing with a costume monospace or system display font.
- **Don't** turn every section into an equally sized card grid. Use varied content shapes when the story calls for it.
