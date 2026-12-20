# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Recruiters, hiring managers, and technical leads evaluating Tomas Bitvinskas for AI automation, AI engineering, machine learning, and related software roles. They need to quickly understand what he built, what it achieved, and how to contact him. Technical readers can use project details to assess his engineering depth.

## Product Purpose

Serve as a high-signal, accessible, and interactive curriculum vitae / portfolio that demonstrates both practical AI engineering depth and full-stack execution. Success is defined by visitors quickly finding relevant project outcomes, skill competencies, and contact methods to initiate interview conversations.

## Positioning

An AI engineer focused on workflow automation, AI assistants, document processing, and systems integration. His experience also includes applied computer vision and robotics, full-stack development, and autonomous-driving research at VILNIUS TECH.

## Operating Context

- Evaluated across desktop and mobile screens by recruiters during screening.
- Often viewed in fast scanning mode (scanning keywords, project titles, tech stack badges, and impact metrics) or in detailed reading mode.
- Operates as a fast, zero-dependency static web application hosted on GitHub Pages or static CDN.

## Capabilities and Constraints

- **Bilingual Delivery:** First-class instant language switching (Lithuanian LT and English EN) managed via clean clientside state without full-page reload.
- **Static Performance:** Pure HTML, CSS, and vanilla JS runtime with zero external runtime bundle dependencies, and no build step. Bytes arrive in well under a second.
- **Arrival is authored, and it is priced in milliseconds.** The page boots as a sequence: the name, then the identity rail, then the reading stage at `--boot-stage`, then the figures. Stage content in the first viewport is held at `opacity: 0` by a `backwards` fill until that token fires, so `--boot-stage` *is* the page's Largest Contentful Paint — the LCP element is `#about-content`, the profile paragraph. The boot ran at 3300ms and measured **LCP 4384ms**, inside the >4000ms *poor* band rather than merely past the 2500ms *good* one. It now runs at **1800ms** and measures **LCP 2364ms** (median of three cold foreground runs: 2352 / 2364 / 2656), FCP 228–496ms, CLS 0.0004–0.0029 — under the *good* threshold with the choreography and its reading order intact. Two paths still opt out and render immediately: `prefers-reduced-motion`, and any load that starts in a background tab, where `playEntrance()` defers arming. This number is measured, never estimated: changing `--boot-stage` means re-measuring LCP, not re-reasoning about it.
- **Light and Dark:** A theme toggle sits beside the language switch. The opening state is the visitor's remembered choice, or their OS `prefers-color-scheme` when they have not chosen — decided by an inline script before the first paint, so a dark-mode visitor never gets a white flash. Printing is unaffected in either theme: the print stylesheet re-declares the palette, so a CV printed from dark mode is the same sheet as one printed from light.
- **High-Density Scanability:** Clear visual hierarchy, structured project bullet points, chronological education/experience blocks, and accessible interactive touchpoints.
- **Accessibility:** Keyboard-navigable language toggles, ARIA labeling, semantic structure, high color contrast, and responsive layout scaling.

## Brand Commitments

- **Tone & Identity:** Professional, modern, technically sharp, polished, and authentic.
- **Visual Clarity:** Crisp typography (Inter / Merriweather Sans), balanced contrast, structured information grouping, and clean modern aesthetics.

## Evidence on Hand

- Current codebase in index.html, lang.js (complete bilingual copy dictionary), and output.css.
- Profile photograph (`profile-source.jpg`, 1536x2048). `profile-400.jpg` and `profile-full.jpg` are cut from it: the first is a head-and-shoulders crop for the rail's 152px circle, the second keeps the whole frame for the modal. Regenerate both from the master rather than editing them.
- Education covers completed bachelor's studies in Artificial Intelligence Systems and ongoing master's studies in Artificial Intelligence Engineering at VILNIUS TECH. The [knowledge base](TOMAS_KNOWLEDGE_BASE.md) records the source differences for the exact grade.
- Applied experience includes compliance and team automation at Copla, computer vision and robotics at NNCODE, and autonomous-driving research in BeamNG.tech. The portfolio also covers CareerCopilot, image search, face check-in, and Etsy pricing review.
- Profile and project evidence are summarized in the [LinkedIn audit](LINKEDIN_PROFILE_AUDIT.md) and [GitHub audit](CV_GITHUB_PROFILE.md).

## Product Principles

1. **Proof Over Fluff:** Highlight concrete technical tools, real project architectures, and measurable results.
2. **Instant Scanability:** Enable recruiters to absorb core qualifications within seconds.
3. **Bilingual Parity:** Ensure complete semantic and visual parity across LT and EN views.
4. **Zero-Lag Performance:** Keep the footprint lightweight, responsive, and robust across all devices.
