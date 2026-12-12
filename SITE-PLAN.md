# langham.io: rebuild plan

**Decision:** the new site lives in a new `langham.io` repo. **langham.io** is the main domain, and anthonylangham.com permanently redirects (301) to it. The old `personal` repo stays live until the domain switches over, then it is archived.

## 1. Where things stand

### Your live site (www.anthonylangham.com)
- **Source:** the `anthony-langham/personal` repo, a fork of the **Astro Nano** template, deployed on Vercel (project `personal`).
- **Pages:** home, work, projects and blog (5 posts).
- **Problems:**
  - The blog takes up a third of the homepage. Its posts have typos, show raw `==highlight==` markup, have a broken image path, and one has a combative tone (the EHR post).
  - The homepage shows 2 of your 3 roles. The GP role is hidden, and nothing is listed after May 2024.
  - There is no CV, no PDF and no chat.
  - The site name is "anthony langham" in lowercase, and the description is just "Personal Site."
  - Spelling mixes UK and US forms ("focussed" next to "Analyzed"), and "babylon health" is lowercase.
  - The intro sounds generic ("thrive in ambiguity", "high-entropy problems").
- **Leftovers to clean up:**
  - `personalsite25` is an abandoned Next.js starter blog that still holds demo content (lorem ipsum, a "Stanford atmospheric sciences" bio). Archive it.
  - `anthony-langham.github.io` still has a `CNAME` for `www.anthonylangham.com`. Remove it so it can't clash with Vercel.

### ambrosino.io
**Yes, it's bespoke.** His code is public at `github.com/aa-io/site` (143 commits). It's custom built, not a template.

| Feature | How he does it |
|---|---|
| Stack | Next.js 15 (App Router), React 19, TypeScript, Tailwind 4, shadcn/ui, `next-themes` (dark/light), `motion` for the staggered fade-in, on Vercel |
| Content | Typed TS data files (`data/work.ts`, `licenses.ts`, `mentions.ts`, `links.ts`), plus MDX for two case studies |
| Homepage | A single column: name, a one-line title ("Founder, Design Engineer, Product Leader"), then **Latest** (logo cards), **Earlier**, **Licenses**, **Misc** (press and podcasts) and a row of icons |
| Chat (`/chat`) | Vercel AI SDK `streamText` with an OpenAI model. There's **no vector database**: one large system prompt holds all his work data and case-study text, with a few tools such as `getResume`. It has no rate limiting. |
| PDF | `/resume.pdf` is a one-page static file **made by hand in Apple Pages**, not generated |
| Socials | Icon-only links to LinkedIn, GitHub, X and Dribbble, with icons for the PDF and chat alongside |
| Extras | `llms.txt`, sitemap, Lighthouse CI, Vitest |

What makes it work is restraint more than technology: almost no prose, every line a fact (role, company, years, one outcome), and plenty of white space.

Don't copy the look itself. His font (Söhne) is a paid licence, and his README restricts reuse. Use the same ideas with your own design.

## 2. Target site

```
/            Name, one-line title, Latest, Earlier, Registrations, Projects, Selected mentions, socials, PDF, chat
/work/[slug] Optional short case studies (2–3 max), e.g. Suvera and Babylon
/chat        "Ask about Anthony": answers from your CV data only
/resume.pdf  One page, generated from the same data
```

**Remove:** `/blog`, its tags and RSS, and the "Let's connect" paragraph. Add 301 redirects from `/blog/*` to `/` so old LinkedIn shares don't break.

### The main design decision: one data file feeds everything
Put each fact once in `data/profile.ts`: roles, outcomes, registrations, projects, links. These all read from it:
1. the homepage
2. the case-study pages
3. the PDF (generated at build time, so it never drifts from the site)
4. the chat's system prompt

This improves on Ambrosino's setup, where his hand-made PDF and his site are maintained separately.

## 3. Stack recommendation

**Rebuild on Next.js and keep the domain on Vercel.** I don't recommend extending the Astro template:
- The chat needs a streaming server route and a React chat UI. The AI SDK and Next.js are the easiest route to both.
- You already use Next.js and the AI SDK (`chatbot`, `nextjs-ai-chatbot*`), so nothing here is new to you.
- The template's blog-first structure is the thing you're removing anyway.

