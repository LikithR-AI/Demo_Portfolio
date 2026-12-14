# Personal Portfolio Website — Master Planning Document (Modern Minimalism)

> **Owner:** Likith Reddy  
> **Status:** Planning-Only Specification (Implementation-Ready)  
> **Architecture:** Pure Static Website (HTML5, CSS3, Vanilla JavaScript)  
> **Design Philosophy:** Modern Minimalism (Apple · Linear · Vercel · Stripe Editorial)

---

## 1. Design Philosophy

This portfolio is designed around **Modern Minimalism**—combining the clarity and restraint of Apple, the precision of Linear.app, the crispness of Vercel, and the editorial poise of Stripe.

### Core Principles
- **Sophisticated Restraint:** Generous whitespace, clean alignment, and deliberate typography do the heavy lifting instead of decorative clutter.
- **Technical Elegance:** Feels like an independent researcher and systems engineer's studio—intelligent, calm, and focused.
- **Subtlety Over Spectacle:** Minimal `1px` borders, soft elevation shadows, consistent corner radii (`8px–12px`), and restrained lavender/violet accents.
- **Explicitly Avoided:** Neo-Brutalism (thick black borders/hard shadows), excessive animations, pervasive glassmorphism, heavy gradients, neon/cyberpunk aesthetics, and overcrowded dashboards.

---

## 2. Complete Color System

A refined, low-saturation lavender and violet palette with accessible light and dark modes. Colors are used sparingly—primarily for subtle interactive states, focus indicators, and key calls to action.

| Role | Light Mode HEX | Dark Mode HEX | Usage |
| :--- | :--- | :--- | :--- |
| **Primary Background** | `#FAF9FC` | `#15131B` | Main page canvas |
| **Secondary Background / Surface** | `#F1EDF8` | `#211D29` | Cards, subtle section bands, pill backgrounds |
| **Primary Accent** | `#9475D5` | `#9475D5` | Primary CTAs, active indicators, subtle highlights |
| **Secondary Accent** | `#B7A0E8` | `#B7A0E8` | Hover states, secondary badges, focus rings |
| **Deep Violet** | `#62439B` | `#B7A0E8` | High-contrast accent text, active links |
| **Primary Text** | `#19171F` | `#FAF9FC` | Headings, body copy |
| **Secondary Text** | `#77727F` | `#A8A2B3` | Subtitles, metadata, captions |
| **Borders & Dividers** | `#E8E3EF` | `#2E2938` | Crisp `1px` hairlines on cards and sections |

---

## 3. Typography System

Clean, modern sans-serif typography with minimal font weights (`400`, `500`, `600`) and comfortable reading rhythm.

- **Primary Font Family:** `Inter` or `Geist` (clean UI & editorial body copy)
- **Display / Headings:** `Plus Jakarta Sans` or `Space Grotesk` (weight `600`, tight tracking `-0.025em`)
- **Monospace (Metadata / Tags):** `JetBrains Mono` or system monospace (weight `400–500`, used sparingly for status/tech tags)

### Type Scale
- **Hero H1:** `clamp(2.5rem, 5vw, 4rem)`, `line-height: 1.08`, `letter-spacing: -0.03em`
- **Section H2:** `clamp(1.75rem, 3vw, 2.25rem)`, `line-height: 1.2`, `letter-spacing: -0.02em`
- **Card H3:** `1.25rem`, `line-height: 1.3`
- **Body:** `1rem` (`16px`–`17px`), `line-height: 1.65`, `max-width: 65ch`
- **Small / Metadata:** `0.8125rem` (`13px`)

---

## 4. Website Information Architecture

A focused, single-page editorial flow with sticky top navigation and optional light/dark mode toggle:

1. **Navigation Bar** (Sticky, minimal)
2. **Hero Section** (`#hero`)
3. **About Me** (`#about`)
4. **Featured Projects** (`#projects`)
5. **Research Interests** (`#research`)
6. **Technical Skills** (`#skills`)
7. **Education & Experience** (`#education`)
8. **Contact** (`#contact`)
9. **Footer**

