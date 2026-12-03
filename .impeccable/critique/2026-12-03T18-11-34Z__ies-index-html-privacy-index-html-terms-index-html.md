---
target: index.html, pricing/index.html, companies/index.html, privacy/index.html, terms/index.html
total_score: 24
max_score: 32
na_heuristics: 7,10
p0_count: 4
p1_count: 12
target_identity: "file:/Users/anthonypaulshaker/Desktop/website/index.html pricing/index.html companies/index.html privacy/index.html terms/index.html"
timestamp: 2026-12-03T18-11-34Z
slug: ies-index-html-privacy-index-html-terms-index-html
---
# Critique: index.html, pricing/index.html, companies/index.html, privacy/index.html, and terms/index.html

## Design Specificity Verdict

The strongest current voice is concentrated in the homepage's About Tony, My Approach, and Let's Talk sections. Much of the supporting UI and copy has become familiar SaaS/coaching-template language and repeated warm-card scaffolding. The system is coherent, but its repeated rounded containers, pills, shadows, and icon-led grids reduce specificity across every route.

Deterministic scan: the bundled detector reports low-contrast and flat-type-hierarchy findings, but static parsing appears to produce false positives where `text-dusk` is placed on a matching `bg-dusk` class context or where Tailwind responsive classes cannot be resolved. It also reports cream/beige backgrounds on interior pages and type-scale drift. These findings agree with the broader concern that the surface is over-standardized, though not every contrast finding is reliable from source alone.

No browser visualization was available in this run, so no live overlay or rendered browser evidence is claimed.

## Priority Issues by Page

### index.html

P0/P1:
- The process section uses a numbered 01–04 template and equal-step cards. This is generic and makes a lived, nonlinear coaching process look like a corporate capability diagram. Replace the sequence with a more editorial, asymmetrical narrative or one strong typographic chain.
- The services, testimonials, process, and contact sections repeatedly use rounded cards with icons, shadows, and matching internal spacing. The page feels assembled from a component library instead of designed around Tony's actual story.
- Pill CTAs are overused, including navigation, hero actions, and bottom actions. Replace most with flatter, more direct rectangular or text-led actions; reserve a strong pill for the single primary booking path.
- Hover bounces and heavy warm-card shadows add dated interaction and decoration. Remove bounces and most card shadows; use clean borders, tonal shifts, and a subtle 150–200ms color/underline state.
- The strongest personal copy is diluted by repeated eyebrow labels and interchangeable marketing headings. Keep the direct About, Approach, and Let's Talk copy, but remove generic label stack and let stronger sentences carry hierarchy.

P2:
- “Career coaching backed by experience,” “The Journey,” and “Mastering Your Role” are competent but less specific than Tony's exact voice. Rewrite as lived, decision-oriented statements rather than broad category labels.

### pricing/index.html

P0/P1:
- The two-card pricing grid is a standard SaaS comparison pattern. The most important differences are commitment, price, and fit—not icon/card parity. Present the packages as one direct editorial list or split decision rows with a clearly differentiated core option.
- Repeated FAQ accordions inside uniformly rounded cards create a second card grid. Use one continuous ruled FAQ list with minimal containers and clearer open/closed state.
- “Real, lasting traction,” “bounded, high-stakes decisions,” “many clients,” and “default path” marketing copy reads more polished than personal. Rewrite in Tony's direct, specific voice with concrete situations and tradeoffs.
- The highlighted package uses a full pine card plus a white shadowed CTA, creating another heavy visual block. Simplify the emphasis with a border, inset marker, or pine text rather than full-height color/shadow treatment.
- Several warm rounded add-on and sponsorship panels repeat the same container pattern. Turn these into compact editorial callouts or one ruled section with actions aligned to the text.

P2:
- Several button and eyebrow labels can be more direct, e.g. “Fits L&D stipends” can say exactly who and when the package applies.

### companies/index.html

P0/P1:
- The three-pillar cards duplicate the homepage service-card pattern and have equal visual weight. Use a prose-led explanation or three distinct editorial moments rather than another icon-plus-heading-plus-copy grid.
- “High-leverage moments” and “high-potential talent,” “real-world challenges,” “sustainable momentum,” and “cross-functional alignment” are corporate or coaching clichés. Replace with explicit leader situations: stepping into management, handling a difficult conversation, setting priorities, managing up, or preparing for more scope.
- The main warm card plus nested 2×2 bullet section and three additional cards is too much same-shaped containment. Remove at least one layer and give the strongest buyer concerns a direct sequence or comparison.
- The company CTA is a large rounded pine block with three uniformly styled contact controls. Keep one main email or consultation action visually dominant and demote LinkedIn to a small text link.
- The page uses pill-like headers and repeated uppercase labels. Keep only factual labels and remove copy such as “Start the conversation” when the actual action is clearer.

P2:
- The Scouting Report and Sponsor Alignment copy is operational but abstract. Concrete examples of what Tony asks, reports, and aligns would make the offer feel lived and credible.

### privacy/index.html

P1:
- The single large 30px rounded shadowed legal card is a dated, over-contained treatment for dense legal text. Use a simple document layout with rules and section headings rather than a card holding the entire policy.
- Numbered legal headings are necessary section structure, not generic decorative step cards. Keep them, but style them as document hierarchy, not like coaching process steps.
- The opening and analytics language is necessary legal copy, but phrases such as “understand how visitors interact,” “improve its clarity and usability,” and “to deliver coaching smoothly” can be shorter and more direct.
- The page is visually inconsistent with a person-led brand because it uses a compact marketing-card layout for legal documentation. Preserve warmth in typography and links, but remove the oversized panel and shadow.

P2:
- Add a visible concise summary for visitors who need to understand data and opt-out choices quickly.

### terms/index.html

P1:
- The full-page legal card and heavy radius repeat the privacy page's dated panel treatment. A flat, ruled document layout would be more readable and less interchangeable.
- Long, semicolon-heavy paragraphs are difficult to scan. Break terms into concise subsections and separate must-know notices even if the underlying legal content stays intact.
- “Professional development purposes only,” “third-party employers,” “supplementary terms,” and “arising out of” are legally necessary but feel like template copy rather than Tony's voice. Tighten only where meaning permits without changing legal commitments.
- The numbered section headings create a clear hierarchy. Avoid additional cards, icons, or rounded containers around them.

P2:
- Pair the final contact block with plain text rather than another inset marketing-style section.

## Overall Priority

1. Remove the dated pill/shadow/bounce layer across all pages.
2. Replace the repeated card and 01–04 templates with editorial sequences, ruled lists, and asymmetrical layouts.
3. Rewrite obvious AI/coaching clichés to Tony's direct, specific, first-person voice, especially on company and pricing pages.
4. Treat privacy and terms as readable documents, not marketing cards.

## Deterministic Findings

The scan found warnings across all routes for low contrast, flat type hierarchy, cream backgrounds, off-ramp font sizes, and crushed padding. The low-contrast findings are not reliable enough to treat as confirmed without rendered browser testing; flat hierarchy, cream-palette repetition, and card/padding patterns are visible source-level concerns.
