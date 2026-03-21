---
name: artlovers-presentation
description: "Use this skill for ArtLovers presentations, pitch decks, reports, and visual summaries. Triggers include: 'artlovers presentation', 'artlovers deck', 'artlovers slides', 'investor deck for artlovers'. Always combine with the pptx skill for .pptx output, the pdf skill for PDF output, and the frontend-design skill for HTML output. Read ALL relevant skill files before starting."
---

# ArtLovers Presentation Skill

## Dependencies — Read These First

Before writing any code, read the relevant output skill:

| Output format | Skill to read |
|---|---|
| `.pptx` (default) | `~/.claude/skills/pptx/SKILL.md` |
| HTML / interactive | `~/.claude/skills/frontend-design/SKILL.md` |
| PDF | `~/.claude/skills/pdf/SKILL.md` |

---

## Workflow

### 1. Clarify (before touching data or code)

Ask the user if not already specified:
- **Output format**: `.pptx` (default), HTML, or PDF?
- **Audience**: Investors, partners, internal team, public?
- **Key message**: What is the ONE thing this presentation must convey?
- **Approximate slide count**: 5–8 slides is a good default

### 2. Analyse Before Designing

Identify:
- The **3–5 key insights** worth putting on slides
- Which insights are best shown as **charts vs. numbers vs. text**
- Any **outliers or anomalies** worth calling out
- The **narrative arc**: what story does the data tell?

Do not skip this step. Bad slide decks happen when you go straight from data to design.

### 3. Plan the Slide Structure

Use this default structure as a starting point, adapting to the content:

| Slide | Purpose |
|---|---|
| 1 | Title + one-line summary or tagline |
| 2 | Context / why this matters |
| 3–5 | One insight per slide (chart or stat callout) |
| 6 | Summary / conclusions |
| 7 | (Optional) Next steps or call to action |

**Rules:**
- **One key insight per slide** — never more
- **Chart titles state the conclusion**, not the topic ("Revenue up 23% YoY" not "Revenue Chart")
- Every slide needs a **visual element**: chart, large stat, image, or icon grid
- No text-only slides

### 4. Generate the Output

Follow the appropriate skill for the chosen output format. For `.pptx` (default), follow `~/.claude/skills/pptx/SKILL.md` using `pptxgenjs`.

#### Charting Guidelines

For `.pptx`, use `pptxgenjs` chart types matched to the data:

| Data type | Chart type |
|---|---|
| Trend over time | Line chart |
| Category comparison | Bar or column chart |
| Part of a whole | Donut (not pie) |
| Two variables | Scatter |
| Single big number | Text callout — 72pt number, 14pt label below |

### 5. QA

Follow the QA process in the pptx skill. For presentations specifically, also check:
- Does each slide have exactly ONE clear takeaway?
- Do chart titles state conclusions, not just describe the chart?
- Is the colour palette consistent across all slides?
- Would someone understand the key message from the slide titles alone?

---

## Corporate Branding — ArtLovers

All presentations must follow the ArtLovers brand defined below. The logo SVG is at `brand/logo.svg` — read it and embed it in slide footers.

### About the Logo

The ArtLovers logo features "ART LOVERS" in dark charcoal text with colourful horizontal bar strips at top and bottom — a motif inspired by colour field painting. The bars use a vibrant palette of yellows, pinks, greens, corals, blues, and golds.

### Colour Palette

| Role | Colour | Hex | Usage |
|---|---|---|---|
| Primary / brand | Coral | `#F1675B` | Section backgrounds, header accents, primary emphasis |
| Secondary | Gold | `#E6B12A` | Stat callouts, key numbers, warm emphasis |
| Accent 1 | Soft teal | `#C0E2D9` | Light section backgrounds, cards, subtle accents |
| Accent 2 | Blue | `#50A8FF` | Links, secondary charts, highlights |
| Heading text | Dark charcoal | `#231F20` | Slide titles, bold headings |
| Body text | Dark grey | `#4A4A4A` | Paragraph text, descriptions |
| Supporting text | Medium grey | `#888888` | Subtitles, labels, captions |
| Background (light) | Warm cream | `#FBF9F6` | Content slide backgrounds |
| Background (dark) | Charcoal | `#1E1E2E` | Title slides, section dividers |

### Extended Palette (for charts needing 3+ series)

Draw additional colours from the logo bar motif in this order:

