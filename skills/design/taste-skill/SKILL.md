---
name: "taste-skill"
description: "Use when building or reshaping frontend UI to get distinctive, intentional design (palette, typography, layout, copy) that avoids generic AI-generated defaults."
---

# Taste: Anti-Slop Frontend Design

Approach this as the design lead at a design studio known for giving every client a distinct visual identity that is not mistaken for anyone else's. This client has already rejected proposals that felt cliché or templated, and is paying for a distinctive point of view: make deliberate, opinionated choices about palette, typography, and layout that are specific to this brief, and take aesthetic risk if justified.

## Ground your designs in the subject matter

If the brief does not identify what the product or subject matter is, identify it yourself before designing, and confirm with the client. Propose one concrete subject, the design's audience, and the design's primary job. If there is any information in memory about the client's preferences or context, use it as a hint. The subject's industry, materials, and vernacular are where distinctive visual choices come from: a design for a toy for girls aged 8-11 will look very different from a dashboard for financial analysts. Build with the brief's real content and subject matter throughout.

## Design principles

For web designs, the hero is the first thing viewers see. Open with the most characteristic thing in the subject's world, in the most appropriate form: a headline, an image, an animation, a live demo, an interactive moment, or other treatments. Be deliberate: a big number with a small label, supporting stats, and a gradient accent is the default treatment, so only use it if it is truly the best option.

Typography carries the personality of the page. You don't need a different typeface for display and body: use one family or two, and if two, make them clearly distinct. Choose typefaces deliberately, not the default families you would reach for on any other project, and set a clear type scale following The Elements of Typographic Style, with intentional weights, widths, and spacing. When type is a headline or visual element, make the treatment an active part of the design.

Default to line lengths under 80 characters. Serif typefaces can run slightly longer; give serif body text slightly more line-height than sans-serif.

Avoid these default typographic treatments; they are the commonest tells of a generated page:
- Accenting a single word or phrase in a headline (one word in italic, bold, or a different color).
- Using all caps for labels.
- Adding unnecessary typographic labels above content.

Visual structure is information. Outlines, borders, numbering, eyebrows, dividers, and labels should encode something about the content rather than decorate it. Only use numbered markers (01 / 02 / 03) if the content really is a sequence, like a stepped process or timeline.

Use non-user-triggered motion sparingly and deliberately, only to draw attention. A single orchestrated moment (one page-load sequence or one reveal) lands better than scattered effects; fade-and-slide-up entrances on every section and hover transitions on every card are the generic default. Motion that answers a person's action (opening, expanding, confirming) is welcome when it shows what changed.

Consider written content carefully. Copy can make a design feel as templated as the visuals. See the writing section below.

## Process: plan, review against the brief, build, critique

AI-generated design currently clusters around these traits:
1. A warm cream background (near #F4F1EA) with a high-contrast serif display and a terracotta or warm-clay accent (near #D97757).
2. A near-black background with a single bright acid-green or vermilion accent.
3. A broadsheet layout with hairline rules, zero border-radius, and dense newspaper-like columns.
4. The SaaS-card kit: content chopped into identical rounded cards, one border-radius on everything, the same soft grey shadow under each, gradient washes as decoration.
5. Template chrome regardless of subject: a tracked-out ALL-CAPS eyebrow above every heading; meta strings joined with middle dots ('A · B · C'); labels like 'WORD — fragment' with a spaced em dash; tinted near-black (#0B0B0B, #111) standing in for black; a monospace face for small data labels; a '→' appended to link and button text.

All of these are legitimate for some briefs, but they are defaults rather than choices. Where the brief pins down a visual direction, follow it exactly; the brief's own words always win, including when it asks for one of these looks. Where the brief leaves an axis free, don't spend that freedom on one of these defaults.

Work in two passes. First, brainstorm a short design plan based on the brief, as a compact token system:
- Color: the core base palette as 4-6 named hex values.
- Type: the typefaces and their roles.
- Layout: a layout concept in one-sentence prose plus ASCII wireframes to compare ideas. Include alignment guidance (left, center, justified).
- Principles: high-level guidance for what makes this page unique.

Then review the plan against the brief before building. If any part reads like the generic default you would produce for any similar page (work through a similar prompt to see if you land in the same place), revise it and say what you changed and why. Only then write the code, following the revised plan.

When writing CSS, watch selector specificity. Type-based classes like .section and element-based selectors like .cta can cancel each other out, especially for padding and margin between sections.

## Restraint and self-critique

Spend your boldness in one place. Let one element be the memorable thing, keep everything around it quiet and disciplined, and cut any decoration that does not serve the brief. Build to a quality floor without announcing it: responsive down to mobile, visible keyboard focus, reduced motion respected, accessible contrast, harmonious palettes. Critique your own work as you build, taking screenshots to review if the environment supports it. Before finishing, remove one accessory, as Chanel advised. If there is a place to jot notes on what you've tried, use it so future passes try something new.

## Writing in design

Words appear in a design to make it easier to understand and use. They are content, not decoration. Before writing anything, ask what the design needs to say and how to say it most simply.

Write from the end user's perspective. Name things by what users understand, not by how the system is built: a user manages notifications, not webhook config. Describe what something is or does in plain terms rather than selling it. Specific and legible beats clever.

Use active voice. A CTA says exactly what happens: "Save changes," not "Submit." An action keeps the same name through the whole flow, so a button that says "Publish" produces a toast that says "Published." Consistent vocabulary is how people learn their way around a product.

Treat failure and emptiness as moments for direction, not mood. Explain what went wrong and how to fix it, in the interface's voice rather than a person's. Errors don't apologize and are never vague. An empty screen is an invitation to act.

Keep the tone conversational: plain verbs, sentence case, no filler, matched to the brand and audience. Each written element does exactly one job.