---

## 5. Section-by-Section UI Descriptions

### A. Navigation
- **Content:** Personal name/logo (`Likith Reddy`), links (`About`, `Projects`, `Research`, `Resume`, `Contact`), and a minimal Light/Dark mode toggle.
- **Appearance:** Sticky top bar (`64px` height) with subtle `1px` bottom border (`#E8E3EF`), translucent/clean background, and smooth color transitions on hover.

### B. Hero Section
- **Headline:**
  > *"Building Intelligent Systems.  
  > Exploring the Frontiers of Technology."*
- **Supporting Description:**
  > *"I'm Likith Reddy, a Computer Science and AI & ML student interested in Artificial Intelligence, Advanced Computing, and Space Technology."*
- **Elements:**
  - Subtle availability/focus indicator pill (e.g., `B.Tech CSE (AI & ML) · 3rd Year · Open to Research Internships`).
  - Professional profile image placeholder (cleanly framed, `12px` radius, subtle `1px` border).
  - Primary CTA: `View Projects` (`#9475D5` / `#62439B`).
  - Secondary CTA: `Download Resume` (subtle bordered button).

### C. About Me
- **Content:** Editorial-style introduction communicating Likith's first-principles engineering mindset, technical interests (AI/ML, systems, aerospace, quantum), learning journey, and long-term ambition to become a research scientist and establish an R&D organization.
- **Appearance:** Clean 2-column or centered editorial layout (`65ch` max-width) with generous vertical breathing room.

### D. Featured Projects
- **Showcase:**
  1. **ORBIT** — Spacecraft Intelligence (*Telemetry analysis, satellite fleet health, anomaly detection, predictive health, digital twins*).
  2. **CICADA** — AI-powered AIOps (*Intelligent infrastructure monitoring, incident analysis, observability, distributed cloud architecture*).
  3. **OOPS.X-Ray** — Mobile-first DevOps and SRE (*"AI PROPOSES. EVIDENCE SUPPORTS. HUMANS APPROVE." Production incident triage from mobile*).
  4. **404: Planet Not Found** — Exoplanet Detection (*ISRO Bharatiya Antariksh Hackathon 2026; noisy astronomical light curves, signal processing, transit detection, ML*).
- **Card UI:** Clean `1px` bordered cards (`12px` radius, subtle shadow on hover) containing:
  - Project title & short description
  - Project status pill (*Under Development*, *Research Exploration*, *Hackathon Concept* — confirm exact status before launch)
  - Technology tags
  - GitHub link placeholder & Case study link placeholder

### E. Research Interests
- **Content:** Minimal 2x3 grid covering:
  1. Quantum Computing
  2. Artificial Intelligence
  3. Spacecraft Intelligence
  4. Astrophysics
  5. Systems Programming
  6. Advanced Computing
- **Framing:** Presented as active areas of study and research interest, not completed publications.

### F. Technical Skills
- **Content:** Organized into clean categories (Programming Languages, Frontend, Backend, AI & ML, Databases, Systems & Infrastructure, Developer Tools) with subtle visual indicators distinguishing **Core / Applied** skills from **Explored / Learning** technologies.

### G. Education and Experience
- **Content:** Minimal vertical timeline / editorial layout covering:
  - B.Tech in CSE (AI & ML), 3rd Year Undergraduate *(Institution name & graduation year: requires confirmation)*.
  - Relevant ML & CS coursework, NPTEL learning *(verified titles only)*.
  - ISRO Bharatiya Antariksh Hackathon 2026 participation.

### H. Contact
- **Content:** Simple, high-clarity closing section with:
  - Email placeholder (`mailto:` + copy-to-clipboard button)
  - GitHub link placeholder
  - LinkedIn link placeholder
  - Resume download link

---

## 6. Component Design Specifications