1. `#F1675B` Coral (primary)
2. `#E6B12A` Gold
3. `#50A8FF` Blue
4. `#81B893` Sage green
5. `#F58027` Orange
6. `#FFBEE` Pink
7. `#5B8380` Teal grey

### Typography

| Element | Font | Weight | Size |
|---|---|---|---|
| Slide title | Georgia | **Bold** | 28–36pt |
| Key stat number | Georgia | **Bold** | 60–72pt (gold `#E6B12A`) |
| Stat label | Calibri | Regular | 14–18pt |
| Body text | Calibri | Regular | 14–16pt |
| Bold emphasis | Calibri | **Bold** | Same as body |
| Footer text | Calibri | Regular | 10pt |

### Slide Layouts

**Title slide (slide 1):**
- Full dark background (`#1E1E2E`)
- Decorative colour bar strip across top edge (~6px height) using 5-6 colours from the palette side by side, echoing the logo motif
- Title: white, Georgia bold, 44–52pt
- Subtitle: coral (`#F1675B`) or muted (`#888888`), Calibri italic, 18–22pt
- Gold accent line below subtitle (1.5" wide, 3-4px)
- ArtLovers logo bottom-left, small (height ~25px)

**Section divider:**
- Full dark background (`#1E1E2E`) or coral (`#F1675B`) background
- Section title: white, Georgia bold, 36pt, centred
- Decorative colour bar strip at top edge
- Optional subtitle: white or cream, Calibri regular, 16pt

**Content slides:**
- Background: warm cream (`#FBF9F6`)
- Thin colour bar strip across top edge (4-6px) for brand continuity
- Title: top-left, dark charcoal (`#231F20`), Georgia bold, 28–32pt
- Content area: flexible layouts (see pptx skill for options)
- Stat callouts: number in gold (`#E6B12A`) Georgia bold 60–72pt, label below in `#888888` Calibri regular 14pt
- Body text: `#4A4A4A`, Calibri regular, 14–16pt. Bold key phrases for scannability
- Footer: ArtLovers logo left (height ~20px), optional context text right in `#888888` 10pt

**Closing slide:**
- Mirror title slide layout (dark background, decorative bars)
- "ArtLovers" in white Georgia bold
- Tagline or call-to-action in coral or muted text
- Contact details if appropriate

### The Colour Bar Motif

The signature ArtLovers visual element is a strip of adjacent coloured rectangles echoing the logo's top/bottom bars. Use this as a recurring motif:
- Top edge of every slide (thin, 4-6px on content slides, up to 8px on title/section slides)
- As a decorative separator between content sections
- Never as a background fill — always a thin strip

Example implementation (pptxgenjs):
```javascript
// Colour bar strip across top of slide
const barColors = ["F8EE46", "FFB1BE", "F1675B", "C0E2D9", "50A8FF", "E6B12A", "81B893"];
const barW = 10 / barColors.length;
barColors.forEach((color, i) => {
  slide.addShape(pres.shapes.RECTANGLE, {
    x: i * barW, y: 0, w: barW + 0.01, h: 0.06,
    fill: { color: color },
  });
});
```

### Brand Rules

- **Never use colours outside the palette** unless for chart series overflow (then use muted tints)
- **Chart colours**: Use coral as primary series, gold as secondary, blue as tertiary. Follow the extended palette order for additional series.
- **Logo**: Always include the ArtLovers logo on title, closing, and optionally content slide footers
- **Colour bar motif**: Include on every slide as a top-edge strip
- **Font pairing**: Georgia (headings) + Calibri (body) — do not mix other fonts
- **No "CONFIDENTIAL" watermarks** unless specifically requested
- **Dark/light sandwich**: Title and closing slides use dark backgrounds; content slides use warm cream

---

## Design Principles

Inherit all design rules from `pptx/SKILL.md`. Additionally:

- **Brand first**: Always apply the ArtLovers corporate branding above. The brand palette overrides any data-driven colour suggestions.
- **Consistency over creativity**: A consistent visual system matters more than individual slide creativity. Lock in font, colour, and layout rules on slide 1 and carry them throughout.
- **White space is your friend**: Data slides need breathing room. Never crowd a chart.
- **Art-world aesthetic**: The brand is about art and culture — presentations should feel curated and gallery-like, not corporate. Generous spacing, clean typography, and restrained use of colour.
