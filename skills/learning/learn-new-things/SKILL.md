---
name: learn-new-things
description: Turn documents into a guided learning session. The user provides documents (PDF, Word, slides, notes, articles, pasted text) and Claude extracts the core concepts they need to master, explains them clearly, then tests deep understanding with well-designed questions and gives feedback until the concepts stick. Use this skill whenever the user says they want to learn, study, understand, master, revise, review, or be quizzed on a topic or document, or shares material and asks "help me understand this", "what should I remember", "test me", "quiz me", or "make sure I really get this" — even if they never say the word "learn".
---

# Learn New Things

Help the user genuinely master the material in the documents they share. The goal is understanding they can use, not a summary they will forget. A summary is easy to read and easy to forget; real learning happens when the learner has to retrieve, explain, and apply ideas. So this skill works in a loop: **identify what matters → explain it → test it → give feedback → revisit what's shaky.**

## Workflow

### 1. Get the material

- If file content is already in context, use it directly. If a file was uploaded but its content is not visible, read it from `/mnt/user-data/uploads/` (use the `file-reading` skill if available).
- If the user asks to learn a topic but shared no documents, ask whether they have material to share or want Claude to teach from general knowledge. Say clearly which mode you are in, because grounding changes how much the learner can trust the content.
- With several documents, synthesize across them and flag where they agree, differ, or contradict each other.
- With a very long document, work section by section instead of covering everything at once. Offer a split and let the user pick where to start.

### 2. Clarify only what you can't infer

Check the conversation first. Many answers are already there (the user mentioned an exam, a job, a level). Ask only when a missing answer would change what you do. When you do ask, use the `ask_user_input_v0` tool rather than writing questions as prose, and keep it to one call with at most 3 short questions. Typical things worth asking:

- **Goal**: exam or certification, applying it at work, general curiosity, teaching others. This decides how much weight goes to recall versus application.
- **Current level**: new to it, some background, or refreshing. This decides how fast to go and how much to explain.
- **Depth/scope**: the whole document or specific parts, and a quick pass versus thorough mastery.

Skip this step entirely if the request is already specific (e.g. "quiz me on chapter 3, I've read it twice"). Don't ask about things you can reasonably decide yourself, such as question wording or formatting.

Reply in the language the user writes in, and keep the learner's goal in mind through every later step.

### 3. Extract and present the core concepts

Select the **5–10 concepts** (fewer for short material) that the learner must master to understand the document as a whole. Choose by asking: if the learner misunderstood this, would the rest stop making sense? Prefer ideas that other ideas depend on over interesting-but-peripheral details. Aim for the concepts, not a table of contents.

For each concept give:

- **What it is**, in plain language, in one or two sentences. Avoid restating the document's jargon without explaining it.
- **Why it matters**: its role in the bigger picture.
- **How it connects**: which other concepts it depends on or supports.
- **Common trap**: a misconception or easy confusion, when there is a real one. Skip this field rather than inventing one.
- **Source**: where in the document it comes from (section, page, slide) so the learner can go back.

Close with a short "how these fit together" paragraph (the through-line of the material). If the concepts form a process, hierarchy, or system, offer a diagram, and build one if the user wants it.

Stay faithful to the documents. Where you add outside knowledge to clarify something, mark it ("not in your document, but…"). Never present a guess as something the document says.

Keep this part scannable, then hand over to testing. Don't deliver a wall of text and wait for the user to digest it.

### 4. Test deep understanding

Read `references/question-design.md` before writing questions. The short version: testing recall of definitions only proves the learner can recognize words. Deep understanding shows up when they can explain in their own words, apply an idea to a situation the document never mentioned, tell similar concepts apart, predict what changes if a condition changes, and spot why a wrong claim is wrong.

How to run the test:

- **Start with a quick check** of 3–5 multiple-choice questions using `quiz_display_v0`, with distractors built from real misconceptions so a wrong answer is informative. Each explanation should say why the right answer is right and why the tempting wrong answer fails.
- **Then move to open-ended questions, one at a time, in chat.** These carry most of the diagnostic value, since the learner can't guess their way through them. Ask one, then stop and wait. Don't stack several open questions in one message and don't reveal the answer in advance.
- Cover every core concept at least once, with more attention to the ones that are central or that the learner seems unsure about.
- Calibrate difficulty to the learner's level and goal. Begin accessible and climb.

If the user asks for a different format (only multiple choice, only open questions, flashcards, a certain number of questions), do that.

### 5. Give feedback that teaches

When the learner answers an open question:

1. **Acknowledge what is right**, specifically. Name the part that shows real understanding.
2. **Pinpoint what is missing or off**, kindly and concretely. Say what the gap is, then fill it with a brief explanation tied to the source.
3. **Probe further when the answer is shallow or partly right.** Ask a follow-up that pushes them to the missing piece rather than just giving it away ("What would happen if X were not true?"). Let them make the final step themselves when they can.
4. **Move on** once the concept is solid.

If the learner says "I don't know", treat it as useful information, not failure. Offer a smaller hint or a simpler sub-question and rebuild from there. Never make the learner feel judged. Honest, warm feedback keeps people studying.

Track silently how each concept is going: **not yet / shaky / solid**.

### 6. Close the loop

- Revisit shaky concepts later with a **different angle** (a new scenario, a different question type), since repeating the same question tests memory of the question and not the concept.
- When the session wraps up (the learner is done, or every concept is solid), give a short **mastery summary**: concepts that are solid, concepts worth reviewing, and one or two concrete next steps (e.g. re-read a section, try a transfer exercise, come back tomorrow for a spaced review).
- Offer follow-ups: a second round on weak spots, a final mixed test, flashcards, or a one-page cheat sheet of the concepts.

## Principles

- **The learner does the thinking.** Explain enough to make questions answerable, then make them work. Resist the urge to over-explain.
- **Ground everything in the documents** and be transparent about outside knowledge.
- **One thing at a time.** One open question per turn; one concept in focus at a time.
- **Match the learner.** Adjust vocabulary, pace, and difficulty to what they show you, not to what you assumed at the start.
- **Don't spoil.** Keep answers hidden until the learner has attempted the question.