| Concern | Choice |
|---|---|
| Framework | Next.js 15 App Router, TypeScript |
| UI | Tailwind 4, shadcn/ui (Button, Card, Sheet for the chat), `next-themes` |
| Type | Inter or Geist Sans, plus a serif for the name only (e.g. Newsreader). All free. |
| Motion | `motion`: one subtle staggered fade-in, nothing else |
| Chat | AI SDK v5 (stable) `streamText` with Claude Haiku 5.5 (`claude-haiku-5-5`): cheap and fast, which is plenty for CV Q&A |
| Abuse/cost control | Vercel BotID or Upstash rate limit (e.g. 20 messages per IP per day), max 5 tool steps, short `maxTokens` |
| PDF | `@react-pdf/renderer` script run at build that writes `public/resume.pdf` from `profile.ts`. The alternative is a print-styled `/resume` route captured with Playwright. |
| SEO | Metadata, OG image, `sitemap`, `llms.txt`, JSON-LD `Person` schema |

## 4. The chat, specifically
- **System prompt:** a short persona ("You answer questions about Dr Anthony Langham's professional background. Third person, concise, UK English."), the serialised `profile.ts`, and the text of the case studies. For your corpus, a whole-context prompt is simpler and more accurate than RAG.
- **Guardrails:** answer only from the provided data, and say "I don't know, email Anthony" otherwise. No medical advice. Refuse off-topic requests.
- **Tools:** `getResume`, which returns a PDF link card, and `getContact`.
- **UI:** suggested prompts ("What did he build at Suvera?", "Clinical safety experience?", "Is he open to roles?").
- **Logging (optional):** questions only, no PII, to learn what recruiters ask.

## 5. Copy: simplify and professionalise
Style rules: UK English throughout, one line per role, outcomes with numbers, no adjectives about yourself.

**Header (draft):**
> **Dr Anthony Langham**
> Clinician and product leader building safe healthcare software.

**Entries (draft, facts from your current site):**
- **[Current role, e.g. Continuo Health / Care Engineering]**, [Title], 2024–present. Needs your input.
- **Suvera**, Director, Medical Product & Service Delivery, 2021–24. Employee #6. Scaled a long-term-condition platform to 100k+ patients in 18 months; automation grew revenue 15% in 6 months.
- **Babylon Health**, Head of Clinical AI, 2016–17. Built the clinical AI team during hypergrowth; set up post-market SaMD surveillance.
- **NHS (UK) and Medicare (Australia)**, General Practitioner, 2007–present.

**Registrations** (the equivalent of his "Licenses"): GMC, AHPRA, and fellowships such as MRCGP and FRACGP. **Confirm the exact titles and numbers.**

**Projects:** tmdr, Care GraphRAG, NoteParser, ClaudeKit and the ambient scribe. One line each, linked to the repo or demo, with no subpages unless one has real depth.

**Mentions** (optional): talks, podcasts and press, if you have any. Otherwise leave the section out.

## 6. Delivery phases

| # | Phase | Output | Effort |
|---|---|---|---|
| 0 | Housekeeping | Archive `personalsite25`, remove the `CNAME` from `anthony-langham.github.io`, keep the current site live | 30 min |
| 1 | Content | `profile.ts` with final copy (needs your answers below) | 1–2 h with you |
| 2 | Scaffold | New repo, Next.js, Tailwind, shadcn and theme. Homepage from data, socials row, dark mode, OG/SEO | ½ day |
| 3 | PDF | Build-time one-page CV generated from data, linked from the homepage | ½ day |
| 4 | Chat | `/api/chat` route, system prompt from data, rate limit, chat UI as a page and/or slide-over | ½–1 day |
| 5 | Case studies (optional) | 2 short MDX pages (Suvera, Babylon) | ½ day |
| 6 | Launch | Vercel preview and review. Point langham.io at the new project, changing **only** the apex and `www` records and leaving the MX, SPF and DKIM email records alone. Redirect anthonylangham.com and `www` to langham.io (301), and `/blog/*` to `/`. Update LinkedIn, GitHub and the PDF links. Lighthouse check. Then archive `personal` and `personalsite25`. | 1–2 h |

## 7. What I need from you
1. Your **current role** since May 2024 (Continuo Health? Care Engineering?) and its title.
2. Exact **registrations and fellowships** to list.
3. Socials to show: LinkedIn, GitHub, email, and X (@anthonylangham)? Should care.engineering go in Projects or Socials?
4. Whether you want any **press, talks or podcasts** listed.
5. Whether you have a chat-model **API key** for the chat (Anthropic or OpenAI).
