# CLONE_PROMPTS.md — Clone Factory Prompt Library

> Companion to `PROCESS_GUIDE.md` and `PROMPTS.md` (from `drop-in-kit`), scoped to clone-factory builds.
> Use when shipping a clone of an existing app via screenshots + a Claude Design system export.
> Standard apps continue to use `PROMPTS.md` from the standard kit.

---

## Pipeline shape for clone-factory builds

```text
Stage 1       → kit installs (both drop-in-kit + clone-factory-kit)
Drop assets   → app-references/screens/         (screen-1.png … screen-N.png)
                app-references/Design_System.html
                app-references/fonts/           (font files referenced by HTML)
                app-references/clone-spec-context.md   (optional, recommended)

Stage 1.5a    → /skill clone-spec
                Output: app-references/clone-spec.md
                User resolves "Open Questions" section before continuing.

Stage 1.5b    → Prompt 0 — design-to-theme
                Output: src/theme/theme.ts, assets/fonts/, font loading wired
                [checkpoint: theme smoke test on Expo Go]

Goal 1        → Prompt 1 — Onboarding scaffold (5–8 screens)
                [checkpoint: tap through on Expo Go]

Goal 2        → Prompt 2 — Rest of onboarding + paywall + MainAppShell stub
                [checkpoint: full flow + paywall skip on Expo Go]

Goal 3        → Prompt 3 — Functional main app
                [checkpoint: end-to-end walkthrough on Expo Go]

Stage 7+      → Standard pipeline (icon, polish, Sentry, build, TestFlight)
```

## Hand-off discipline

Each goal ends with `/skill self-check` + `/skill app-store-approval` audit. User verifies on Expo Go before unblocking the next prompt. Four checkpoints total (theme + 3 goals). Three App Store audits surface rejection risks progressively, not at the end.

## File conventions

- **Screenshot folder:** `app-references/screens/`
- **Screenshot filenames:** `screen-1.png`, `screen-2.png`, … `screen-N.png` (any of `.png`, `.jpg`, `.jpeg`, `.webp`). The `clone-spec` skill parses the integer out and sorts numerically.

---

## Prompt 0 — `design-to-theme`

Run after `clone-spec` skill completes and Open Questions are resolved. Before Goal 1.

````
SKILLS: Use design-consistency. Optionally building-native-ui for the smoke test
screen.

Read CLAUDE.md and app-references/Design_System.html.

PRECONDITIONS — STOP if any fail:
- app-references/Design_System.html must exist
- Font files referenced in Design_System.html must be present in EITHER:
    app-references/fonts/   (canonical drop location)
    assets/fonts/           (if user pre-placed them)
  If missing, STOP and list exactly which font filenames are required and
  where they're expected.

---

YOUR JOB: Generate src/theme/theme.ts from Design_System.html and wire font
loading at app root.

Scope:
- Parse :root CSS variables from Design_System.html
- Generate theme.ts capturing the FULL design-system token set verbatim
- Add kit-standard aliases (bg, surface, text, textMuted, primary, primaryOn,
  accent, border, success, danger, etc.) mapping to the closest
  design-system token — so existing kit components keep working
- Extract component anatomy (button height/padding, card padding, input
  height/padding/radius) from Design_System.html into theme.ts
- Copy font files to assets/fonts/ if not already there
- Wire expo-font loading at app root — app waits for fonts before rendering
- Update app.json assetBundlePatterns if needed

Out of scope:
- Modifying any existing screen files (theme.ts wiring only)
- Building any new components (Goals 1–3 do that)

Rules (non-negotiable):
- theme.ts is the SINGLE source of truth for colors, fonts, spacing, radii,
  shadows. No inline hex/font/spacing anywhere else after this prompt.
- Preserve EVERY Design_System.html token, even ones not currently used
  anywhere. Lossy translation is forbidden.
- Kit-standard aliases must map to the closest design-system equivalent —
  document the map explicitly in Phase 1 for my approval.
- All values must be React Native compatible:
    - CSS box-shadow strings → RN shadow API (shadowColor + shadowOffset +
      shadowOpacity + shadowRadius + elevation for Android)
    - Strip "px" suffix from numeric values
    - Hex colors stay hex
    - rgba(...) stays rgba — RN accepts this format
