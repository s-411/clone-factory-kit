# Clone-Spec Skill

## Purpose
Extract a functional screen-by-screen spec from a folder of numbered app screenshots. Outputs `app-references/clone-spec.md` — describing each screen's purpose, layout pattern, visible copy, interactive elements, implied state, and transitions.

**Not a pixel-perfect cloner.** The spec captures what each screen does. How it looks is the target theme's job.

---

## When to Use
Between Stage 1 (repo + kit installed) and the `design-to-theme` prompt. Run BEFORE `design-to-theme` and BEFORE Goal 1.

Skip for non-clone apps — use `onboarding-planner` instead.

---

## Inputs

### Required
- `app-references/screens/` — numbered image files named `screen-N.<ext>` where `N` is an integer (1, 2, … 60). Extensions: `.png`, `.jpg`, `.jpeg`, `.webp`. Zero-padding is optional — the skill parses the integer out of each filename and sorts numerically.

### Optional (recommended)
- `app-references/clone-spec-context.md` — single-page user note: app being cloned, audience, vertical, core feature loop. Used to disambiguate when a screen alone is unclear. Template available at `templates/clone-spec-context.template.md` in this kit.

---

## What This Skill Does

1. List `app-references/screens/`. For each file matching `screen-(\d+)\.(png|jpg|jpeg|webp)`, extract the integer `N`. Sort files by `N` numerically (NOT lexicographically — `screen-2` comes before `screen-10`).
2. Read `clone-spec-context.md` if present.
3. For each screenshot in numeric order:
   - Classify type: `splash` | `onboarding` | `paywall` | `auth` | `main` | `modal` | `settings` | `empty-state`
   - Extract visible copy **verbatim** — every heading, subhead, body, button, helper text, error message
   - Identify interactive elements + on-tap behavior
   - Describe layout pattern (no pixel dimensions)
   - Identify implied state reads/writes
   - Default-assume linear transition (N → N+1) unless screenshot shows branching
4. Write `app-references/clone-spec.md` per template below.
5. Print terminal summary: total screens, breakdown by type, open question count.

---

## Rules

- **Don't invent.** If a transition isn't determinable, flag it. If a button's destination is unclear, flag it. If layout intent is ambiguous, flag it.
- **Copy is verbatim.** Capture exactly as shown — including typos, casing, punctuation. Downstream agents may polish; the spec captures truth.
- **Pattern, not pixels.** "Centered hero + single CTA" / "stacked list of 4 selectable tiles" / "form with 3 fields above CTA" — never "headline at 56px, padding 32px".
- **State implied, not assumed.** A screen with "What's your goal?" + 4 options implies `writes goal: string from {opt1, opt2, opt3, opt4}`. If multi-select vs single-select isn't visually obvious, flag.
- **Permission prompts get flagged.** Any iOS permission screen (notifications, camera, contacts, ATT, photos) gets a flag listing the required `Info.plist` privacy string + key. Propose the string for user approval.
- **Auth screens get flagged.** Clone-factory default = Local Stack Profile (no auth). Auth/sign-up screens are LATER.md candidates — flag for user decision.
- **Paywall screens captured but deferred.** Include in spec with note: `BUILD_PHASE: skip-link only — RevenueCat in LATER.md`. Goal 3 builds visual paywall with working skip; real payment wiring is post-TestFlight.

---

## Stop Conditions

- `app-references/screens/` missing → STOP, tell user to drop screenshots in
- Fewer than 5 screen files matching `screen-N.<ext>` pattern → STOP, confirm not a mistake (or files are named differently than the expected pattern)
- Files exist but none match `screen-N.<ext>` pattern → STOP, list filenames found and ask if rename is needed
- More than 80 screenshots → STOP, confirm scope (may need batching)
- Gaps in numbering (e.g. screen-1, screen-2, screen-4 — no screen-3) → flag in summary but do not stop; document the gap

---

## Self-Verification (before declaring complete)

- Every screenshot in `app-references/screens/` has a corresponding screen entry
- Every screen entry has all required fields (or `flag: see QN` placeholder)
- Open Questions section populated (or explicit "no ambiguities found")
- Summary at top reflects actual counts
- Numbering gaps (if any) are documented in the summary

---

## Output Template — `app-references/clone-spec.md`

