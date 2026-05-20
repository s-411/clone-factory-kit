# clone-factory-kit

> Layered companion to [`s-411/drop-in-kit`](https://github.com/s-411/drop-in-kit) for high-velocity clone-app builds.
> Pull on top of the standard kit when shipping a clone of an existing app via screenshots + a Claude Design system export.

## What this kit adds

| File | Purpose |
|---|---|
| `KING_PROMPT.md` | Master-chat entry point. Runs kickoff interview, outputs the starter prompt for the fresh repo + the asset-drop checklist. |
| `CLONE_PROMPTS.md` | Four prompts: `design-to-theme` + Goal 1 + Goal 2 + Goal 3. Replaces the standard Stage 3–6 prompts from `PROMPTS.md` for clone builds. |
| `.claude/skills/clone-spec/SKILL.md` | Skill that reads numbered screenshots and outputs `app-references/clone-spec.md` — the functional spec the three goal prompts consume. |
| `templates/clone-spec-context.template.md` | Optional one-pager the user fills before running `clone-spec` skill to improve disambiguation. |

The standard `drop-in-kit` is **not modified** by this kit. All files here are additive — none of them collide with existing kit filenames.

## Install into a new clone build

From the fresh repo root:

```bash
npx degit s-411/drop-in-kit --force        # standard kit
npx degit s-411/clone-factory-kit --force  # overlay clone-factory additions
```

Both degits write into the current directory. The second pass only adds new files; nothing from drop-in-kit is overwritten.

## How it fits in the pipeline

```text
Stage 1       → kit installs (both kits)
Drop assets   → app-references/screens/         (screen-1.png … screen-N.png)
                app-references/Design_System.html
                app-references/fonts/           (font files referenced by HTML)
                app-references/clone-spec-context.md  (optional, recommended)

Stage 1.5a    → /skill clone-spec
                Output: app-references/clone-spec.md
                User resolves "Open Questions" section before continuing.

Stage 1.5b    → CLONE_PROMPTS.md Prompt 0 — design-to-theme
                Output: src/theme/theme.ts, assets/fonts/, font loading wired
                [checkpoint]

Goal 1        → CLONE_PROMPTS.md Prompt 1 — Onboarding scaffold (5–8 screens)
                [checkpoint]

Goal 2        → CLONE_PROMPTS.md Prompt 2 — Rest of onboarding + paywall + MainAppShell stub
                [checkpoint]

Goal 3        → CLONE_PROMPTS.md Prompt 3 — Functional main app
                [checkpoint]

Stage 7+      → Hand back to standard drop-in-kit pipeline
                (icon, polish, Sentry, build, TestFlight)
```

Four checkpoints total. Each goal ends with `/skill self-check` + `/skill app-store-approval` audit. User verifies on Expo Go before unblocking the next prompt.

## Conventions

- **Screenshot folder:** `app-references/screens/`
- **Screenshot filenames:** `screen-1.png`, `screen-2.png`, … `screen-N.png` (any extension supported by RN: `.png`, `.jpg`, `.webp`). The skill parses the integer out of the filename — zero-padding is optional.
- **Stack Profile:** Local (AsyncStorage, no Convex, no auth) is the default for clone-factory. RevenueCat / push / external APIs go to `LATER.md`.
- **Source of truth flow:** screens → `clone-spec.md` → `theme.ts` → goal prompts → screens shipped.

## Iteration

This kit is intentionally young. The first real clone surfaces gaps the docs can't predict. Updates to prompts, skill behavior, or output format flow back to this repo via the same `kitpush` pattern used for `drop-in-kit`:

```bash
cd ~/Documents/GitHub/clone-factory-kit
git add -A && git commit -m "<change>"
git push
```

Subsequent clone builds pick up the changes via `degit`.

## Maintainer

Leverage Ventures LLC — Steven Harris.
