# EO Design System

**Version 1.0** · Maintained by EO San Diego · Built on [EO's official Global Brand Guidelines](https://brand.eonetwork.org/)

This document is the working design system for everyone creating materials on behalf of the Entrepreneurs' Organization. It covers our brand foundation, visual identity, voice, and how to apply all of it across the documents, decks, sheets, and communications you make every day.

It's structured for two audiences in equal measure: **humans** who reference it while designing, and **AI assistants** who use it as context for generating on-brand work. Every section follows the same pattern — *what* it is, *how* to apply it, *why* it exists — because once the rationale is clear, decisions become intuitive instead of rule-following.

---

## Table of Contents

1. [How to Use This Document](#1-how-to-use-this-document)
2. [Brand Foundation](#2-brand-foundation)
3. [Logo System](#3-logo-system)
4. [Color System](#4-color-system)
5. [Typography System](#5-typography-system)
6. [Photography & Imagery](#6-photography--imagery)
7. [Brand Elements](#7-brand-elements)
8. [Voice & Tone](#8-voice--tone)
9. [Application Guides](#9-application-guides)
   - [Presentations](#91-presentations-powerpoint--google-slides--keynote)
   - [Spreadsheets](#92-spreadsheets-excel--google-sheets)
   - [Word Documents](#93-word-documents--google-docs)
   - [Email](#94-email)
   - [Social Media](#95-social-media)
   - [Print Materials](#96-print-materials)
   - [Web & Digital](#97-web--digital)
10. [Chapter Customization Framework](#10-chapter-customization-framework)
11. [Design Tokens](#11-design-tokens-for-developers--ai-tools)
12. [Asset Locations](#12-asset-locations)
13. [Quick Reference](#13-quick-reference)

---

## 1. How to Use This Document

### For humans
Use the table of contents to jump where you need. Read sections in order the first time so you understand the system as a whole — every later decision builds on the foundation set in §2.

### For AI assistants
This document is your context file for generating on-brand EO materials. Key conventions:
- All color values appear in code blocks for unambiguous parsing: `#3D46F2`
- Section §11 (Design Tokens) provides machine-readable color/type tokens in CSS, Sass, and JSON formats
- Section §13 (Quick Reference) summarizes the entire system in scannable form
- When asked to produce materials, default to **Global standards** unless the user specifies a chapter — in which case, also load the corresponding `chapters/<name>.md` file.

### For chapter leaders extending this system
See §10. Global standards are immutable. Chapter-level extensions are encouraged.

---

## 2. Brand Foundation

Everything visual flows from these. If a design decision doesn't reinforce one of these, reconsider it.

### Purpose
> **To move the world forward by unlocking the full potential of entrepreneurs.**

### Ambition
> **To enable transformational growth in the lives of our members.**

### The four core values

| Value | What it means |
|-------|---------------|
| **Trust and Respect** | Each of us is unique and equal. We listen with an open mind. This value creates the safe space where members can be their complete, authentic selves. *Fundamental to EO.* |
| **Thirst for Learning** | We have insatiable curiosity. Learning is a big part of why entrepreneurs choose EO — we actively pursue new ideas and perspectives at every opportunity. |
| **Think Big, Be Bold** | We innovate, take risks, and see opportunity in challenge. We want to make the world better — for our teams, families, communities, and humankind. |
| **Together We Grow** | We are committed to each other's growth and well-being. We build deep human connections across rooms, cities, countries, and continents. |

### Brand attributes
Four words to test any creative work against. If the piece doesn't feel like at least three of these, it's off-brand.

- **Welcoming** — diverse, inclusive, open, approachable
- **Big** — global, bold, universal
- **Real** — authentic, transparent, vulnerable, engaged
- **Inspiring** — hopeful, dynamic, future-minded, results-minded

### The four value proposition pillars
EO's value to members rests on four pillars. Communications should reinforce one or more.

1. **Community** — We create belonging and connection across industries and borders, at every stage of the entrepreneur's journey.
2. **Learning** — We advance peer learning through access to top experts, extraordinary experiences, and diverse member perspectives.
3. **Leadership Development** — We help entrepreneurs cultivate and strengthen leadership skills in a trusted community of peers.
4. **Growth** — We inspire entrepreneurs to invest in their personal growth, achieve professional success, and become their very best.

### The story in one paragraph
EO began in 1987 when a small group of young entrepreneurs designed a solution to the unique pressures and isolation of the entrepreneurial path: a membership community by entrepreneurs, for entrepreneurs. Today that collective spans nearly 20,000 leaders across more than 60 countries. We focus on the whole entrepreneur — beyond just the enterprise — because businesses that put people first thrive. **In EO, we belong, so we can become even more.**

---

## 3. Logo System

### Logo anatomy & meaning

The EO logo's concentric lines represent the relationships EO members create — interacting, influencing, and connecting with one another. **At the center is the member, the true heart of EO.** This isn't decorative; it's the brand thesis rendered as a mark. Every time the logo appears, it's a quiet reminder of why EO exists.

### The three logo configurations

| Configuration | When to use | Notes |
|---------------|-------------|-------|
| **Primary (Horizontal)** | First-use for any external communication. Default for headers, letterheads, sponsor decks, partnership materials. | Includes "Entrepreneurs' Organization" wordmark. |
| **Stacked** | When horizontal space is limited (square avatars, narrow columns). | Same elements, vertically arranged. |
| **Short Logo ("EO")** | **Internal use only**, or external use *only after* the Primary or Stacked has already been introduced on the same piece. | Never use in isolation for external audiences who may not know EO. |

> **Why it matters:** The full wordmark builds awareness with people outside EO. The short logo is a shorthand for people already inside the conversation. Mixing this up dilutes recognition with new audiences and feels redundant to existing ones.

### Color variations

Each logo configuration is available in:
- **Primary (full color)** — EO Blue mark on light backgrounds
- **Inverse** — for use on EO Blue or dark backgrounds
- **White** — for photo overlays or dark backgrounds
- **Black** — for monochrome contexts (single-color print, fax, embossing)

### Clear space

Maintain clear space around the logo equal to the height of the "O" in the EO mark. Nothing — text, photography, other logos, edges of the page — should encroach inside this zone.

> **Why it matters:** Crowding the logo undermines its presence and makes pieces feel cluttered. Clear space gives the mark room to breathe and signals craft.

### Minimum sizes

- **Digital:** 24px height for the short logo; 80px width minimum for the primary horizontal logo
- **Print:** 0.25" height for the short logo; 1" width minimum for the primary horizontal logo

Below these sizes, legibility breaks down and the logo becomes a smudge.

### Logo don'ts

The integrity of the logo is non-negotiable. Never:
- ✗ Recolor the logo outside approved variations
- ✗ Stretch, squash, rotate, or skew it
- ✗ Add effects (drop shadows, glows, outlines, gradients)
- ✗ Place imagery inside the "O" or use the "O" as a frame for content
- ✗ Reproduce the logo from a screenshot — always use vector source files
- ✗ Combine it with another logo to form a new lockup without Brand-team approval
- ✗ Use it smaller than the minimum sizes above
- ✗ Use the short logo "EO" externally without first introducing the Primary logo

### Logo lockups for offerings

EO products, programs, and events (Forum, MyEO, GLC, Accelerator, GSEA, etc.) are **never represented by standalone icons**. Their names are set as type treatments in **Roboto**, and the EO logo accompanies but **remains separate** from the offering's name treatment. This preserves brand focus and prevents logo overuse.

Don't invent new offering names without coordinating with the EO Brand team.

### Where to download logos

Logo files require login to the EO member portal:

- **Full Global Logo Package:** [member.eonetwork.org → Brand Resources → EO Global Logo Package](https://member.eonetwork.org/Documents/Brand%20Resources/EO%20Global%20Logo%20Package.zip)
- **Primary Horizontal:** [Direct link](https://member.eonetwork.org/Documents/Brand%20Resources/EO%20Primary%20Logo.zip)
- **Stacked:** [Direct link](https://member.eonetwork.org/Documents/Brand%20Resources/EO%20Stacked%20Logo.zip)
- **Short Logo:** [Direct link](https://member.eonetwork.org/Documents/Brand%20Resources/EO%20Short%20Logo.zip)
- **Chapter logos (all chapters):** [brand.eonetwork.org/chapter-resources](https://brand.eonetwork.org/chapter-resources/)

Local copies for convenience are mirrored in [`/assets/logos/global/`](assets/logos/global/) — RGB **PNG** (screen) and **EPS** (vector) only. For CMYK, Pantone, JPG, or TIFF, re-download from the member portal links above. The official member portal is always the authoritative source.

| Configuration | Variants available | Path prefix |
|---------------|--------------------|-------------|
| Primary (horizontal) | color, black, white, inverse, blue | [`assets/logos/global/eo-global-primary-*.{png,eps}`](assets/logos/global/) |
| Stacked | color, black, white, inverse, blue | [`assets/logos/global/eo-global-stacked-*.{png,eps}`](assets/logos/global/) |
| Short ("EO" + symbol) | color, black, white, inverse, blue | [`assets/logos/global/eo-global-short-*.{png,eps}`](assets/logos/global/) |
| Circle Icon | color, black, white, blue *(no inverse)* | [`assets/logos/global/eo-global-circle-icon-*.{png,eps}`](assets/logos/global/) |

Variant meanings: **color** = full brand color on light bg · **white** = solid white for dark photo overlays · **black** = solid black for monochrome contexts · **inverse** = two-tone reversed (white type on EO Blue) · **blue** = solid EO Blue monochrome.

---

## 4. Color System

### The palette

EO's color system has three tiers: **Base**, **Primary**, and **Accent**. Each tier has a specific job. Mixing them up flattens the hierarchy that makes EO materials feel structured and intentional.

#### Base colors
*Used for: backgrounds, headlines, body copy, and graphics in any context.*

| Name | HEX | RGB | CMYK | Pantone |
|------|-----|-----|------|---------|
| **Base Blue** | `#0C0C31` | 12, 12, 49 | 75, 75, 0, 80 | PMS 282 C |
| **Base White** | `#FFFFFF` | 255, 255, 255 | 0, 0, 0, 0 | — |

#### Primary color
*Used for: headlines, graphics, decorative backgrounds, highlighted body copy (callouts, links, buttons).*

| Name | HEX | RGB | CMYK | Pantone |
|------|-----|-----|------|---------|
| **EO Blue** | `#3D46F2` | 61, 70, 242 | 80, 72, 0, 0 | PMS 2728 C |
| Light Accent Blue | `#A3A7E4` | — | — | — |
| Dark Accent Blue | `#1D007F` | — | — | — |

#### Primary accent colors
*Used for: graphics, charts, callouts, and highlighted body copy when EO Blue has already been used. Limited use in headlines and backgrounds.*

| Name | HEX | RGB | CMYK | Pantone | Light variant | Dark variant |
|------|-----|-----|------|---------|---------------|--------------|
| **Primary Pink** | `#FF346E` | 255, 52, 110 | 0, 92, 35, 0 | PMS 213 C | `#FFB0C8` | `#A32246` |
| **Primary Orange** | `#FA653C` | 250, 101, 60 | 0, 75, 82, 0 | PMS 171 C | `#FFB5A4` | `#C94C3F` |
| **Primary Yellow** | `#EFB82E` | 239, 184, 46 | 6, 28, 95, 0 | PMS 123 C | `#FCDE95` | `#BF8B0A` |
| **Primary Green** | `#1EA691` | 30, 166, 145 | 78, 11, 53, 0 | PMS 3258 C | `#ACE2D4` | `#216854` |
| **Primary Gray** | `#5E617D` | 94, 97, 125 | 68, 61, 33, 11 | PMS 7667 C | `#B7B8C3` | `#3C3E50` |

### Color usage hierarchy

A simple rule of thumb that keeps materials feeling like EO:

1. **Start with Base.** Background, headline, body text — mostly white background, dark text. This is the canvas.
2. **Add EO Blue as the primary accent.** One or two key elements: a headline color, a button, a divider, a callout box. EO Blue is *the* color signal that says "this is EO."
3. **Reach for Primary accents only when you need more color.** Charts with multiple series. Section markers in long documents. Event-specific themes. Pick *one* accent as a secondary, don't use all five at once unless you're literally building a multi-category chart.
4. **Use Light/Dark variants for tints, hover states, and depth.** They're not standalone brand colors — they're support cast for their parent.

> **Why this hierarchy:** EO is a global brand serving many cultures and contexts. A constrained palette feels confident, premium, and unified. An unconstrained palette feels like a school art project. The hierarchy is what turns six pretty colors into a *system*.

### Accessibility — contrast ratios

WCAG 2.1 minimums: **4.5:1** for normal text, **3:1** for large text (18pt+/14pt+ bold) and graphic elements.

Approved combinations from EO's official guidelines (selection):

| Combination | Ratio | Use |
|-------------|-------|-----|
| Base Blue text on Base White | 10.4:1 | Fully accessible — body copy default |
| Base White text on Base Blue | 10.4:1 | Fully accessible — inverse body copy |
| EO Blue text on Base White | 6.28:1 | Fully accessible — links, headlines |
| Base White text on EO Blue | 6.28:1 | Fully accessible — buttons, banners |
| EO Blue text on Light Accent Blue | 1.82:1 | ✗ **Do not use** — fails contrast |
| Primary Yellow on Base White | ~1.6:1 | ✗ Large graphics only — never body text |

**Rule of thumb:** When in doubt, use a contrast checker (e.g., webaim.org/resources/contrastchecker). Accessible work is *better* work, period — and roughly 1 in 12 men and 1 in 200 women have some form of color vision deficiency.

### Why this palette exists

EO Blue is the heart of the system. It carries energy and forward motion (it's a vibrant, almost electric blue — not a corporate navy) while still reading as trustworthy and serious. The Primary accents extend that energy across emotional registers: pink for warmth and humanity, orange for ambition and creativity, yellow for optimism, green for growth, gray for grounding. Together they let one global brand express the full range of the entrepreneurial journey without ever feeling random.

---

## 5. Typography System

### Primary typeface: Roboto

**Roboto** is EO's primary typeface for all design materials. It's a humanist sans-serif with geometric precision — modern enough to feel forward-looking, friendly enough to feel approachable. That balance mirrors EO's brand: serious about results, warm about people.

Use Roboto for:
- All design materials (decks, posters, social, web, video)
- Headlines, body copy, captions — the entire hierarchy
- Both digital and print

**Get it free:** Roboto is open-source and available on [Google Fonts](https://fonts.google.com/specimen/Roboto).

### Office documents fallback: Arial

**Arial** may be used in **Microsoft Word, Excel, Outlook, and similar office contexts** where Roboto isn't reliably installed across recipients' machines. Arial has similar proportions to Roboto and renders cleanly at every size in office software.

> **Important:** Don't mix Roboto and Arial in the same document. Pick one based on the medium and stick with it.

### Type hierarchy

EO's hierarchy is built on relative ratios, so it scales cleanly from a business card to a billboard. Pick a **Hero Headline** size for your piece, and everything else falls into proportion.

| Level | Size relative to Hero | Weight | Case | Tracking |
|-------|----------------------|--------|------|----------|
| **Display** | 4/3× (133%) | Regular | Sentence | 0 |
| **Hero Headline** | 1× (base) | Bold | Sentence | 0 |
| **Standard Headline** | 3/4× (75%) | Bold | Sentence | 0 |
| **Subhead** | 1/2× (50%) or 2/3× of Standard | Regular | Sentence | 0 |
| **Small Headline** | 1/3× (33%) | Bold | Sentence | 0 |
| **Body** | 3/4× of Small Headline | Regular | Sentence | 0 |
| **Caption** | 3/4× of Small Headline | Bold | ALL CAPS | +100 |

**Leading (line-height):** Auto. **Case:** Sentence (capitalize first word and proper nouns only) for everything except Caption (ALL CAPS).

### Practical sizing recommendations

Common starting points (you can scale up or down — the ratios above are what matter):

- **Print poster (24×36"):** Hero 120pt, Body 14pt
- **Slide deck (16:9, projected):** Hero 60pt, Body 18pt
- **Social square (1080×1080):** Hero 80pt, Body 24pt
- **Web/document (12pt body convention):** Hero 36pt, Body 12pt
- **Email signature:** Body 11pt only, no other levels

### Typography don'ts

- ✗ Don't use more than one font in a single document. (Roboto *or* Arial — never both.)
- ✗ Don't use decorative or display fonts in addition to Roboto. The hierarchy uses **weight and size** to create distinction, not new typefaces.
- ✗ Don't ALL-CAPS body copy. (Captions only.)
- ✗ Don't justify body text — left-align it (or right-align in RTL languages).
- ✗ Don't add letter-spacing/tracking to anything other than Captions.
- ✗ Don't use italic for emphasis in print body copy — use bold sparingly instead.

### Why Roboto

Roboto was chosen because it strikes a balance most typefaces fail at: it's **geometrically precise** (so it feels modern, structured, and serious — fitting a global organization with 20,000 members) while remaining **humanist and open** (so it feels welcoming, not corporate or cold). It also reads beautifully at every size, supports 100+ languages with strong glyph coverage, and is free under the Apache 2.0 license — meaning every chapter, vendor, and member has equal access without licensing friction. That last point matters more than it sounds: EO is a global brand, and a paid-license typeface would create a two-tier system between members who can afford it and those who can't.

---

## 6. Photography & Imagery

EO's photography is **simple and personal**. When there are people in our photos, they look like people you know. When the photo is a landscape or cityscape, it looks like a real place you'd want to visit. The photography is documentary in spirit, not commercial.

### What on-brand photography shows

- ✓ Believable activities — members talking, listening, learning, traveling, working
- ✓ Authentic facial expressions — laughter, focus, surprise, listening
- ✓ Mix of human diversity — age, gender, ethnicity, ability, background
- ✓ Good natural lighting — golden hour, window light, on-location ambient
- ✓ Real places — recognizable locations, not anonymous backdrops
- ✓ Engagement with the subject — eye contact, body language toward each other

### What on-brand photography avoids

- ✗ Generic stock photography (especially anything obviously identifiable as stock)
- ✗ Overly staged or posed compositions ("hands in a circle," "team thumbs up," "person at a laptop smiling at the camera")
- ✗ Lacking diversity — homogeneous casts
- ✗ Drastic retouching, beauty-filter looks, fake skin tones
- ✗ Fake data on visible screens or charts in the frame
- ✗ Unrealistic environments — pristine empty offices, conference rooms with no real signs of work

### Specifications

| Use case | Resolution | Format | Color profile |
|----------|------------|--------|---------------|
| Print | 300 DPI minimum | TIFF or high-quality JPG | CMYK |
| Web/digital | 72 DPI, sized to context | JPG (photos), PNG (graphics with transparency), WebP (where supported) | sRGB |
| Social | Platform-specific dimensions | JPG or PNG | sRGB |

### Credits

Always credit external photographers when applicable. Use the format: *Photo: [Name]* in caption or footer.

### Where to find on-brand photography

- **EO Asset Hub** (member login required): [brand.eonetwork.org/asset-hub](https://brand.eonetwork.org/asset-hub/) — official photo library curated by the Brand team
- **Chapter event photos** — your chapter's own archives are usually your best source for authentic, brand-aligned imagery
- **Avoid stock libraries** unless you can find images that genuinely don't look like stock; if you must use stock, prefer Unsplash and Pexels over Getty/Shutterstock for less commercial-feeling results

---

## 7. Brand Elements

EO's brand includes secondary visual elements — **doodles, line illustrations, button styles, and other flourishes** — that add warmth and personality without competing with the logo or color system.

These elements are intentionally hand-drawn in feel, signaling the human and slightly imperfect nature of entrepreneurship.

**Where to find them:** [brand.eonetwork.org/brand-elements](https://brand.eonetwork.org/brand-elements/) (member login required)

**Usage rules:**
- Use sparingly — one or two flourishes per piece, not a constellation
- Apply in EO Blue or a single Primary accent color, never multicolored
- Never combine with the logo in a way that competes for attention
- Don't create new doodles or "EO-style" illustrations without Brand team coordination

---

## 8. Voice & Tone

### Brand voice — the words

EO speaks in a voice that is:

- **Authentic** — we say what we mean
- **Entrepreneurial** — we think and talk like founders, not bureaucrats
- **Transparent** — we don't hide behind jargon
- **Open** — we welcome questions and different views
- **Vulnerable** — we acknowledge that the entrepreneurial path is hard
- **Curious** — we ask, we listen, we explore
- **Hopeful** — we believe in growth and possibility
- **Encouraging** — we lift others up
- **Bold** — we say bold things and back them up
- **Universal** — we write so a member in any country, any industry, any stage can recognize themselves

### Editorial style

EO uses **Oxford English** spelling as its global standard. (Oxford spelling uses American "-ize" endings — *organize, organization* — alongside British forms in most other cases — *centre, programme, colour, enrol*.) When a chapter publishes for a regional audience, follow the local norm — but if the audience is global, default to Oxford.

**Sentence-level rules:**
- ✓ Speak directly to the reader — use **"you"**, not "members" or "individuals"
- ✓ Use **active voice** — *"Sue built the business,"* not *"The business was built by Sue"*
- ✓ Keep most sentences short and punchy — vary structure with the occasional longer one
- ✓ Sprinkle in questions where natural ("Are you a startup founder? The Accelerator program is for you.")
- ✗ Avoid passive constructions, hedging language, or corporate filler ("synergize," "leverage learnings," "circle back")
- ✗ Don't refer to EO as "EO Global" or "Global" — it's just **"EO"** or, where context requires, "EO staff," "the EO Board," "EO's head office"

### Capitalization of EO products and programs

EO products, programs, and publications are **proper nouns** — always capitalized:

*Forum, MyEO, EO Accelerator, GSEA (Global Student Entrepreneur Awards), GLC (Global Leadership Conference), EO Path of Leadership, EOupdate*

Don't lowercase them, don't pluralize them oddly ("forums" is fine for the general concept; "Forum" is the EO program), don't invent new ones casually.

### Tone calibration by audience

The voice is consistent — the **tone** flexes with context.

| Context | Tone notes |
|---------|------------|
| **Member-facing** (newsletters, member portal, internal) | Warm, peer-to-peer, candid. You're talking to someone who already knows EO. |
| **Prospective members** (recruitment, application forms) | Inviting and clear. Explain what EO is and what they'd be joining. Reduce jargon. |
| **External / press** (newsrooms, partnerships, sponsors) | Confident, credible, slightly more formal. Lead with facts and outcomes. |
| **Crisis or sensitive** (member loss, public issue, disasters) | Sober, human, not performative. Cut the marketing cadence entirely. |

### Examples — yes vs no

**YES (active, direct, warm):**
> Are you a startup founder? The virtual EO Accelerator program is for you. Learn how we can help your business grow in our introductory session.

**NO (passive, distant, jargon-heavy):**
> The EO Accelerator program represents an opportunity for early-stage entrepreneurs to engage with structured learnings designed to optimize their growth trajectory.

**YES:**
> EO launched a situational mentorship program to support members, GSEA competitors, and Accelerator participants. We connect two people to tackle a challenge or opportunity together over four to six weeks.

**NO:**
> Situational mentoring is a short-term connection between two parties that focuses on a high-impact challenge or opportunity through a structured mentorship pairing initiative.

### Things EO never says

- Libelous, slanderous, inflammatory, or defamatory comments about anyone, including competitors
- Stereotypes about cultures, religions, ethnicities, or any other identity
- Politically partisan content (EO is a global community spanning every political context)
- Anything that disparages an EO member, chapter, or the organization itself

---

## 9. Application Guides

How to apply the system to the materials you'll actually make.

### 9.1 Presentations (PowerPoint / Google Slides / Keynote)

**Slide dimensions:** 16:9 (1920×1080) is the global default. Use 4:3 only when projecting on legacy hardware that requires it.

**Title slide:**
- EO Blue (`#3D46F2`) full-bleed background, or Base White with EO Blue accents
- Primary or Stacked logo, top-left or center
- Hero Headline at ~60pt, Roboto Bold, Base White (on blue) or Base Blue (on white)
- Subtitle at ~28pt, Roboto Regular, same color as headline at 80% opacity
- Date, location, presenter at ~16pt, Caption-style ALL CAPS in EO Blue or Primary Gray

**Content slides:**
- Base White background
- Title at ~36pt, Roboto Bold, Base Blue
- Body at ~18–24pt, Roboto Regular, Base Blue
- One Primary accent color per slide for charts, callouts, or icons (rotate accent across slides for visual variety, but never use more than one accent per slide)

**Section dividers:**
- EO Blue full-bleed, Base White headline
- Or Base Blue full-bleed with a single Primary accent for the section number/name

**Charts:**
- Use Primary accent palette for series (Pink → Orange → Yellow → Green → Gray, in that order, to maintain hierarchy)
- Axis labels in Primary Gray (`#5E617D`)
- Gridlines in Light Accent Gray (`#B7B8C3`) at 50% opacity, or remove entirely
- Data labels in Roboto Bold, same color as bar/line

**Footer (every slide except title):**
- Small EO logo or short logo (`#0C0C31` or `#5E617D`)
- Slide number
- Date or event name
- Roboto Regular, ~10pt, Primary Gray

**What not to do:**
- ✗ Multiple accent colors on one slide
- ✗ Drop shadows, 3D effects, or transitions beyond simple fade/cut
- ✗ Stock photo backdrops behind text without a darkened overlay for legibility
- ✗ Logos of sponsors crammed onto every slide — use a dedicated sponsor recognition slide instead

### 9.2 Spreadsheets (Excel / Google Sheets)

Spreadsheets are a brand surface even if they don't feel like it. A clean, branded sheet signals professionalism to anyone who opens it.

**Font:** Arial 11pt body (because Excel default rendering favors Arial across versions). Use Roboto only if you've embedded it and the recipient will too.

**Header row:**
- Background: EO Blue (`#3D46F2`)
- Text: Base White, Bold, 11pt
- Centered, with adequate padding (row height ~24pt)

**Body rows:**
- Alternating fill: Base White and Light Accent Gray (`#B7B8C3` at 30% opacity, or `#F4F4F7` if your tool requires a hex)
- Text: Base Blue, Regular, 11pt
- Numbers right-aligned, text left-aligned, dates ISO format (YYYY-MM-DD)

**Totals/summary rows:**
- Background: Light Accent Blue (`#A3A7E4`)
- Text: Base Blue, Bold

**Tab/sheet color:** EO Blue (`#3D46F2`) for primary data tabs, Primary accents for thematic groupings (e.g., orange for revenue-focused tabs, green for growth metrics).

**Charts inside sheets:**
- Same Primary accent palette as presentations (Pink → Orange → Yellow → Green → Gray)
- Title in Roboto Bold (or Arial Bold), Base Blue
- No gridlines or minimal gridlines; let the data speak

**File naming:** `EO[Chapter]_[DocType]_[YYYY-MM-DD].xlsx` — e.g., `EOSanDiego_QuarterlyBudget_2026-04-30.xlsx`

### 9.3 Word documents / Google Docs

**Margins:** 1" all sides (default). Use 0.75" if content density requires it.

**Body text:** Roboto 11pt (or Arial 11pt fallback), Base Blue, 1.15 line-height, left-aligned.

**Headings:**
- H1: Roboto Bold 22pt, Base Blue
- H2: Roboto Bold 16pt, Base Blue
- H3: Roboto Bold 13pt, EO Blue (`#3D46F2`)
- H4: Roboto Bold 11pt ALL CAPS, EO Blue, +50 letter-spacing

**Paragraph spacing:** 8pt after, 0pt before. Don't double-space between paragraphs — use the spacing setting instead.

**Header / footer:**
- Header (right-aligned): Document title, Roboto Regular 9pt, Primary Gray
- Footer (left-aligned): Small EO logo or "Entrepreneurs' Organization" wordmark, page number right-aligned

**Letterhead version:**
- EO Primary logo top-left (~1.25" wide), 0.5" from top edge
- Sender info top-right in Roboto Regular 9pt, Primary Gray
- Body content begins ~2.5" from top

### 9.4 Email

**Signature template:**
```
[Full Name]
[Title], [Chapter or Role]
Entrepreneurs' Organization
[Phone] · [Email]
[Website]
```
Set in Arial 11pt, Base Blue. Optional: small EO logo (or chapter logo, see §10) at ~80px wide. Avoid signature images larger than that — they fail to load on mobile and add weight to every reply.

**Email blasts / newsletters:**
- Header: EO Blue band with Primary or Stacked logo in Base White, ~600px wide
- Body: Base White background, Base Blue text, max-width 600px
- CTA buttons: EO Blue background, Base White text, 12px padding, 4px corner radius
- Footer: Primary Gray text, social icons, unsubscribe link

### 9.5 Social media

**Profile images:**
- LinkedIn / Facebook page: Stacked logo on EO Blue background
- Instagram / Twitter: Short logo on EO Blue background (square crop)
- Personal accounts representing EO: Add chapter wordmark below short logo

**Cover/banner images:**
- LinkedIn (1584×396): Photo + EO Blue overlay + Stacked logo + tagline
- Twitter (1500×500): Same approach, simpler

**Post templates (Instagram, LinkedIn, Facebook):**
- Square (1080×1080) or Portrait (1080×1350) for feeds
- Story/Reels: 1080×1920
- Hero Headline ~80pt Roboto Bold, Base White on EO Blue, or Base Blue on Light Accent Blue
- Sub-info at ~32pt, Roboto Regular
- Logo bottom-right or top-left, never both
- One Primary accent color per post — rotate across a series for variety

**Hashtag conventions:**
- Always: `#EONetwork`
- Chapter posts: add chapter tag, e.g., `#EOSanDiego`
- Program-specific: `#EOAccelerator`, `#EOForum`, `#GSEA`, `#GLC2026`
- Cap at 5–8 hashtags per post

### 9.6 Print materials

**Always:**
- 300 DPI imagery, CMYK color space
- Bleed: 0.125" on all sides
- Safe zone: 0.25" inside trim for any text
- Embed all fonts; convert to outlines for files going to vendors who don't have Roboto

**Banners, signage, large-format:**
- Test the file at 100% zoom before approving
- Logo at the largest scale where the venue context allows; never small relative to the surface
- Roboto Bold for legibility at distance

### 9.7 Web & digital

**Responsive considerations:**
- Logo height: 32–48px in headers; 24px in footers
- Body text: 16px minimum on mobile, 18px on desktop
- Buttons: minimum 44×44px tap target
- Color contrast: meet WCAG AA at minimum, prefer AAA for body text

**Loading and motion:**
- Subtle fades and slides only — no spinning, bouncing, or attention-grabbing animation
- Respect `prefers-reduced-motion`

---

## 10. Chapter Customization Framework

EO is a global brand expressed through 220+ local chapters. **The Global system in §1–§9 is the constant.** This section defines what chapters can — and should — customize on top of it.

### What stays Global (don't change)

- Purpose, ambition, values, attributes
- The EO logo (configurations, color variations, clear space, don'ts)
- The color palette (hex values, usage hierarchy)
- Typography (Roboto / Arial)
- Voice and editorial style
- Capitalization of EO products and programs
- The four value proposition pillars

### What chapters customize

- **Chapter logo** — your EO short logo + chapter name lockup (provided by EO Brand)
- **Chapter-specific photography** — local landmarks, your chapter's events, your chapter's members
- **Local sponsors** — sponsor lockup patterns, tier hierarchy, presentation
- **Local venues and assets** — your chapter house, signature event spaces, recurring locations
- **Chapter-specific programs** — programs your chapter runs that aren't part of EO Global
- **Local sub-tone** — within EO's voice, slight calibrations to match local norms (e.g., language register, formality)
- **Local resources** — links to your chapter's website, member portal, calendar, sponsorship deck

### How to extend this system for your chapter

1. **Copy the template.** Duplicate `chapters/_TEMPLATE.md` to `chapters/your-chapter.md` (use a URL-friendly slug — `los-angeles`, `new-york`, `mexico-city`).
2. **Fill in your chapter details.** The template walks you through every section.
3. **Drop in your chapter logo.** Add your chapter's logo files (downloaded from the [member portal chapter resources](https://brand.eonetwork.org/chapter-resources/)) to `assets/logos/chapters/your-chapter/`.
4. **Reference your chapter file alongside `design.md`.** When generating chapter materials, both files together are the full context.
5. **Open a pull request.** We'd love to see every active chapter represented in this hub.

### Chapter logo construction (reference)

Chapter logos are built from the EO short logo + chapter name in Roboto. Two configurations exist (matching the global system): **Primary chapter** (horizontal) and **Stacked chapter**.

The cap height of the chapter name follows a strict ratio relative to the EO mark height (X):
- Chapter names with **11 characters or fewer**: cap height = 1/3 of X
- Chapter names with **more than 11 characters or more than two words**: cap height = 1/4 of X

These rules apply whether the chapter name is in English or any other language.

**Chapters do not create their own logo lockups.** Always download the official chapter logo package from the EO member portal.

### What chapters cannot do

- ✗ Create new color palettes or recolor the EO logo
- ✗ Use a different typeface as a primary
- ✗ Combine the EO logo with another organization's logo into a new mark
- ✗ Trademark or commercialize chapter visuals separately
- ✗ Publish chapter-level brand guidelines that contradict Global

When in doubt, the EO Brand team (`brand@eonetwork.org`) is the authority.

---

## 11. Design Tokens (for developers & AI tools)

Machine-readable versions of the system for use in code, design tools, or AI prompts.

### CSS custom properties

```css
:root {
  /* Base colors */
  --eo-base-blue: #0C0C31;
  --eo-base-white: #FFFFFF;

  /* Primary */
  --eo-blue: #3D46F2;
  --eo-blue-light: #A3A7E4;
  --eo-blue-dark: #1D007F;

  /* Primary accents */
  --eo-pink: #FF346E;
  --eo-pink-light: #FFB0C8;
  --eo-pink-dark: #A32246;

  --eo-orange: #FA653C;
  --eo-orange-light: #FFB5A4;
  --eo-orange-dark: #C94C3F;

  --eo-yellow: #EFB82E;
  --eo-yellow-light: #FCDE95;
  --eo-yellow-dark: #BF8B0A;

  --eo-green: #1EA691;
  --eo-green-light: #ACE2D4;
  --eo-green-dark: #216854;

  --eo-gray: #5E617D;
  --eo-gray-light: #B7B8C3;
  --eo-gray-dark: #3C3E50;

  /* Typography */
  --eo-font-primary: 'Roboto', Arial, sans-serif;
  --eo-font-office: Arial, sans-serif;

  /* Type ratio (set --eo-hero, the rest scale) */
  --eo-hero: 60px;
  --eo-display: calc(var(--eo-hero) * 1.333);
  --eo-headline: calc(var(--eo-hero) * 0.75);
  --eo-subhead: calc(var(--eo-hero) * 0.5);
  --eo-small-headline: calc(var(--eo-hero) * 0.333);
  --eo-body: calc(var(--eo-small-headline) * 0.75);
}
```

### JSON tokens

```json
{
  "color": {
    "base": {
      "blue": "#0C0C31",
      "white": "#FFFFFF"
    },
    "primary": {
      "blue": { "default": "#3D46F2", "light": "#A3A7E4", "dark": "#1D007F" },
      "pink":   { "default": "#FF346E", "light": "#FFB0C8", "dark": "#A32246" },
      "orange": { "default": "#FA653C", "light": "#FFB5A4", "dark": "#C94C3F" },
      "yellow": { "default": "#EFB82E", "light": "#FCDE95", "dark": "#BF8B0A" },
      "green":  { "default": "#1EA691", "light": "#ACE2D4", "dark": "#216854" },
      "gray":   { "default": "#5E617D", "light": "#B7B8C3", "dark": "#3C3E50" }
    }
  },
  "typography": {
    "primary": "Roboto",
    "office": "Arial",
    "weights": ["light", "regular", "bold"]
  }
}
```

---

## 12. Asset Locations

| Asset | Source | Local mirror |
|-------|--------|--------------|
| Global logos (all configs) | [member.eonetwork.org → Brand Resources](https://member.eonetwork.org/Documents/Brand%20Resources/EO%20Global%20Logo%20Package.zip) | `/assets/logos/global/` |
| Chapter logos | [brand.eonetwork.org/chapter-resources](https://brand.eonetwork.org/chapter-resources/) | `/assets/logos/chapters/<chapter-slug>/` |
| Roboto font | [Google Fonts](https://fonts.google.com/specimen/Roboto) | `/assets/fonts/roboto/` |
| PowerPoint/deck templates | [brand.eonetwork.org/brand-templates](https://brand.eonetwork.org/brand-templates/) | `/assets/templates/` |
| Photography (Asset Hub) | [brand.eonetwork.org/asset-hub](https://brand.eonetwork.org/asset-hub/) | (do not mirror — login required) |
| Brand elements / illustrations | [brand.eonetwork.org/brand-elements](https://brand.eonetwork.org/brand-elements/) | `/assets/elements/` |
| Full Brand Guidelines PDF | [brand.eonetwork.org PDF](https://brand.eonetwork.org/wp-content/uploads/EN-EO-Brand-Guidelines_.pdf) | `/assets/EN-EO-Brand-Guidelines.pdf` |

---

## 13. Quick Reference

The 30-second cheat sheet.

### Colors at a glance

```
Base Blue   #0C0C31    body text, dark backgrounds
Base White  #FFFFFF    body backgrounds
EO Blue     #3D46F2    THE EO color — headlines, links, buttons, CTAs
Pink        #FF346E    accent — community, warmth
Orange      #FA653C    accent — ambition, creativity
Yellow      #EFB82E    accent — optimism, energy
Green       #1EA691    accent — growth
Gray        #5E617D    accent — grounding, secondary text
```

### Type at a glance

```
Roboto      everything in design (decks, web, social, print)
Arial       Word, Excel, email — anywhere Roboto might not render
Bold        headlines, captions
Regular     body, subheads
```

### Logo at a glance

```
Primary (Horizontal)  default for external work — has full wordmark
Stacked               narrow spaces, square avatars
Short (EO)            internal only, or after Primary already shown
```

### The five-second test

Before you publish anything:

1. **Logo:** Approved version, clear space respected, not stretched?
2. **Colors:** Following the hierarchy (mostly Base, EO Blue as primary accent, one Primary accent if needed)?
3. **Type:** Roboto (or Arial in office docs), one font only, hierarchy via weight + size?
4. **Voice:** Active, direct, "you" not "members," no jargon, no passive constructions?
5. **Brand attributes:** Welcoming, Big, Real, Inspiring — at least three present?

If all five are yes, you're on-brand. Ship it.

---

## Document maintenance

**Last updated:** May 2026
**Maintained by:** EO San Diego, with thanks to the EO Brand team
**Issues, suggestions, contributions:** open a pull request or GitHub issue
**Authoritative source:** [brand.eonetwork.org](https://brand.eonetwork.org/) — when this document and the official portal differ, the portal wins

*Move the world forward.*
