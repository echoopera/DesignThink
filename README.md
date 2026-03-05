# Design Thinking Daily Blog

A self-contained daily design inspiration blog. One entry per day. No framework, no build step, no CMS — a single HTML file with all content, styles, and logic inline.

At the end of each month, a **Month Summary** entry is inserted between the last day of that month and the first day of the next. It synthesizes the month's major themes and delivers 3–5 hands-on Design Exercises readers can take into their practice.

---

## What It Is

A scrollable, themeable blog for design-centric writing. Each daily entry contains:
- A hero headline and theme
- 2–3 illustrated principles (with animated SVG visuals)
- A coda / closing thought
- 5–7 actionable daily practices with real-world examples
- A closing quote with verified attribution

Supports dark and light mode (system-detected, user-overridable). A collapsible sidebar lets readers navigate by month and day. Prev/Next links at the bottom of every entry. Month Summary entries appear as a distinct item at the bottom of each month in the sidebar.

---

## Content Types

### Daily Entry
The standard format. Published every day. Contains a hero, 2–3 illustrated principles, a coda, 5–7 action items, and a closing quote.

### Month Summary *(end of month)*
Published once per month, dated the last day of that month (e.g. `2026-03-31`). Sits between the last daily entry of the outgoing month and the first daily entry of the new month in both the sidebar and the Prev/Next navigation.

The Month Summary has a distinct visual treatment — no animated visuals, no action items grid. Instead it surfaces:
- The **major themes** that ran through that month's entries
- **3–5 Design Exercises** — structured, practical activities the reader can take into their own design process

It reads as a reflective pause between months: here's what this month was really about, and here's how to make it stick.

---

## Current Entries

| Date | Type | Title |
|---|---|---|
| Mar 03, 2026 | Daily | Three principles that change how you see |
| Mar 02, 2026 | Daily | The weight of empty space |
| Mar 01, 2026 | Daily | The questions you don't ask |
| Feb 28, 2026 | Month Summary | Before the Line Hits the Page |
| Feb 27, 2026 | Daily | Before You Make Anything, Ask Everything |
| Mar 31, 2026 *(pending)* | Month Summary | March 2026 -- to be generated at month end |

---

## Editorial Calendar

The blog follows an intentional annual arc structured as three acts. Each monthly theme builds on the last. The full editorial plan -- including April's complete 30-day topic list and high-level plans for May through December -- is documented in [`PROJECT-ROADMAP.md`](./PROJECT-ROADMAP.md).

| Month | Theme | Quarterly Act |
|---|---|---|
| February 2026 | Design Foundations & First Principles | Act I: Posture |
| March 2026 | The Designer's Posture | Act I: Posture |
| April 2026 | The Research Mind | Act II: Practice |
| May 2026 | Systems Thinking | Act II: Practice |
| June 2026 | The Language of Design | Act II: Practice |
| July 2026 | Empathy as Method | Act III: People |
| August 2026 | Collaboration and Friction | Act III: People |
| September 2026 | The Ethics of Design | Act III: People |
| October 2026 | Craft | Act IV: Mastery |
| November 2026 | Iteration and Failure | Act IV: Mastery |
| December 2026 | Reflection and Vision | Act IV: Mastery |

**April topics are fully planned** with all 29 daily entries and 1 Month Summary mapped in the roadmap. Remaining months (May--December) include theme descriptions, sub-topic territories, and Month Summary concepts at a high level, ready to be expanded one month at a time.

---

## File Structure

```
design-thinking-blog/
├── index.html      ← The entire blog (content, styles, JS, all entries)
└── README.md       ← This file
```

All entry data lives in a `const ENTRIES = [...]` array near the top of the `<script>` block in `index.html`. Entries are sorted oldest-first. The blog always loads the most recent entry by default.

---

## Adding a New Entry Manually

1. Open `index.html` in a code editor
2. Find the comment `// ENTRIES_END` near the bottom of the `ENTRIES` array
3. Add a new entry object above it, following the schema below
4. Save and open in browser

### Entry Schema

```js
{
  date: "2026-03-04",           // YYYY-MM-DD — must be unique
  type: "entry",                // "entry" | "summary"
  title: "...",                  // Hero headline
  subtitle: "...",               // Hero subtext
  theme: "Design Thinking",      // Eyebrow label
  principles: [
    {
      number: "01",
      headline: "...",            // Can contain <em> tags for italics
      body: ["paragraph 1", "paragraph 2"],
      callout: "...",             // Blockquote pull text
      visual: "rings"             // "rings" | "clarity" | "frame"
    }
  ],
  actions: [
    {
      tag: "Morning",             // Context label (Morning, Reviews, etc.)
      title: "...",
      desc: "...",
      example: "..."              // Shown in italics, gold color
    }
  ],
  coda: {
    eyebrow: "...",
    quote: "...",                 // Can contain <em> tags
    footer: "..."
  },
  closingQuote: {
    text: "...",
    attribution: "...",
    role: "..."                   // Title, role, or source
  }
}
```

### Month Summary Schema

