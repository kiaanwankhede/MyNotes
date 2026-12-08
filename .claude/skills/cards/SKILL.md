---
name: cards
description: Create or update the written flashcards for one chapter of the study notes (books/<book>/cards/<chapter>.md), from the chapter text only. Shows the draft cards first and writes the file only after Hitesh approves them. Use when Hitesh types "/cards <book> <chapter>" or asks for cards for a chapter.
---

# Cards for one chapter

The reader's 🃏 Cards button already builds a deck from a chapter's interview Q&As, glossary terms and facts. This skill adds **written cards**: a Markdown file per chapter that the reader shows first in the deck and counts on the #lines page.

## Input

A book and a chapter, in any form: `sap-btp btp-identity-trust-federation`, `SAP BTP chapter 10`, `the identity chapter of SAP BTP`.

- Book: match the slug or title in `books.json`.
- Chapter: match the id, the title, or the number, which is the chapter's position among the non-heading entries of `books/<slug>/SUMMARY.md` (README.md doesn't count).
- If the match is ambiguous, ask once. Never guess a chapter.

## Where the cards live

`books/<slug>/cards/<chapter-id>.md`. One file per chapter. Create the `cards` folder if the book has none.

## File format (exact)

```
# Cards: <chapter title>

Written 8 Dec 2026 from sections 10.1 to 10.10.

### Why does every new BTP account trust accounts.sap.com? <!-- 10.2 -->
- It is the SAP ID service, SAP's own Cloud Identity Services tenant
- Every global account and subaccount trusts it out of the box, so the first admin can log in
- Cost: every user needs an sap.com account, which companies don't want

### <next question> <!-- <section> -->
- ...
```

- Each card is one `### ` heading (the front) followed by the back: 1 to 4 bullets, each one line.
- The `<!-- … -->` comment at the end of the heading is the section number or short heading; the reader shows it on the card so the reader knows where to re-read.
- The front text is the card's key. Progress in the reader (knew it / didn't know, due dates) is kept only while the wording stays the same.
- Line endings: the same as the chapter file (the SAP books use CRLF). Write with Python, reading the chapter's bytes to detect them.

## What makes a good card

- The front is a real question or prompt, under 120 characters, one idea, answerable from the chapter alone. "Name the three…", "When do you pick…", "What breaks if…" are fine. Never copy a sentence as the question, never put the answer in the question.
- The back gives the exact term, number, path, rule or reason the chapter gives. No facts the chapter doesn't have. Code only when the point is the code (a flag, a one-liner).
- Mix the kinds: definitions, why, how-to paths, pitfalls and warnings, comparisons (X vs Y, which one when), numbers and limits.
- Walk the numbered sections in order. Every section with teachable content gets at least one card; a dense section gets three or four. Skip "Added by Claude", the interview corner, the cheat sheet, recap, practice, "How this chapter was checked" and sources. The interview Q&As and glossary terms are already cards, so don't repeat them.
- 15 to 40 cards for a normal chapter, fewer for a short one.
- No names, emails, IDs or account names from screenshots. Nothing from outside the chapter; current-state claims stay as the chapter words them.

## Updating an existing file

- Read it first. Keep a card's front unchanged when its answer is still right; fix the back if the chapter changed. Remove cards whose content left the chapter. Add cards for new or changed sections.
- Append a line after the "Written …" line: `Updated 9 Dec 2026: <what changed>.`

## Steps

1. Resolve the book and chapter. Read the chapter in full, and the existing cards file if there is one.
2. **Draft the cards and show them in chat before writing anything.** List every card, numbered, as `front — back bullets — section`. For an update, mark each card as *kept*, *changed* or *new*, and list the cards you would remove. Add one line with the count and the sections covered.
3. **Wait for feedback.** Hitesh may approve, drop cards by number, reword a question, ask for more on a section, or ask for fewer. Apply the feedback, show only the changed cards again if the changes were large, and go on only when he says the set is fine. Never write the file on your own judgement.
4. Write the file with the approved set.
5. Check it with Python: count the `### ` headings; flag fronts over 120 characters, duplicate fronts, and cards with no bullets. Fix and re-run until clean.
6. Reader check: `preview_start` with name `notes-site`, open the chapter, press Cards, and confirm the deck says "N written cards" and the first card is a written one. Reload the page first if the reader still shows the old count.
7. Commit on a branch named `cards-<slug>-<chapter-id>` with the message `Cards: <book title> › <chapter title> (<N> cards)` and the session's commit trailer. Do not push: ask "Push the cards for <chapter> to main?" and push only on "Push" (fast-forward main, rebase on origin/main, push).
8. Report in a few lines: the number of cards, the sections covered, and anything left out. The master sheet is not touched: cards are not a source item.

## Not in scope

Cards from the reader's highlights are not built. Nothing is written into the highlights repo.
