# Design direction: CoAnswer homepage (DRAFT, pending visual approval)

Status: three candidate directions. None is locked. After the user approves a ChatGPT mockup, the chosen one becomes the final DESIGN.md and the other two are removed.

## Information architecture (all directions)

1. **Nav:** CoAnswer wordmark · Practice · Pricing · Our Story · Sign In (plus the primary action)
2. **Hero + live widget:** headline, subheadline, and the **"Answer one question out loud"** widget. Pick a category chip, read the question, record or type, see STAR marks and a level.
3. **What the score means:** a STAR breakdown of one sample answer, labelled *Sample*, plus the L3–L7 level ladder.
4. **Four training modes** in one labelled selector (Real-Time · Silent Accumulation · Spectator Critique · Reverse Interviewing), not four equal cards.
5. **Six categories:** Impact, Collaboration, Systems, Conflict, Growth, Surprise.
6. **Pricing:** Free $0 / Pro $39 / Premium $69, as listed on the site.
7. **Proof:** only claims the owner confirms. Testimonials keep name and role exactly as given.
8. **Close:** the widget again, with a different question ("Try another question").

User journey: lands → understands STAR scoring from the hero → answers one question (free question 1 of 3) → sees a marked-up result → /onboarding → plan choice later.

## Cliché kill list (banned)

1. **Dark-mode "AI starfield":** near-black ground, purple-to-orange gradient wordmark, glowing particle or constellation nodes, neon glows. The current site uses all of these.
2. **Floating fake-app window:** a tilted browser frame with red/yellow/green traffic-light dots and glassy metric tiles as the hero visual.
3. **Borrowed-prestige furniture:** an endless Fortune-500 logo marquee, initial-letter avatar testimonial cards, stock handshake/suit photography, robot or brain-circuit illustrations.

## Anti-slop rules (all directions)

- No gradients on text. No glassmorphism. No glow shadows. No emoji icons.
- No row of three equal feature cards. No centred-headline-over-cards template. No split hero with a device mockup.
- Figures use tabular numerals. Any sample data on screen is labelled *Sample*.
- One accent colour does the "act now" job. Nothing else uses it.
- Do not set Inter as the primary face. It is the incumbent's look.
- Copy is short, concrete and second person. No "unlock", "supercharge" or "revolutionize".

---

## Direction A: "The Annual Report" (assigned)

**Thesis:** CoAnswer users are aiming at Fortune 500 companies. The artifact those companies publish about themselves is the annual report. The page treats *your answer* as that report: audited, figured, charted.

