# Clone Spec Context

> Optional but recommended. Fill this in before running `/skill clone-spec`.
> The clone-spec skill reads this to disambiguate intent when a screen alone isn't clear.
> Save the filled version as `app-references/clone-spec-context.md` (without `.template`).

---

## App being cloned

- **Name:** <e.g. Lockin>
- **Why this clone:** <one sentence — what makes the source successful>
- **Public reference:** <App Store URL, website, or "N/A">

## Target audience for this build

One paragraph describing who will use this app. Be specific:

- Demographic (age, gender, region if relevant)
- Psychographic / what they care about
- Trigger that brings them to download
- What success looks like for them

## Vertical / core feature loop

One paragraph describing what the app does day-to-day:

- The user opens it and does ___
- Returns because ___
- Sees value through ___

## Notable features that might be ambiguous from screens alone

List anything that's hard to see in static screenshots but central to the app:

- **AI features:** <what model, what they generate, where API keys live>
- **Social features:** <sharing, leaderboards, friends, comments>
- **Subscription tiers:** <what's free, what's paid, trial length>
- **Background behavior:** <push notifications, widgets, lockscreen, etc.>
- **Other:** <anything else screenshots may not reveal>

## Out of scope for v1

What we're explicitly NOT building yet (goes to `LATER.md`). Examples:

- Apple Health / HealthKit integration
- Push notifications (scheduled reminders)
- AI-powered recommendations
- Web companion
- Real auth backend (Local Stack Profile = anonymous device-scoped)
- Real payment wiring (RevenueCat deferred until post-TestFlight)

## Constraints / notes

Anything else the agent should know:

- Licensing concerns (font ownership, brand IP considerations)
- Audience tone (formal / casual / playful / clinical)
- Content rules (any topics to avoid, language guidelines)
- Performance targets (cold start time, animation expectations)
