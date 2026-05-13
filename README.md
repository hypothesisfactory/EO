# EO Brand Hub

> A design system for the Entrepreneurs' Organization — global standards plus a customization framework for chapters worldwide.

EO is a global community of nearly **20,000 entrepreneurs** across **60+ countries**. This repository is the working brand hub for that community — built so anyone, anywhere, can produce materials that look, feel, and sound unmistakably like EO.

Whether you're a chapter MCC pulling together an event flyer, a designer building a sponsor deck, a board member preparing a quarterly report, or an AI assistant generating content for a member — the answers live here.

## What's inside

| File | What it is |
|------|------------|
| **`design.md`** | The complete EO design system — brand foundation, logos, colors, typography, photography, voice, and application-specific guidance for decks, sheets, docs, and social. |
| **`chapters/san-diego.md`** | EO San Diego's chapter-specific extension — the reference implementation. |
| **`chapters/_TEMPLATE.md`** | A blank template any EO chapter can copy and fill in. |
| **`assets/`** | Logo files, fonts, and starter templates. |

## How to use it

### 🧑 If you're a member or designer
Open **`design.md`** and jump to the section you need via the table of contents. Every section is structured the same way: **what** it is, **how** to apply it, **why** it exists. The "why" matters — once you understand the rationale, on-brand decisions become intuitive instead of rule-following.

### 🤖 If you're using Claude (no git or coding knowledge needed)

You don't need to know git, GitHub, or the command line to use this hub. Pick whichever path fits the moment.

#### Path A — Connect this repo to a Claude Project (one-time setup)

A **Project** in [claude.ai](https://claude.ai) is a space where you can add reference materials so Claude has the right context every time you chat in it. Connecting this brand hub makes EO standards available in every conversation inside that Project.

1. Go to [claude.ai](https://claude.ai) and sign in.
2. In the left sidebar, click **Projects** → **Create project** (or open an existing one for your EO work).
3. In the project, find the **Add content** / **Connect** option and choose **GitHub**.
4. Authorize Claude to read your GitHub account when prompted.
5. Search for and select the repository **`hypothesisfactory/EO`**.
6. That's it. Claude will index this hub and use it as context for every chat in this Project.

Now try a prompt like: *"Draft a welcome email to new EO San Diego members in our brand voice."*

> Don't have a GitHub account? You can either create a free one at [github.com/signup](https://github.com/signup) (takes about a minute — you don't need to know how to code), or skip to Path B and just upload the files Claude needs.

#### Path B — Download files, then drop them into Claude

If you don't want to connect GitHub, you can download files from this repo and upload them to a Claude Project or paste them into a chat. No account needed.

**To download the whole hub as a ZIP:**
1. Visit [github.com/hypothesisfactory/EO](https://github.com/hypothesisfactory/EO).
2. Click the green **Code** button (top-right of the file list).
3. Click **Download ZIP**. Unzip it on your computer.
4. In your Claude Project, click **Add content** → upload **`design.md`** and the chapter file you need (e.g., **`san-diego.md`**).

**To grab a single file (e.g., a logo):**
1. On the repo page, click your way down to the file: e.g., **`eo-brand-hub`** → **`assets`** → **`logos`** → **`chapters`** → **`san-diego`** → `eo-san-diego-primary-color.png`.
2. Click the **download icon** (↓ arrow) in the top-right of the file preview.
3. The file saves to your computer. Drag it into a slide, doc, email — anywhere you'd normally use an image.

**To send Claude a single document without downloading anything:**
1. Open the file on GitHub (e.g., **`eo-brand-hub/design.md`**).
2. Click the **Raw** button at the top-right of the file view.
3. Copy the URL from your browser's address bar.
4. Paste it into a Claude chat and ask Claude to read it. Claude will fetch the document directly.

#### Example prompts that work well

- *"Draft a sponsor recognition slide for our Q4 event using the EO design system."*
- *"Style this Excel revenue report using EO chapter colors and typography."*
- *"Write a LinkedIn post announcing a new chapter member in EO's brand voice."*
- *"I'm hosting an EO Kids event — help me write the invite using EO San Diego's voice."*

> **Note on logo files:** Claude reads text well but can't directly edit or place image files in your designs. For logos, download the file (Path B above) and drop it into your slide deck, doc, or design tool the same way you'd insert any image.

### 📍 If you're a chapter leader (not San Diego)
1. Copy **`chapters/_TEMPLATE.md`** to **`chapters/your-chapter.md`**.
2. Fill in your chapter logo, location, sponsors, and any local accents.
3. Drop your chapter logo files into **`assets/logos/your-chapter/`**.
4. Open a pull request — we'd love to see your chapter represented here.

Global standards (logos, colors, typography, voice) stay locked. Only **chapter-level extensions** are customizable: your chapter logo, your local photography, your sponsor lockup patterns, your event-specific accents.

## Quick start

1. Read **`design.md`** end-to-end once (~10 minutes for the structure, longer for deep absorption).
2. Bookmark the **Quick Reference** section at the bottom of `design.md` — it's the cheat sheet you'll come back to.
3. When making something new, ask yourself: *"Is this Global or Chapter level?"* — that tells you which file to follow.

## The single source of truth

This repo is built on EO's official Global Brand Guidelines at **[brand.eonetwork.org](https://brand.eonetwork.org/)**. When this repo and the official portal disagree, **the official portal wins** — it's the authoritative source maintained by EO's Brand team. This hub mirrors those standards in a working format, adds chapter-level guidance, and makes the whole system easy to use day-to-day.

For questions about official EO brand standards, contact the EO Brand team at **brand@eonetwork.org**. For questions about this repo, open an issue.

## Maintained by

**EO San Diego** — with love for the global EO community.

We started this hub for our own chapter. We're sharing it because every chapter deserves a fast, beautiful path to on-brand work.

---

*Move the world forward.* 🌍
