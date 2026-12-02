# Product: CoAnswer (DRAFT, planning only, no code)

<!-- Draft for the CoAnswer redesign. Stored apart from the KESTO repo's root PRODUCT.md on purpose. -->

## Source

Pulled from a headless-browser render of https://coanswer.ai/ on 2026-12-01. Everything under "Evidence on hand" appears on that page. **None of the figures or testimonials have been independently verified.**

## Platform

Web. Marketing homepage (Persuade mode). The product app lives at /onboarding, /training, /live/*, /dashboard.

## Name and lines (verbatim from site)

- Name: **CoAnswer**
- Tagline: "Your Answers, Perfected"
- Descriptor (page title): "AI Interview Prep"
- Hero copy: "Master behavioral interviews with AI-powered STAR analysis. Get instant feedback, track your readiness, and land your dream offer."

## What it does (from site copy)

- AI analysis of spoken behavioral-interview answers against **STAR** (Situation, Task, Action, Result), flagging each component as detected or missing.
- Live transcription, vague-language detection, personalized tips, company-specific calibration.
- **Level calibration** on an L3–L7 ladder ("against FAANG interview standards").
- Readiness score (sample on site: Overall 82 · Level L5 · Ready 87%).
- Six practice categories: Impact (Leadership & Results), Collaboration (Influence & Teamwork), Systems (Architecture & Scale), Conflict (Resolution & Growth), Growth (Learning & Adaptability), Surprise (Random Challenge).
- Four training modes: Real-Time Feedback, Silent Accumulation, Spectator Critique, Reverse Interviewing.

## Pricing (as listed on site)

| Plan | Price | Includes |
|---|---|---|
| Free | $0/mo | 3 questions total, basic STAR feedback, 1 training mode, level calibration |
| Pro ("Most popular") | $39/mo | Unlimited questions, all 4 modes, 5+ interviewer voices, résumé & JD tailoring, progress tracking |
| Premium | $69/mo | Everything in Pro, Persona Video (30 min), session recordings, Final Mock protocol, priority support |

## Users

- **Primary audience: job seekers.** Stated by the user on 2026-12-02. This is the main target, broader than candidates for big-tech roles.
- They need to prepare for behavioral interviews in any industry. The site lists tech, healthcare, finance, energy, retail, logistics and more.
- [Inference] Many are anxious, short on time and practising alone. This comes from the site's "from anxious to offer-ready" line, not from user research.
- Copy rule: speak plain job-seeker language. Tech-ladder jargon (L3–L7, FAANG) is explained or kept secondary, never headlined.

## Evidence on hand (site-stated, UNVERIFIED)

- "10,000+ candidates who landed offers at Fortune 500 companies" / "10K+ Active Users"
- "87% Offer Rate", "2.3s Avg Feedback", "4.9 User Rating"
- Testimonials: Alex M. (SWE @ Google, "L5 Offer"), Jordan T. (Analyst @ JPMorgan, "Promoted to VP"), Priya R. (PM @ Meta, "Landed E6")
- A logo wall of Fortune 500 company names ("Our users work at…")

**Rule:** the redesign does not invent new figures. Before build, the owner confirms which of these claims can be substantiated. The logo wall must not suggest that those companies endorse or partner with CoAnswer.

## Conversion goal

Get a visitor to **answer one real question out loud on the homepage** and see their STAR breakdown. That spends the first of the 3 free questions and leads into /onboarding. Pricing comes second.

## Accessibility

WCAG 2.2 AA. Text and keyboard path for the voice widget (type the answer instead). Visible focus. Reduced motion. Touch targets ≥ 44px.