- Spacing scale: include ALL values from Design_System.html (e.g. 4, 8, 12,
  16, 20, 24, 32, 40, 48 if present). Do not collapse to the kit default
  4/8/12/16/24/32/48 if the design system has extras.
- Type scale: minimum 6 steps (xs/sm/base/lg/xl/2xl). Map design-system
  font sizes to these slots. If the design system has more (e.g. 3xl, 4xl,
  display-1, display-2), include them.
- Fonts: copy actual font files into the repo. NEVER reference remote URIs
  or system fonts as fallback for the brand font (system fonts in the
  fallback chain for body text is OK).
- TypeScript: single export, fully typed. The theme object must have a
  precise type so `theme.colors.bgBase` autocompletes.

Build phases — STOP between each:

Phase 1 — Audit + propose
- List every :root CSS var grouped by category (surface, border, text,
  accent, feedback, type families, type scale, spacing, radius, shadows)
- List every font file required + confirm it's present
- List component anatomy hints found in the HTML (button heights, card
  padding, etc.) that should land in theme.ts
- Propose the kit-standard alias map:
    bg          → ?
    surface     → ?
    text        → ?
    textMuted   → ?
    primary     → ?
    primaryOn   → ?
    accent      → ?
    border      → ?
    success     → ?
    danger      → ?
- Flag any ambiguity (e.g. multiple design-system tokens that could map to
  the same kit alias — pick the best, explain why)
STOP for my approval.

Phase 2 — Write src/theme/theme.ts
After approval, generate the file:
- Full design-system token set (verbatim names from HTML, camelCased for TS)
- Kit-standard aliases under colors (so theme.colors.bg, theme.colors.primary
  etc. resolve to the right design-system token)
- Component anatomy: theme.components.button, theme.components.card,
  theme.components.input — sizes/paddings/radii pulled from Design_System.html
- typeScale, spacing, radii, shadows objects
- Fonts object with display + sans family names
- Type the export so consumers get autocomplete

Phase 3 — Wire fonts
- Copy font files from app-references/fonts/ to assets/fonts/ if not there
- Wire expo-font loadAsync at app root (App.tsx or root layout) — app
  shows a splash/loading state until fonts ready
