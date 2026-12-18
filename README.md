# SK Portfolio

> Personal portfolio at heysachin.me with scroll-driven architecture deep-dives.

Personal portfolio live at https://heysachin.me (Next.js 14 App Router, TypeScript, Tailwind CSS, deployed on Vercel). It presents Sachin's work with scroll-driven architecture deep-dives for two flagship projects — **SentinelLink** (real-time emergency coordination platform) and **EduArchive** — alongside hero, projects, skills, story and contact sections. Content is driven by `content/profile.json`.

## Features

- Scroll-driven story components (`components/story/`) for SentinelLink and EduArchive
- Project showcase with live/GitHub links and measurable outcomes
- Skills, experience and philosophy sections
- Theme toggle via next-themes and motion-powered animations (Framer Motion)
- Profile data in `content/profile.json`; assets in `public/`
- Responsive Tailwind layout; TypeScript with `typecheck` script
- Agent docs at root (`AGENTS.md`, `GEMINI.md`) and `docs/` folder

## Tech Stack

- Next.js 14 (App Router)
- React
- TypeScript
- Tailwind CSS
- motion (Framer Motion)
- next-themes
- lucide-react
- tailwind-merge
- clsx

## Project Structure

```text
.agents/
  rules/
  skills/
  workflows/
app/
  error.tsx
  globals.css
  layout.tsx
  not-found.tsx
  opengraph-image.tsx
  page.tsx
  robots.ts
  sitemap.ts
components/
  story/
  beyond-code-section.tsx
  contact-section.tsx
  experience-skills-section.tsx
  footer.tsx
  header.tsx
  hero.tsx
  projects-section.tsx
  skills-section.tsx
  theme-provider.tsx
  theme-toggle.tsx
  track-record-section.tsx
content/
  profile.json
docs/
  previews/
  DESIGN_BRIEF.md
  PLAN.md
lib/
  content.ts
  utils.ts
public/
  media/
  resume.pdf
.gitignore
AGENTS.md
GEMINI.md
README.md
README.old.md
next-env.d.ts
next.config.mjs
package.json
postcss.config.mjs
tailwind.config.ts
... +1 more files
```

## Getting Started

### Prerequisites

- Node.js 18+ and npm

### Installation

```bash
npm install
```

### Run

```bash
npm run dev        # Next.js dev server (http://localhost:3000)
npm run build      # production build
npm start          # start production server
npm run typecheck
npm run lint
```

## Usage

- Update `content/profile.json` and `public/` assets to change content.
- Story sections live in `components/story/`; pages in `app/`.

## Notes

- Original README (project structure, featured projects and feature list) is preserved as `README.old.md`.

## Links

- **Repository:** [https://github.com/mrtopr/SK_portfolio](https://github.com/mrtopr/SK_portfolio.git)
- **Category:** Portfolios
- Live site: https://heysachin.me
