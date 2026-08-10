---
name: youtube-to-sprint
description: Turn a language YouTube tutorial into 48H Sprint flashcards using dual-model video reads, conflict-only reconcile, and import. Use when the user pastes a YouTube link for vocabulary extraction, asks to import a language lesson, or wants the reel-style Claude+Gemini reconcile workflow applied to this app.
---

# YouTube → 48H Sprint

Implements the dual-read reconcile pattern from the Claude Code reel, adapted for this language sprint app.

## Workflow (matches the reel)

1. **Watch / read the video**
   - Prefer `bradautomates/claude-video` (`/watch`) when available so the agent sees frames + transcript.
   - Otherwise ask the user for the YouTube URL and pasted captions/transcript.
2. **Dual read**
   - Pass A: structure / on-screen teaching lens (lists, boards, grammar frames).
   - Pass B: Gemini native watch when available; otherwise a second spoken-usage lens on the same transcript.
3. **Reconcile into one labeled spec**
   - `confirmed` — both passes agree on term + meaning
   - `single-a` / `single-b` — only one pass found it
   - `conflict` — same term, different meaning
4. **Human only checks conflicts** — pick A, pick B, or drop.
5. **Write into the product** — import included items as flashcards (words / sentences) in `index.html` state, not a generic SKILL.md unless the user asked for an agent skill.

## In-app path (no agent tools required)

Point the learner to the **Import** tab:

1. Setup → choose target language
2. Import → paste YouTube URL + transcript
3. Claude key required; Gemini key optional for true dual-model Pass B
4. Run Dual Analyze → review **Conflicts** filter only
5. Import Included → Flashcards

## Agent path (Cursor / Claude Code)

When executing this yourself:

1. Extract or receive the transcript.
2. Produce two independent JSON arrays:
   ```json
   [{"front":"...","back":"...","type":"words|sentences","note":"..."}]
   ```
3. Reconcile with the labels above (normalize fronts before matching).
4. Present only conflicts for user decision.
5. Append resolved cards into the sprint via the Import UI logic, or edit starter data only if the user asked for a code change.

## Do not

- Dump the full transcript into flashcards.
- Auto-resolve conflicts without asking.
- Import duplicates (match on normalized `front`).
- Build a Claude Code skill from a language lesson unless the user explicitly wants an agent skill instead of sprint cards.