```js
{
  date: "2026-03-31",           // Last day of the month — positions it correctly in nav
  type: "summary",              // Signals distinct rendering and sidebar treatment
  month: "March 2026",         // Display label used in sidebar and hero eyebrow
  title: "...",                  // e.g. "A month of looking deeper"
  subtitle: "...",               // Reflective one-liner on the month's tone
  themes: [
    {
      title: "...",              // Theme name, e.g. "The primacy of the problem"
      summary: "..."             // 2–3 sentences on how this theme ran through the month
    }
    // 3–5 themes
  ],
  exercises: [
    {
      number: "01",
      title: "...",              // Imperative name, e.g. "The Five-Why Sprint"
      duration: "30 min",        // Realistic time commitment
      format: "Solo / Team",     // Who can do it
      desc: "...",               // What you actually do — specific, step-by-step enough to act on
      outcome: "..."             // What you walk away with
    }
    // 3–5 exercises
  ],
  closingQuote: {
    text: "...",
    attribution: "...",
    role: "..."
  }
}
```

**Month Summary sidebar label:** Displayed as `— March Summary` below all daily entries for that month, with a subtle gold tint to distinguish it visually from daily entries.

**Month Summary in Prev/Next nav:** Navigates sequentially — the last daily entry of the month links forward to the Summary, and the Summary links forward to the first day of the new month.

---

## Content Quality Standard

All content must meet the following bar before being added:

- **Pull quotes** must be verified against a primary source (published book, documented speech, or confirmed written record). No quotes that are "widely attributed" without a traceable origin.
- **Statistical or empirical claims** must be framed as observations, not stated as researched fact, unless a specific source can be cited.
- **Attribution** should identify the person and, where possible, the source work (e.g. *Wind, Sand and Stars*, 1939).
- When in doubt, use Opus 4.6 to validate before adding.

This standard exists because the blog is read by professional designers from varying backgrounds. Accuracy and integrity are non-negotiable.

---

## Automation — Where This Is Heading

The goal is to fully automate daily entry generation so the blog updates itself without manual intervention. The workflow would be:

1. A scheduled job calls the Claude API with a generation prompt
2. A validation step fact-checks quotes and attribution (secondary Claude call)
3. If validation passes, the new entry is appended to `index.html`
4. A notification confirms the entry was added (or flags it for manual review if validation fails)

### Options Evaluated

| Approach | Reliability | Mac must be on | Setup effort | Cost |
|---|---|---|---|---|
| **GitHub Actions + Node.js script** ⭐ | Excellent | No | Medium | Free |
| launchd + Node.js script | Good | Yes | Medium | Free |
| cron job | Fair | Yes | Low | Free |
| Make.com / Zapier | Excellent | No | Low | Free–$9/mo |
| macOS Shortcuts | Poor | Yes (unlocked) | Low | Free |

### ⭐ Recommended Path: GitHub Actions

Move the blog folder into a GitHub repository. A workflow file (`.github/workflows/daily-entry.yml`) runs on GitHub's servers every day at a scheduled time — your Mac does not need to be on.

**What the daily script does:**
1. Assembles a generation prompt with today's date and recent entry context for variety
2. Calls the Claude API — returns a structured JSON entry object
3. Runs a validation call (Opus 4.6) to fact-check quotes and attribution
4. If validation passes: appends the entry to `index.html`, commits and pushes the file
5. If validation fails: holds the entry, sends a notification for manual review
6. A GitHub Pages deployment (optional, one-time setup) means the live blog URL updates automatically every day

**On the last day of each month**, the script detects the date and switches to Month Summary generation mode:
1. Reads all entries from the current month out of `index.html`
2. Passes them to Claude with a summary prompt: synthesize major themes, generate 3–5 Design Exercises
3. Runs the same Opus 4.6 validation pass on the closing quote
4. Appends the summary entry (type: `"summary"`) — it renders with its own distinct layout automatically

**Additional benefit:** GitHub gives you full version history for every entry ever generated, and GitHub Pages can serve the blog as a public or private URL at no cost.

### When Ready to Build

The full implementation requires:
- [ ] Move `design-thinking-blog/` into a GitHub repository
- [ ] Write `scripts/generate-entry.js` (Node.js, ~150 lines)
- [ ] Write `.github/workflows/daily-entry.yml` (scheduling + script runner)
- [ ] Add `// ENTRIES_END` marker to `index.html` (script insertion point — already planned for)
- [ ] Store `ANTHROPIC_API_KEY` as a GitHub Actions secret
- [ ] Optional: enable GitHub Pages for a live public URL

Total setup: one focused session. Zero ongoing effort after that.

---

## Design System Reference

| Token | Dark | Light |
|---|---|---|
| Background | `#282523` | `#F5F0E8` |
| Background alt | `#2C2927` | `#EDE8DF` |
| Text | `#EDE5D8` | `#1E1A16` |
| Text muted | `#9E968D` | `#6B6158` |
| Accent (gold) | `#B8975A` | `#9A7A3A` |
| Keyline | `rgba(237,229,216,0.07)` | `rgba(30,26,22,0.09)` |
| Serif font | EB Garamond (Google Fonts) | — |
| Sans font | -apple-system, SF Pro Display, Inter | — |

---

*Started March 2026. Content Design Team.*