- Update app.json assetBundlePatterns to include assets/fonts/* if not
  already inclusive

Phase 4 — Smoke test
Build ONE disposable test screen at src/screens/_theme-smoke.tsx with:
- Display heading in display font using theme.fonts.display + theme.typeScale['2xl']
- Body paragraph in sans font using theme.colors.textSecondary
- Primary CTA button using theme.colors.primary background + theme.colors.primaryOn text
- Surface card with theme.colors.surface background + theme.colors.border border
- Three feedback badges (success/danger/warning) using feedback tokens
- Apply the card shadow token to one element
Wire it as a temporary entry point.
Run `npx expo start`, confirm:
- Fonts load
- All tokens render
- Shadow renders correctly on iOS
Run `npx tsc --noEmit` — must pass.
Verify: `grep -rE "#[0-9a-fA-F]{6}" src/ | grep -v theme.ts` returns ZERO.

Phase 5 — Cleanup
- Delete src/screens/_theme-smoke.tsx
- Revert entry point to whatever it was before the smoke test
- Confirm theme.ts is the only place hex/font/spacing literals live

Final handoff:
- File: src/theme/theme.ts
- Fonts at: assets/fonts/<list>
- App root font loading wired in: <file path>
- Full alias map (for Goals 1–3 to reference):
    bg → ?, surface → ?, text → ?, etc.
- Spacing scale used: <list>
- Type scale used: <list>
- Anything that didn't map cleanly + how it was resolved

Terminal commands you produce must assume the terminal is already in the
repo root — never prefix with cd <repo>. cd is only acceptable to move
into a subdirectory of this repo.

When complete, return a summary of what you changed, files touched, and any
issues encountered.
````

---

## Prompt 1 — Goal 1: Onboarding scaffold

Run after `design-to-theme` checkpoint passes. Builds the first 5–8 onboarding screens to prove the foundation.

````
SKILLS: Use clone-spec, building-native-ui, screen-wiring, and design-consistency
skills. Run app-store-approval as the final audit step.

Read CLAUDE.md, app-references/clone-spec.md, src/theme/theme.ts, and
ONBOARDING_PATTERNS.md.

PRECONDITIONS — STOP if any fail:
- app-references/clone-spec.md must exist
- Open Questions section in clone-spec.md must be fully resolved
  (no "[needs answer]" markers remaining)
- src/theme/theme.ts must exist with tokens populated from
  app-references/Design_System.html
- assets/fonts/ must contain the font files referenced in theme.ts

---

YOUR JOB — GOAL 1 of 3: Build the onboarding scaffold.

Scope:
- Build the first onboarding screens from clone-spec.md, stopping at the first
  natural break. "Natural break" is whichever comes first:
    (a) Just before the first quiz question (intro / value-prop only)
    (b) Just after the first quiz answer is captured + persisted
        (proves the state layer works)
  Pick (b) if (a) would be fewer than 5 screens. Aim for 5–8 screens total.
- Wire the OnboardingFlow scaffold using the kit's existing pattern.
- Set MAX_STEP to the TOTAL onboarding screen count from clone-spec.md —
  not Goal 1's count. Progress bar must reflect the full flow.
- Mount KeyboardHideButton at app root.

Out of scope:
- Rest of onboarding (Goal 2)
- Paywall, review modal, MainAppShell (Goal 2 + 3)
- Real auth, payments, external APIs (LATER.md)

Rules (non-negotiable):
- One screen per file under src/screens/onboarding/.
- Reuse OnboardingShell + OnboardingHeader + GradientBorderButton from kit.
- theme.ts is the only source for colors, fonts, spacing, radii, shadows.
  No inline hex, no inline font names, no off-scale spacing.
- Copy is verbatim from clone-spec.md — do not paraphrase.
- Layout patterns from clone-spec.md are intent. Use theme.components.*
  anatomy for actual sizing (button heights, card padding, etc.).
- AsyncStorage key for onboarding state: 'onboarding_state' (single object).
- If a screen references an image the spec couldn't extract, use a themed
  placeholder and add to LATER.md "replace with real asset".

Build phases — STOP + self-check between each:

Phase 1.1 — Plan
Read clone-spec.md fully. Output:
- The Goal 1 endpoint screen (natural break per scope above)
- List of screens to build in Goal 1 with their clone-spec IDs
- Anything ambiguous that wasn't caught in Open Questions
STOP for my approval.

Phase 1.2 — Theme wiring smoke test
Build ONE screen (whichever is screen-1 per spec) fully wired with theme.ts.
Show me the file. Confirm fonts load, theme tokens render, no inline values.
STOP for my approval.

Phase 1.3 — Build remaining Goal 1 screens
For each screen in Phase 1.1's list, in spec order:
- Create screen file
- Lay out per spec pattern using theme tokens + component anatomy
- Wire copy verbatim
- Wire interactive elements with spec'd transitions
- For inputs: write to AsyncStorage 'onboarding_state' on action
NO stops between individual screens — build through to Goal 1 endpoint.

Phase 1.4 — Wire the flow
- OnboardingFlow handles navigation between built screens
- Top progress bar reflects MAX_STEP (total onboarding count)
- Forward + back nav works for built screens
- Final Goal 1 screen shows placeholder "more coming" state — DO NOT
  route to MainAppShell yet

Phase 1.5 — Self-check + App Store audit
Run /skill self-check.
Run /skill app-store-approval against Goal 1 work. Flag P1 rejection
risks (privacy strings, ATT, permissions). P2 issues → LATER.md.
Run `npx tsc --noEmit` — must pass.
Verify: `grep -rE "#[0-9a-fA-F]{6}" src/screens/onboarding/` returns zero.
Verify: `grep -r "uri: 'http" src/` returns zero.

Final handoff:
- Terminal command: `npx expo start`
- What I should see: screen-1 from clone-spec.md
- Total Goal 1 screens built: <N> (screen-1 through screen-<N>)
- AsyncStorage write tested at screen: screen-<N>
- App Store P1 issues surfaced
- LATER.md additions

Terminal commands you produce must assume the terminal is already in the
repo root — never prefix with cd <repo>. cd is only acceptable to move
into a subdirectory of this repo.

When complete, return a summary of what you changed, files touched, and any
issues encountered.
````

---

## Prompt 2 — Goal 2: Rest of onboarding + paywall + MainAppShell stub

Run after Goal 1 checkpoint passes.

````
SKILLS: Use building-native-ui, screen-wiring, design-consistency.
Run app-store-approval as the final audit.

Read CLAUDE.md, app-references/clone-spec.md, src/theme/theme.ts,
ONBOARDING_PATTERNS.md, and existing onboarding screens in
src/screens/onboarding/.

PRECONDITIONS — STOP if any fail:
- Goal 1 complete (onboarding scaffold runs on Expo Go)
- AsyncStorage 'onboarding_state' write confirmed working in Goal 1

---

YOUR JOB — GOAL 2 of 3: Complete the onboarding + paywall + handoff to MainAppShell stub.

Scope:
- Build all remaining onboarding screens from clone-spec.md (where Goal 1
  stopped) through to MainAppShell handoff
- Quiz screens: write to 'onboarding_state'
- Personalization screens (reflection, summary, "your plan", etc.): read
  from 'onboarding_state' and inject user-specific content per spec
- Paywall screens per spec — VISIBLE skip link on every variant.
  No real payment wiring. RevenueCat → LATER.md.
- Review modal fires at the climax screen per spec
  (expo-store-review.requestReview()) — NOT at the end of the flow
- Permission prompts wired per spec with Info.plist strings approved in
  clone-spec.md Q4
- MainAppShell STUB only — 2–3 tabs with placeholder content (Goal 3
  builds the real main app)
- Auth screens: per clone-spec.md Q5 decision. Default = LATER.md
  (Local profile, no auth). If user chose otherwise, follow spec.

Out of scope:
- Functional main-app features (Goal 3)
- Real payment wiring (LATER.md)
- Real auth backend (LATER.md per Q5 default)

Rules (non-negotiable):
- All Goal 1 rules carry forward — theme.ts only, one screen per file,
  copy verbatim, pattern not pixels.
- MAX_STEP unchanged (already set to total in Goal 1).
- Paywall: every variant has visible skip CTA.
- Review modal: ONE trigger, at the climax screen per spec.
- Permission prompts: native iOS via Expo APIs, strings from spec.

Build phases — STOP + self-check between each:

Phase 2.1 — Plan
List remaining screens to build (Goal 1 endpoint+1 through last onboarding
screen). For each: clone-spec ID, type, state read/write, whether it's the
climax (review modal trigger). Flag spec ambiguities not caught in Goal 1.
STOP for my approval.

Phase 2.2 — Build remaining quiz/onboarding screens
In spec order. Create screen, wire copy, wire state, wire transitions.
No stops between screens.

Phase 2.3 — Personalization screens
Build screens that read from 'onboarding_state' and inject user values.
Verify each handles empty state without crashing.

Phase 2.4 — Paywall(s) + skip + review modal trigger
- Build paywall variants per spec with visible skip
- Skip → next paywall variant OR MainAppShell stub if last
- Wire review modal trigger at climax screen
- Add RevenueCat note to LATER.md

Phase 2.5 — Permission prompts
Wire iOS permission prompts per spec. Confirm Info.plist strings match
clone-spec.md Q4 answers.

Phase 2.6 — MainAppShell stub
Build 2–3 tab bottom navigator with placeholder content per tab.
Wire OnboardingFlow → MainAppShell after final paywall/skip.

Phase 2.7 — Self-check + App Store audit
Run /skill self-check.
Run /skill app-store-approval. Flag P1 risks (paywall compliance,
permission strings, ATT, privacy policy if any sign-up was built).
P2 → LATER.md.
Run `npx tsc --noEmit` — must pass.
Verify: `grep -rE "#[0-9a-fA-F]{6}" src/` returns zero outside theme.ts.
Verify: `grep -r "uri: 'http" src/` returns zero.
Verify: review modal fires ONCE, at climax — not at end.

Final handoff:
- Terminal command: `npx expo start`
- What I should see: screen-1 → completed onboarding → MainAppShell stub
- Climax screen ID (review modal fires here)
- Paywall screen IDs + confirmed skip behavior
- AsyncStorage state shape used for personalization
- LATER.md additions
- App Store P1 issues surfaced

Terminal commands you produce must assume the terminal is already in the
repo root — never prefix with cd <repo>. cd is only acceptable to move
into a subdirectory of this repo.

When complete, return a summary of what you changed, files touched, and any
issues encountered.
````

---

## Prompt 3 — Goal 3: Functional main app

Run after Goal 2 checkpoint passes. Last autonomous goal before manual Stage 7+.

````
SKILLS: Use app-backend-builder, building-native-ui, screen-wiring,
design-consistency. Run app-store-approval as the final audit.

Read CLAUDE.md, app-references/clone-spec.md, src/theme/theme.ts,
existing onboarding + MainAppShell stub.

PRECONDITIONS — STOP if any fail:
- Goal 2 complete (full onboarding → MainAppShell stub runs on Expo Go)
- AsyncStorage 'onboarding_state' fully populated after onboarding completion

---

YOUR JOB — GOAL 3 of 3: Build the functional main app.

Scope:
- Replace MainAppShell stub with full main app per clone-spec.md
- Build all clone-spec.md screens typed `main`, `modal`, `settings`,
  `empty-state`
- Wire the core feature loop per spec (tracker / list / dashboard / whatever
  the app does)
- Read 'onboarding_state' for personalization in main-app contexts
- All state persistence via AsyncStorage (Local Stack Profile)
- Settings screens: Account (placeholder), Notifications, About, Legal
  placeholders pointing to /privacy and /terms (real URLs wired at Stage 8a)

Out of scope:
- External AI / API features (need keys → LATER.md)
- Real payment wiring (LATER.md)
- Push notification scheduling beyond simple in-app reminders (LATER.md)
- Anything not visible in clone-spec.md

Rules (non-negotiable):
- theme.ts only. Copy verbatim. Pattern not pixels.
- One screen per file.
- AsyncStorage keys namespaced: 'app_<feature>' (e.g. 'app_logs', 'app_streak').
- For features requiring external services: build UI shell, scaffold the
  function, return placeholder data, add to LATER.md.
- Settings "Sign out / Delete account" → LATER.md if no auth wired.

Build phases — STOP + self-check between each:

Phase 3.1 — Plan via app-backend-builder
Invoke /skill app-backend-builder. Skill reads clone-spec.md + onboarding,
writes BUILD_PLAN.md with AsyncStorage data shapes, main-app screen
inventory, feature loop description. Show me BUILD_PLAN.md.
STOP for my approval.

Phase 3.2 — Tab navigator + tab shells
Replace MainAppShell stub with real tabs per BUILD_PLAN.md. Each tab
renders skeleton state with no data plumbed yet.
STOP for visual check on Expo Go.

Phase 3.3 — Build screens per tab
For each tab, in priority order (home/main loop first):
- Build all screens in that tab (list, detail, modal)
- Wire AsyncStorage reads/writes
- Wire navigation between screens
- Empty + populated states both work
No stops between screens within a tab. Visual check between tabs OK.

Phase 3.4 — Settings + secondary screens
Build settings tab + any modal/settings screens not yet covered.
Legal placeholders point to /privacy and /terms (real URLs come at Stage 8a).

Phase 3.5 — Self-check + App Store audit (full)
Run /skill self-check.
Run /skill app-store-approval — FULL audit. Surface ALL P1 + P2 issues.
This is the last audit before TestFlight (Stage 13).
Run `npx tsc --noEmit` — must pass.
Run all standard greps (no inline hex, no remote URIs).
Verify: every clone-spec.md screen typed `main`/`settings`/`modal`/
`empty-state` has a corresponding implementation file.

Final handoff:
- Terminal command: `npx expo start`
- Full walkthrough: onboarding → main → core feature loop → settings
- What feature loop now works end-to-end
- What's stubbed and deferred to LATER.md
- App Store P1 + P2 issues to address before TestFlight
- Recommended next stage in PROCESS_GUIDE.md (likely 7 or 11)

Terminal commands you produce must assume the terminal is already in the
repo root — never prefix with cd <repo>. cd is only acceptable to move
into a subdirectory of this repo.

When complete, return a summary of what you changed, files touched, and any
issues encountered.
````
