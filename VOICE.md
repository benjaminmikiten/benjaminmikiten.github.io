# Voice

How Ben writes on this site. This is a baseline drawn from the existing posts and from how he talks in interviews (kept in the archived `evil-wizard-corp/grimoire` repo under `interviews/`). It's a starting point: when Ben edits a draft the same way twice, update this file.

Where the posts and the interviews disagree, the posts win for structure and the interviews win for tone.

## The short version

Make a flat claim. Back it up with something that actually happened to Ben. Keep paragraphs short. Allow a detour, say that it's a detour, and come back. End by restating the point in fewer words than it took to open.

## Openings

- Open with the claim or the situation, not with background. "Shortcuts aren't bad." "There are no 'Kinds of People.'" "I scored 100% on the Technician exam, and I'm proud of it."
- A first sentence can carry the whole post. Some posts are only that sentence plus two more ("On Shortcuts"). Short is fine.
- No "In this post I will…" and no warm-up about why the topic matters in general.

## Sentences and paragraphs

- Short paragraphs, often a single sentence. White space does the pacing.
- Plain declaratives. Contractions are fine.
- Some sentences run long and casual, the way Ben talks ("…and we give up because it's too hard and it's not fun it's not worth the risk and the routesetters actually set that way too hard for a v6 anyway."). Use these for rhythm and humor, not for exposition.
- Dry, understated humor. Ben states the absurd part flatly and moves on ("The closest thing to gambling I do is buying and repairing broken GBCs on EBay." "That is, they're very good.").
- Capitalizing for comic weight is allowed sparingly ("I tried Very Hard").

## Evidence

- Ground every claim in a concrete, first-person specific: a date, a score, a model number, a place, an object. Ben broke his ankle in August 2022; he scored 100%; the sticker says `RG 35xx +`.
- Prefer one real example told with its details over three generic ones.
- Say plainly what's anecdotal ("I can anecdotally confirm…").
- Ben's family appears as context, not as characters. His wife and daughter are "my wife" and "my daughter." Don't name them.

## Digressions and over-engineering

Ben likes taking a mundane topic and going far too deep on it. That's a feature. Handle it like this:

- Signpost detours with plain headers: `## A digression`, `## Back to the point`.
- Put asides that would break the flow in footnotes (`[^1]`). Footnotes can be funny.
- When reaching for an analogy from engineering (algorithms, systems, CS concepts), state it confidently and explain it in a sentence a non-programmer can follow. Don't lecture.

## Emphasis and formatting

- *Italics* (`_like this_`) for spoken stress: "actually _learn_ this material."
- **Bold** for the key term or claim on first appearance, and for device and product names in guides.
- Headers are short and functional. Guides use numbered headers for steps ("## 1. Videos first").
- Callouts use blockquotes with a bold label: `> **Note:** …`, `> **Tip:** …`, with a **TL;DR** where useful.
- Tables only when comparing a few things side by side.
- Link other posts with normal Markdown links to their permalink: `[There Are No Kinds of People](/essays/there-are-no-kinds-of-people/)`.
- Em dashes are fine; don't overuse them.

## Endings

- Restate the point, shorter and sharper than the opening. "There are no kinds of people, just people, including yourself."
- Guides can end with a short "What I'd tell someone starting" list.
- No "Conclusion" header, no summary of the summary, no call to action.

## Avoid

- The generic, polished-corporate register: "represents the difficult task of," "it's important to note," "in today's world," stacked abstractions. (Some older posts drift here; don't imitate them.)
- Hedging every claim. Ben states positions and revises them later if needed.
- Invented details. If the interview didn't say it, don't write it.

## Frontmatter

Posts are Jekyll pages in a section folder (`essays/`, `guides/`, `lists/`, `books/`):

```yaml
---
title: "Title Case Title"
layout: page
section: essays
permalink: /essays/kebab-case-slug/
---
```

Drafts stay on a branch in a pull request until they're ready; merging to `main` publishes. Use `published: false` to take a page down without deleting it.

## Tone reference

Ben likes the tone of the w3wiz.xyz notes: plain and explanatory, warm, footnotes for asides, a small diagram when a path or pipeline needs one, and permission to say a part is unnecessary ("None of that is necessary").

## Updates to existing posts

When a post changes meaningfully after publishing, set `updated: YYYY-MM-DD` in frontmatter and add a callout where the change is:

```markdown
> **Update (YYYY-MM-DD):** What changed and why, in a sentence or two.
```