- **Cards:** `background: var(--bg-surface)`, `border: 1px solid var(--border-color)`, `border-radius: 12px`, `padding: 24px–28px`, subtle `box-shadow: 0 1px 3px rgba(25, 23, 31, 0.04)` lifting gently on hover.
- **Buttons:** `height: 42px`, `padding: 0 20px`, `border-radius: 8px`, `font-weight: 500`, smooth `150ms ease` background/border transition.
- **Status Pills:** `font-size: 12px`, `padding: 4px 10px`, `border-radius: 999px`, `background: var(--bg-secondary)`, `color: var(--deep-violet)`.

---

## 7. Interaction Specifications

- **Smooth Scrolling:** Native CSS `scroll-behavior: smooth` (disabled when `prefers-reduced-motion: reduce`).
- **Hover States:** Subtle `150ms–200ms` border-color and elevation transitions on cards and buttons.
- **Subtle Reveal Animations:** Lightweight `IntersectionObserver` fade-up (`opacity: 0 -> 1`, `translateY(12px -> 0)`) that never blocks content or hurts performance.
- **Responsive Navigation:** Collapses cleanly into a minimal mobile drawer below `768px`.
- **Accessible Light/Dark Mode:** Respects `prefers-color-scheme` by default with a manual toggle persisted in `localStorage`.

---

## 8. Responsive Design Specifications

- **Desktop (`>= 1200px`):** `1140px` max container, 2-column project grid, 3-column research grid.
- **Laptop (`1024px – 1199px`):** `960px` container, comfortable side padding (`32px`).
- **Tablet (`768px – 1023px`):** 2-column grids, compact navigation.
- **Mobile (`< 768px`):** Single-column stack, `20px` horizontal padding, minimum `44px` touch targets, readable `16px` base body text.

---

## 9. Static Website Architecture & Folder Structure

- **Constraints:** Pure HTML5, CSS3, and Vanilla JavaScript. No backend, no database, no authentication, no APIs, no build step required. Deployable directly to **GitHub Pages**.

```text
portfolio/
├── index.html
├── assets/
│   ├── css/
│   │   ├── reset.css
│   │   ├── tokens.css      # Light/Dark mode variables & typography scale
│   │   └── main.css        # Layout, components, responsive rules
│   ├── js/
│   │   └── main.js         # Theme toggle, mobile nav, subtle reveal, copy email
│   ├── images/             # Profile image placeholder & optimized assets
│   └── docs/
│       └── Likith_Reddy_Resume.pdf
├── favicon.svg
├── robots.txt
└── README.md
```

---

## 10. Development Milestones

1. **Phase 1 — Content & Asset Confirmation:** Confirm institution name, email, GitHub/LinkedIn URLs, exact project statuses, and add profile photo + resume PDF.
2. **Phase 2 — Design Tokens & Skeleton:** Implement `tokens.css` (light/dark palette, typography) and semantic `index.html`.
3. **Phase 3 — Section & Component Styling:** Build all sections in `main.css` with Modern Minimalist spacing, `1px` borders, and subtle shadows.
4. **Phase 4 — Interactions & Accessibility:** Add `main.js` (theme toggle, mobile menu, reveal observer, copy email) and verify keyboard/screen-reader accessibility.
5. **Phase 5 — QA & Deployment:** Test across desktop, tablet, and mobile viewports; run Lighthouse audit; deploy to GitHub Pages.

---

## 11. Final Design Checklist

- [ ] Light (`#FAF9FC`) and Dark (`#15131B`) modes implemented with accessible contrast.
- [ ] Generous whitespace, `1px` borders (`#E8E3EF`), and subtle shadows—zero Neo-Brutalist or neon clutter.
- [ ] All 4 featured projects (*ORBIT*, *CICADA*, *OOPS.X-Ray*, *404: Planet Not Found*) include status, tags, and GitHub/case-study placeholders.
- [ ] Unconfirmed personal details (email, social links, institution, resume PDF) clearly flagged and updated before launch.
- [ ] Pure static build verified for GitHub Pages deployment.