- **Palette:** Bond White (warm uncoated paper, #F4F1EA) ground · Ledger Ink (blue-black, #141821) text · Graphite rule (#8A8C90) hairlines · **Audit Vermilion (#E0401B)**, used only for the primary action and the single key figure per section · Pale Ledger Sage (#DDE5D6) table fills behind confirmed STAR rows.
- **Type:** sharp high-contrast editorial serif for headlines (build: Newsreader Display, or GT Sectra if licensed) · Swiss neo-grotesk for UI and body (build: Hanken Grotesk) · tabular mono for every figure (build: IBM Plex Mono).
- **Geometry:** 12-column grid with a hard 3-column left index margin carrying section numbers (01 / 02 / 03) and running heads. Hairline rules, no cards, no rounded boxes (radius 2px max). Asymmetric hero: headline across columns 1–7, report spread across 6–12, overlapping.
- **Visual:** a black-and-white documentary portrait in the annual-report tradition (a candidate mid-sentence, rehearsing aloud at a kitchen table, window light). It is a stock/commissioned placeholder, labelled for replacement. Beside it, a "Statement of Answer" table: S/T/A/R rows with ✓/!, key figures 82 · L5 · 87% marked *Sample*, and the L3–L7 ladder drawn as a report bar chart.
- **Raise (from the declined cassette-deck challenger):** every training mode gets its own labelled position in one selector, so no function hides in a generic card.
- **Raise (from the declined 16mm-film challenger):** practice history and session results are banded in strict numbered rows, frame by frame.
- **Raise (from the declined Push Pin poster challenger):** each section has exactly one emblematic key figure as its anchor.
- **Risk:** it can read cold or "finance". The portrait and the vermilion action have to carry the warmth.

## Direction B: "The Red-Pen Proof" (Impeccable's pick)

**Thesis:** "Your Answers, Perfected" is an editing promise. The page is a galley proof of a candidate's answer, marked up by an editor: CoAnswer's AI.

- **Palette:** Galley Cream (#F3ECDD) paper with a faint baseline grid · Typewriter Black (#1B1A17) set text · **Editor's Red (#CF2A1E)** proof marks and the primary action · Non-Repro Blue (#4A78BC) margin tags (S, T, A, R) and AI notes.
- **Type:** bookish text serif for the answer itself (build: Source Serif 4) · narrow grotesk caps for UI labels (build: Archivo Narrow) · proof marks drawn as real vector proofreader symbols (caret, strike, circle, pilcrow), **not** a handwriting font.
- **Geometry:** one wide galley column offset left, a broad right margin where notes live, and margin tags hanging outside the text measure.
- **Visual:** the hero *is* the marked-up answer. "We" is circled with "I? (own the Action)". "A lot of" is struck through and flagged "vague". A result sentence is underlined with "quantify". A circled score sits at the foot: "82 · L5 · Sample".
- **Risk:** this is the most literal and most familiar reading of the brand line. Proof marks must stay legible as UI, not turn into decoration.

## Direction C: "The STAR Step Sequencer" (competitive challenger, rhythm-machine world)

**Thesis:** a strong STAR answer has rhythm: short Situation, short Task, long Action, a landed Result. The page is an early-80s step sequencer that plays your answer back as a pattern.

- **Palette:** Panel Charcoal (#27272B) ground (warm and matte, not the banned starfield) · step keys quartered Situation Red (#E2412E) · Task Orange (#F08A24) · Action Yellow (#F2C230) · Result Key-White (#EDE8DC) · silkscreen white labels · lit LEDs as the only glow.
- **Type:** wide grotesk silkscreen caps for labels (build: Archivo Expanded) · red segmented readout for score and level (build: DSEG7) · plain grotesk body.
- **Geometry:** a sixteen-step row runs the full width of the hero as the page's one unbroken line. Sections are pattern "banks" (A Modes, B Categories, C Pricing).
- **Visual:** a hardware-faithful panel with the candidate's answer as 16 lit steps, coloured by STAR component. The chase light sweeps during playback, and a weak step shows an unlit key with the note "Action too short".
- **Verdict:** competitive. It holds product clarity (STAR as timing) but loses audience identification against A.
- **Risk:** dark ground, and it could read as a music product unless the copy is very direct.

## Declined challengers (kept as raises, no mockup)

- Push Pin poster (flat candy illustration): declined. Kept: one anchor figure per section.
- ANSI BBS night board: declined, too close to the banned dark-tech look. Kept: numbered section exits.
- 16mm hand-processed film: declined. Kept: frame-by-frame numbered history rows.
- Bioluminescent plankton: declined, a variant of the banned starfield.
- Cassette-deck fascia: declined. Kept: one labelled position per training mode.

## Standing exit

The category standard played straight (a clean SaaS light page). Available on request; not recommended.

---

# Round 2 (bolder register, user-steered, 2026-12-02)

User brief: a showstopper unlike anything in the category that gets people talking, with an **AI video-avatar interviewer** at the centre. Every round-1 direction is eliminated.

Product grounding for the avatar: the site lists "Persona Video (30 min)" (Premium) and "5+ interviewer voices" (Pro). The homepage avatar is a taste of that feature, always labelled "AI interviewer", with captions on by default, muted autoplay, and a type-instead path. The owner must confirm whether CoAnswer's own Persona Video interviewer can be used on the homepage.

Shared conversion widget: **"Your interviewer is ready"**. The avatar asks one real category question on video. The visitor answers out loud (or types), and the page reacts to their answer in each world's own grammar. "Free question 1 of 3."

## R2-A: "Signal / Noise" (lead, by deal order): data-sublime field, pure black and white
- The interviewer appears as high-contrast monochrome video inside walls of hairline barcode columns. The visitor's voice draws a live sine lattice that splits into four frequency bands: S, T, A, R. Dense monospace figures run down the margin.
- Palette: pure black and pure white only. The primary action is a full inverted block. One full-frame inversion marks the moment the score lands.
- Type: one monospace face at data density, plus a monumental mono headline.
- Risk: cold and austere. Strobing must stop completely under reduced motion.

## R2-B: "On Air" (strongest alternate: beats the lead on audience identification and product clarity)
- The interview is a live broadcast. The avatar fills a studio feed with burned-in timecode, a REC light and a lower-third chyron. A news-style crawl at the foot reports live STAR feedback. Tracking noise in the feed clears as the answer gets sharper.
- Palette: studio black field, SMPTE bar primaries used only as functional colour (one colour per STAR component), and tally-light red for the live/primary action.
- Type: broadcast monospace timecode, condensed caps for the chyron, plain grotesk body.
- Risk: a dark ground. It differs from the banned purple starfield in being flat, matte and primary-coloured with no glow, but it must stay that way.

## R2-C: "Word Weather" (competitive: holds product clarity)
- Paper-white field. As the visitor answers the avatar, their words become matter. Owned, specific words ("I led", "cut churn 18%") condense into monumental black type. Vague words ("kind of", "a lot of", "we") break into grey rain and drift off the page.
- Palette: paper white, storm-letter black, rain grey, and one silver flash for words mid-transformation. The primary action is solid black.
- Type: one monumental grotesk that behaves as matter.
- Risk: the physics must never make text unreadable. Each transformation needs a plain-text log.

## Other round-2 verdicts
- Midnight transit map (career path as rail lines, L3–L7 as stations): competitive. Held back because the hand already has three full cards. Available on request.
- Particle-detector event display: declined, too close to the banned dark sci-fi look. Kept: confidence shown as line weight in score visuals.
- Cephalopod skin display: declined. Kept: a single flash colour marks only the active signal.

## Round 2 re-weighing: primary audience is job seekers (user, 2026-12-02)

- R2-B "On Air": still the strongest. Being put on the spot is universal to job seekers. Chyron and ticker copy changed to drop L-level jargon.
- R2-C "Word Weather": moves up to second. It reads in plain language for any job seeker.
- R2-A "Signal / Noise": moves down. The austere data-art look is the least relatable for a general job-seeker audience. It stays available.
- All options: "Level L3–L7" is reframed as "See what level your answer lands at", and the free questions are made prominent.

## Competitor read: liveinterview.ai (rendered 2026-12-02)

**What it sells (from its own copy):** real-time help *during* the actual interview. "Our AI Assistant delivers perfect responses in real-time as you interview." It "listens to the interviewer's questions" and shows "AI-generated answers displayed silently on your screen" on Zoom, Teams, Meet, Skype and Webex.

**Look:** white ground, Inter, electric-blue highlighted headline words, a pill badge above the H1, a fake window with traffic-light dots showing a question next to an AI suggestion, a pill CTA, an avatar stack with five stars, a "Hired at" logo wall, a stat band (200,000 / 10X / 93% / 50+) and a testimonial wall.

**Positioning wedge for CoAnswer:** the competitor hands you an answer during the interview. CoAnswer trains *your own* answer before it, with an AI interviewer to practise against. The homepage never shows an AI-written answer, only feedback on the visitor's own words.

**Additions to the kill list:**
- pill "AI-Powered …" badge above the headline
- accent-coloured words inside the headline
- avatar stack plus star row under the CTA
- a big-number stat band
- side-by-side "question / AI suggestion" panes

## Round 3: "The Call" (user steer, 2026-12-02: On Air, leaning toward a Teams/Zoom-style video call)

**Thesis:** the page is the video call the job seeker will actually sit in, as a rehearsal. The interviewer tile is the AI avatar. The call's own controls are the site's controls.

**Trade-dress rule:** the page uses generic video-call grammar only (participant tiles, self-view, control bar, captions, side panel). No Microsoft Teams or Zoom names, logos, icons, layouts copied one-to-one, or brand colours (no Teams indigo-purple, no Zoom blue).

**Positioning guard:** the competitor runs as an overlay on real Zoom/Teams calls. CoAnswer's call is labelled a rehearsal everywhere. The side panel is a Coach panel that gives feedback after the visitor answers, never suggested answers.

**Carried from On Air:** live captions colour-coded by STAR component, the timecode, and the "go live" energy.

**Palette:** call-room graphite (#1C1D20) frame, softer tile graphite (#2A2B30), warm white text (#F2EFE9). Accept/primary is "pick-up green" (#25B35A). Leave is a muted red used only on the hang-up control. STAR caption colours: S yellow #E8C21A, T cyan #19B5C8, A green #3DB04B, R magenta #C8338F.

**Type:** a clean, friendly UI grotesk (not Inter). Tabular mono for the timer and score.

**Variants:**
- A "In the Call": the hero is the full call layout.
- B "Incoming Call": the hero is a ringing call card from the AI interviewer (Accept = start the free question), with the call layout as the next section.

**Risk:** familiarity. A call UI can read as a product screenshot. The showstopper has to come from scale (a full-bleed call), the ringing moment, and live STAR captions.

**Open product question:** does CoAnswer's practice actually run in a video-call-style room? Unverified.