```markdown
# Clone Spec — <APP_NAME>

> Generated from `app-references/screens/` by `clone-spec` skill.
> Resolve all entries in "Open Questions" before triggering Goal 1.

## Summary
- Total screens: <N>
- Breakdown: <N> onboarding · <N> main · <N> paywall · <N> modal · <N> other
- Numbering gaps: <list if any, else "none">
- Open questions: <N>

## Flow Overview
Linear 1 → <N>, with branches at:
- screen-4 — multi-select gates next screen
- screen-17 — paywall (skip → 18, purchase → 19)
- screen-23 — permission prompt (allow/deny both → 24)

---

## Screens

### screen-1 — `splash`
- **Type:** splash
- **Purpose:** App launch, brand reveal
- **Layout:** Centered logo + tagline + auto-advance
- **Copy:**
  - Wordmark: "<APP_NAME>"
  - Tagline: "<verbatim>"
- **Inputs:** none
- **Interactive elements:** none (auto-advances)
- **State:** none
- **Transitions:** auto → screen-2 after ~1.5s
- **Visual notes:** Background = bg-base, logo centered
- **Flags:** none

### screen-2 — `welcome`
- **Type:** onboarding
- **Purpose:** Hook — set value expectation
- **Layout:** Full-bleed hero image + headline + subhead + single CTA at bottom
- **Copy:**
  - Headline: "<verbatim>"
  - Subhead: "<verbatim>"
  - CTA: "<verbatim>"
- **Inputs:** none
- **Interactive elements:**
  - CTA → screen-3
- **State:** none
- **Transitions:** CTA → screen-3
- **Visual notes:** Hero may need scrim for headline legibility
- **Flags:** none

### screen-4 — `goal-selection`
- **Type:** onboarding
- **Purpose:** Capture primary goal — feeds personalization downstream
- **Layout:** Heading + subhead + 4 selectable tiles + Continue CTA (CTA disabled until selection)
- **Copy:**
  - Heading: "What's your goal?"
  - Subhead: "Pick what matters most"
  - Tile 1: "<verbatim>"
  - Tile 2: "<verbatim>"
  - Tile 3: "<verbatim>"
  - Tile 4: "<verbatim>"
  - CTA: "Continue"
- **Inputs:**
  - `goal` — selection from {tile1_slug, tile2_slug, tile3_slug, tile4_slug} — see Q1 for select mode
- **Interactive elements:**
  - Tiles 1–4 → selection (visual highlight)
  - CTA → screen-5 (when selection made)
- **State:** writes `onboarding.goal`
- **Transitions:** CTA → screen-5
- **Visual notes:** Selected tile uses accent-default border per Design_System.html
- **Flags:**
  - Q1 — single-select or multi-select? One tile highlighted in screenshot, pattern unclear.

[… continues for every screen …]

---

## Open Questions

> Resolve before triggering Goal 1. Defaults shown; reply with overrides or "OK to defaults".

1. **Q1 — screen-4 selection mode.** Single-select or multi-select for "What's your goal?" Affects state shape (string vs string[]) and visual feedback. **Default:** single-select.

2. **Q2 — screen-12 sliders.** Two sliders side-by-side — interlocked or independent? Cannot tell from screenshot. **Default:** independent.

3. **Q3 — screen-17 paywall.** Skip link visible? Text cut off at bottom. **Default:** assume visible skip per kit convention (LATER.md captures real payment wiring).

4. **Q4 — screen-23 ATT prompt.** Requires `NSUserTrackingUsageDescription` in `Info.plist`. **Proposed string:** "We use this to personalize your experience and improve recommendations." [approve or override]

5. **Q5 — screens 38–42 auth.** Email + password sign-up screens. Clone-factory default = Local Stack Profile (no auth). **Options:**
   - (a) Park in LATER.md, skip screens — recommended for v1 TestFlight
   - (b) Switch app to Convex profile — heavy lift
   - (c) Build screens with stubbed auth — REJECTED (App Store rejection risk)
   **Default:** (a)

---

End of spec.
```

---

## Notes for the agent invoking this skill

- Read images directly — no MCP needed (Claude Code reads PNG/JPG/WebP natively)
- Process screens in a single pass, then write the file — don't write incrementally
- After writing, run `wc -l app-references/clone-spec.md` and confirm it's substantial (60 screens ≈ 600–800 lines)
- Print terminal summary at the end so user can sanity-check counts before proceeding

Terminal commands you produce must assume the terminal is already in the repo root — never prefix with `cd <repo>`. `cd` is only acceptable to move into a subdirectory of this repo.

When complete, return a summary of what you changed, files touched, and any issues encountered.
