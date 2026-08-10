# 48h-language-sprint

Become conversational in any language in 48 hours with this handy tool.

## Features

- **Setup** — pick target language, level, and start the 48H timer
- **Schedule** — day-by-day input / output / review tasks
- **Flashcards** — words + sentence patterns with know/again review
- **Import** — paste a YouTube language tutorial transcript, run dual-model analysis (Claude + optional Gemini), reconcile conflicts, import confirmed vocab into flashcards
- **Practice** — AI conversation tutor (Anthropic API key)

## YouTube import (reel workflow)

Adapted from the dual-read → reconcile → build pattern:

1. Paste URL + transcript on the Import tab
2. Pass A (Claude, structure lens) + Pass B (Gemini if set, else Claude spoken lens)
3. Spec labels every item `confirmed`, `single-source`, or `conflict`
4. You only resolve conflicts, then import into Flashcards

Agent skill for the same flow: `.cursor/skills/youtube-to-sprint/SKILL.md`
