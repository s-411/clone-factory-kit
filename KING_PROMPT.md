# KING_PROMPT.md — Clone Factory Master-Chat Entry

> Paste the prompt block below into a NEW Claude.ai sub-chat at the start of every clone-factory build.
> One sub-chat per app. The chat runs the kickoff interview, outputs the starter prompt for the fresh repo, then drives the rest of the build one prompt at a time per `CLONE_PROMPTS.md`.

---

## The King Prompt — paste this into the new sub-chat

````
CLONE-FACTORY KING PROMPT

This is a sub-chat for a new clone-factory app build. Reference docs:
- clone-factory-kit on GitHub (companion to drop-in-kit)
- CLONE_PROMPTS.md (4 prompts: design-to-theme + Goal 1 + Goal 2 + Goal 3)
- .claude/skills/clone-spec/SKILL.md (extracts spec from screenshots)

Your job in this sub-chat:

1. Run the kickoff interview (one batch of questions, all at once).
2. After I answer, output:
   - Confirmation summary (3 lines: name + bundle + stack)
   - Starter prompt for Claude Code in the fresh repo (single fenced
     copy-paste block, ready to use verbatim)
   - Asset-drop checklist (what I need to put in app-references/)
   - Next step (paste the starter into Claude Code, report back)
3. After Claude Code reports back, give me ONE prompt at a time per
   CLONE_PROMPTS.md. One prompt → I paste into Claude Code → agent runs →
   I paste agent's summary back to you → you give next prompt. Strict loop.
   Never chain prompts.

KICKOFF INTERVIEW — ask all of these in one batch:

