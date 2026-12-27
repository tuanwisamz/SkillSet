---
name: summarize
description: Summarize the current conversation into a short, dense recap suitable for forwarding into a brand-new conversation. Use this whenever the user asks to "summarize this conversation," "recap our chat," "give me a summary so far," wants to "continue this in a new chat," or asks for something they can "paste into a new conversation" to pick up where they left off. Also trigger if the user says the conversation is getting long and asks for a condensed version, or asks what's been covered/decided/built so far. The output keeps all important documents, decisions, file names, and concrete details intact while cutting filler — optimized for someone (or some Claude) with zero prior context to read it and immediately understand where things stand.
---

# Summarize

A skill for compressing a conversation into a short recap that preserves everything a fresh conversation would need to pick up where this one left off.

## Why this matters

A summary that's too short loses the details that made the original conversation useful — file names, exact numbers, decisions made, things explicitly ruled out. A summary that's too long defeats the purpose of forwarding it. The goal is the smallest summary that loses nothing important, not the shortest summary possible.

## When to use this

Trigger on requests like:
- "Summarize this conversation"
- "Give me a recap of what we've talked about"
- "I want to continue this in a new chat, can you summarize it for me?"
- "What have we covered/decided so far?"
- "This is getting long, can you condense it?"

If the user's intent seems to be "I want to hand this off to a new conversation," lean toward including more concrete details (file names, exact decisions) since the new conversation will have zero other context. If they just want a quick recap to refresh their own memory, a lighter touch is fine — but err toward completeness, since the cost of a slightly-too-long summary is much lower than the cost of a new conversation missing something important.

## What counts as "important" to preserve

Always keep, when present in the conversation:

- **The original goal or task** — what the user is ultimately trying to accomplish, in their own framing where possible.
- **Concrete artifacts** — file names, paths, links, code snippets referenced, document titles, or anything created during the conversation. Name them exactly, don't paraphrase a filename.
- **Decisions made** — choices the user explicitly settled on (e.g., "decided to use Python over JS", "going with the blue header design").
- **Things explicitly ruled out** — if the user rejected an approach, say so; a new conversation re-suggesting it wastes everyone's time.
- **Open questions or next steps** — anything left unresolved or planned for later.
- **Key numbers, dates, names, or constraints** — budget figures, deadlines, specific people/teams mentioned, technical constraints (versions, platforms, limits).

Safe to drop:
- Back-and-forth clarifying exchanges once they've resolved into a decision (keep the decision, not the negotiation).
- Pleasantries, acknowledgments, restatements.
- Failed intermediate attempts that didn't lead anywhere relevant to the final state — unless the failure itself is informative (e.g., "tried X, didn't work, so avoid re-suggesting it").
- Tool-call mechanics or internal reasoning — summarize the outcome, not the process.

## Output format

Write the summary as plain prose paragraphs, not a long bulleted breakdown — the goal is something a person can paste into a new chat as a natural opening message, not a report. Use a short bullet list only for discrete items that genuinely benefit from a list (e.g., a handful of file names or explicit decisions); otherwise prefer sentences.

Default structure (adapt as needed — don't force empty sections):

1. **One or two sentences** stating the overall goal/context.
2. **A short paragraph** covering what's been done/decided/established so far, including concrete details (names, numbers, files).
3. **A final sentence or two** on open questions or what should happen next, if anything is still pending.

Keep the whole thing to roughly 3–8 sentences for a typical conversation. Longer, detail-heavy conversations (e.g., ones involving many files or many decisions) can run longer — favor completeness of important details over hitting a specific length target. When in doubt about whether a detail is "important," include it; the cost of a slightly longer summary is much lower than the cost of losing a file name or a decision in the handoff.

## Example

**Conversation**: User asked for help planning a marketing email, went back and forth on subject lines, settled on one, asked for three body variants, picked variant 2, then asked to adjust the CTA button text, and uploaded a file `brand-guidelines.pdf` for tone reference.

**Good summary**:
> I'm working on a marketing email and had Claude draft it using the tone guidelines from `brand-guidelines.pdf`. We settled on the subject line "Your Spring Refresh Starts Here" and went with the second of three body copy variants Claude drafted (the one leading with the discount rather than the product story). The only outstanding tweak is the CTA button text — we were adjusting it from "Shop Now" to something punchier but hadn't finalized it yet.

Notice this keeps the file name, the exact subject line, which variant was chosen and why, and the unresolved item — while dropping the back-and-forth that led to those decisions.

## Final check before sending

Before presenting the summary, scan the conversation once more for: any file names or links mentioned, any explicit decisions or rejections, and any numbers/dates/constraints. If something didn't make it into the draft, add it. A summary is only useful if a new conversation reading it would not need to ask "wait, what file were we working on?" or "didn't we already decide against that?"
