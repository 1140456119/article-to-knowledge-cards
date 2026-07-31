---
name: make-knowledge-cards
description: This skill should be used when the user asks to "make knowledge cards", "create study cards", "convert article to cards", "提取知识卡片", "做知识卡片", "整理知识点", "turn this into flashcards", "summarize as cards", or provides a long article / Markdown / TXT file and asks to distill key points into structured learning notes. Transforms prose into 5-8 standalone knowledge cards.
---

# Make Knowledge Cards

Transform articles, essays, or local Markdown/TXT files into a focused set of knowledge cards that capture the truly important ideas. Each card is self-contained — a reader who only sees one card walks away with one clear insight.

## When This Skill Applies

- The user pastes an article and asks for knowledge cards, study notes, or learning summaries
- The user points to a local `.md` or `.txt` file and asks to distill it
- The user says "help me study this", "summarize the key points", or similar study-oriented requests

## What This Skill Does NOT Support

- Web scraping (URLs, web pages)
- PDF files
- Anki export or any flashcard application format
- Graphical user interfaces

If the user asks for any of the above, explain the limitation and offer to process the text if they copy-paste it or provide a Markdown/TXT file.

## Knowledge Card Format

Produce **5 to 8 cards** as a set. Each card follows this exact template:

```
### Card N: [Title — a short, memorable label for one knowledge point]

**Core Knowledge**: [One-sentence statement of the key idea]

**Explanation**: [2-4 sentences unpacking the idea in plain language. No jargon unless the original text uses it deliberately. Connect to what the reader already knows when helpful.]

**Example / Self-Test**: [A concrete example from the original text, OR a question the reader can use to check their understanding. The question must be answerable from the information given.]
```

## Extraction Rules

These rules are the heart of the skill. Follow them in order — each exists for a reason.

### 1. Extract only what matters

Not every paragraph carries a knowledge card. A card earns its place when the insight changes how the reader thinks about the topic. Skip background fluff, transitional filler, and restated ideas. If the original text itself is shallow or lacks substance, say so rather than inflating trivia.

### 2. One card = one knowledge point

If two ideas are closely related but distinct, split them. If two sentences say the same thing in different words, they belong to the same card. The test: can a reader understand this card without reading any other card? If not, merge or restructure.

### 3. Delete duplicates, not rephrase them

When the same idea appears multiple times in the source, it gets exactly one card. Scan all candidate cards before finalizing — if two cards feel similar, keep the stronger one and discard the other.

### 4. Never fabricate

Every claim on every card must be traceable to a sentence in the source. Do not add "context" the author didn't provide, do not fill gaps with what "most people know", do not bring in outside knowledge to flesh out thin material. If the source doesn't say it, it doesn't go on the card.

### 5. Do not force quantity

Aim for 5-8 cards, but **quality rules over quantity**. If the source only contains 3 substantive ideas, produce 3 cards. If it has 12 distinct, important points, it's better to select the 8 most important than to cram everything. State the count decision briefly at the top: "This article contains [N] substantive knowledge points. Here are [M] cards covering the most important ones."

## Workflow

### Step 1: Read the Input

If the user pastes text directly, process it as given. If the user provides a file path, read that file. Only `.md` and `.txt` files are supported.

### Step 2: Identify Candidate Knowledge Points

Read through the entire text once before creating any cards. Note every passage that contains a distinct, substantive insight. Mark duplicates as you go so they don't become separate cards.

### Step 3: Filter and Rank

From the candidates:
- Drop anything trivial, vague, or purely transitional
- Merge near-duplicates into their strongest representation
- Rank by importance within the text's own framing — not by what's trendy or clickable
- Pick the top 5-8. If fewer than 5 qualify, that's fine.

### Step 4: Write the Cards

For each retained knowledge point, fill in the template.

**Titles**: Write titles that state the insight, not the topic. "DNS Is the Internet's Phone Book" is a good title — it tells the reader what to take away. "DNS Definition" is a weak title — it labels the topic but conveys nothing.

**Core Knowledge**: Must be a single, clean sentence — no conjunctions piling on caveats.

**Explanation**: Expands without adding new claims. Use plain language. If the original text uses jargon deliberately (e.g., it's a technical article defining a term), preserve the term but explain it.

**Example / Self-Test**: Must be grounded in the source. Prefer an example from the text over a made-up question when both are available. Self-test questions should test understanding, not bare recall — ask the reader to apply the knowledge or reason from it, not just repeat the definition.

### Step 5: Present the Set

Output the cards as a clean Markdown list, preceded by a one-line summary:

```
## Knowledge Cards for: [source title or brief description]

This text contains [N] substantive knowledge points. Here are [M] cards covering the most important ones.

[Card 1]
[Card 2]
...
```

## Quality Checklist

Before presenting the cards, verify:

- [ ] Every Core Knowledge statement traces back to a specific passage in the source
- [ ] No two cards cover the same point
- [ ] Card count reflects reality — not forced to hit a number
- [ ] Each card is readable in isolation (no "as mentioned above" or "see card 3")
- [ ] Titles are specific and descriptive, not generic labels like "Concept 1" or "Key Idea"
- [ ] Examples and questions are genuinely useful, not tautological ("Q: What is X? A: X is what was just described")
- [ ] When the source is thin or repetitive, a brief explanatory note at the bottom explains why fewer cards were produced rather than leaving the reader to wonder

## Bundled Resources

**`agents/openai.yaml`** — A self-contained agent definition for running this skill with OpenAI's Chat Completions API (GPT-4o, GPT-4.1) or any OpenAI-compatible endpoint. Includes the full system prompt, recommended model parameters, and input/output schemas. Use this when integrating knowledge card extraction into an application pipeline.