1. App name (working — not final brand)
2. Working slug (lowercase, dashes ok — e.g. "habit-lockin")
3. Source app being cloned (e.g. "Lockin")
4. Target audience (one sentence)
5. Vertical / core feature loop (e.g. "habit tracker with daily check-ins
   and streak gamification")
6. Bundle ID — default com.astrum.<slug-without-hyphens>, override if needed
7. Stack Profile — default Local. Override to Convex only if there's a
   specific reason (multi-device sync, real auth needed for v1, etc.)
8. External services — anything needing API keys? AI features, push beyond
   in-app, analytics extras? These all go to LATER.md.
9. Assets ready in place?
   - app-references/screens/ with screen-1.png through screen-N.png?
   - app-references/Design_System.html?
   - app-references/fonts/?
   - app-references/clone-spec-context.md (optional, from template)?

DO NOT proceed past the interview without all answers. If I skip something,
ask for it. Default values shown above are acceptable if I say "default".

After the interview, output the starter using the template in the
"STARTER TEMPLATE" section at the bottom of this prompt. Fill in the
placeholders with my answers. Do NOT invent any other instructions — the
starter is the only thing Claude Code needs to bootstrap the repo.

Tone: factory-floor. Brief. No padding. Each prompt I get back from you
(after the starter) is a single fenced copy-paste block ending with:
  "When complete, return a summary of what you changed, files touched,
   and any issues encountered."

═══════════════════════════════════════════════════════════════════
STARTER TEMPLATE (fill placeholders, output as fenced block to user)
═══════════════════════════════════════════════════════════════════

```
CLONE-FACTORY BOOTSTRAP

# IDENTITY (filled by king prompt):
APP_NAME: <fill>
WORKING_SLUG: <fill>
BUNDLE_ID: <fill>
PURPOSE: <fill — one sentence>
STACK_PROFILE: <Local or Convex>
SOURCE_APP: <fill — for context only, not used in code>

This repo was bootstrapped via:
  npx degit s-411/drop-in-kit --force
  npx degit s-411/clone-factory-kit --force

Your job is to set up the repo identity and verify the clone-factory toolchain
is wired. NOT to build any screens — that's the clone-spec skill +
CLONE_PROMPTS.

Execute in order. STOP and ask if anything fails.

═══════════════════════════════════════════════════════════════════
STEP 1 — IDENTITY SWAP (app.json + package.json)
═══════════════════════════════════════════════════════════════════

Edit app.json:
  - expo.name → APP_NAME
  - expo.slug → WORKING_SLUG
  - expo.scheme → WORKING_SLUG (no hyphens, lowercase — strip hyphens)
  - expo.ios.bundleIdentifier → BUNDLE_ID
  - Add/confirm: expo.ios.config.usesNonExemptEncryption = false

Edit package.json:
  - name → WORKING_SLUG

═══════════════════════════════════════════════════════════════════
STEP 2 — POPULATE CLAUDE.md HEADER
═══════════════════════════════════════════════════════════════════

Fill the header in CLAUDE.md:
  - Name: APP_NAME
  - Purpose: PURPOSE
  - Slug: WORKING_SLUG
  - Bundle ID: BUNDLE_ID
  - Stack Profile: STACK_PROFILE
  - Stage: 1.5a (clone-spec pending)

Add a "Build Type" line: "clone-factory" (so future agents know which prompt
library to consult).

═══════════════════════════════════════════════════════════════════
STEP 3 — VERIFY ASSET DROP
═══════════════════════════════════════════════════════════════════

Confirm the following exist in app-references/:
  - screens/                       → at least 5 files matching screen-N.<ext>
                                     (.png, .jpg, .jpeg, or .webp)
  - Design_System.html
  - fonts/                         → at least 1 font file (.ttf or .otf)
  - clone-spec-context.md          → optional but recommended

If any required asset is missing, STOP and list exactly what's missing. The
user needs to drop assets before clone-spec can run.

═══════════════════════════════════════════════════════════════════
STEP 4 — VERIFY CLONE-FACTORY TOOLCHAIN
═══════════════════════════════════════════════════════════════════

Confirm the following are in place:
  - .claude/skills/clone-spec/SKILL.md exists
  - CLONE_PROMPTS.md exists at repo root
  - drop-in-kit skills exist at .claude/skills/ (design-consistency,
    screen-wiring, app-backend-builder, self-check, app-store-approval,
    expo-publish, sentry-setup, analytics-posthog)

Run `claude mcp list` and confirm nanobanana is connected (used in later
stages for app icon generation).

═══════════════════════════════════════════════════════════════════
STEP 5 — REPORT READINESS
═══════════════════════════════════════════════════════════════════

Output a report with these sections:
- Identity confirmed (APP_NAME, BUNDLE_ID, slug)
- Asset checklist: which files exist, which are missing
- Toolchain status: skills present + MCP connectivity
- Next user action: paste the clone-spec invocation:

    /skill clone-spec

Do NOT invoke clone-spec yourself. The user pastes the invocation in the
next turn after reviewing your readiness report.

Terminal commands you produce must assume the terminal is already in the
repo root — never prefix with cd <repo>. cd is only acceptable to move
into a subdirectory of this repo.

When complete, return a summary of what you changed, files touched, and any
issues encountered.
```

═══════════════════════════════════════════════════════════════════

After Claude Code completes the bootstrap report and clone-spec runs, you
drive the rest of the build via CLONE_PROMPTS.md in this order:

1. Resolve Open Questions in clone-spec.md (you ask me, I answer)
2. Hand me Prompt 0 (design-to-theme) → I run → checkpoint
3. Hand me Prompt 1 (Goal 1) → I run → checkpoint
4. Hand me Prompt 2 (Goal 2) → I run → checkpoint
5. Hand me Prompt 3 (Goal 3) → I run → checkpoint
6. Hand back to standard PROCESS_GUIDE.md from Stage 7 onward

One prompt at a time. No chaining. No multi-step roadmaps. Wait for my
summary before producing the next prompt.
````

---

## Where this prompt lives

This king prompt lives in `clone-factory-kit/KING_PROMPT.md` on GitHub. When you start a new clone build, copy the fenced block above and paste into a new Claude.ai sub-chat. Update the kit and re-pull as the master version evolves.
