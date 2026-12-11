---
name: roblox-localization
description: "Use for Roblox localization involving translation tables, LocalizationService, translators, locale changes, localized assets, and translation testing."
---

# roblox-localization

## When to Use

Use for translated UI/game text, locale-aware content, localized images/audio, translation tables, runtime translation, and multi-language QA.

## Decision Rules

- Use localization tables and supported automatic/manual translation workflows as the primary source.
- Use LocalizationService APIs for runtime cases that need scripting.
- Handle locale changes in long-lived sessions.
- Translate complete contextual messages with placeholders rather than concatenating fragments.
- Test text expansion, missing entries, number/date formatting, and right-to-left layouts where relevant.
- Treat machine translation as a draft requiring review.

## Instructions

1. Inventory player-facing text and locale-dependent assets.
2. Keep source strings stable and map them to translation entries.
3. Use helper modules for reusable runtime translation flows.
4. Refresh locale-dependent UI when a player's locale changes.
5. Provide fallback behavior for missing translations.
6. Allow for longer translated text and different layout direction.
7. Keep developer/debug output separate from player-facing text.

## Using References

- `references/localization-tables-and-qa.md`: translation tables, translator APIs, locale changes, and testing.

## Checklist

- Player-facing strings have a localization workflow.
- Placeholders preserve sentence context.
- Missing translations have a fallback.
- Layout supports text expansion.
- Locale changes do not leave stale UI.
