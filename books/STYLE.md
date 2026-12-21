# Chapter style guide (reader v2)

Every chapter in every book follows this. The reader (`index.html`) and GitHub both render it.

## Building blocks

| Block | Markdown | Renders as |
|---|---|---|
| At a glance | `> [!NOTE]` + first line `> **📍 At a glance**` | Blue box |
| Tip | `> [!TIP]` | 💡 green box |
| In production | `> [!IMPORTANT]` + first line `> **🏭 In production**` | Purple box |
| Pitfall | `> [!WARNING]` | ⚠️ amber box |
| Security | `> [!CAUTION]` | 🔒 red box |
| Diagram | a ` ```mermaid ` code block (`flowchart`, `sequenceDiagram`, `stateDiagram-v2`) | Drawn diagram |
| Interview answer | `<details class="qa"><summary>Question</summary>` + blank line + bullets + blank line + `</details>` | Click to reveal |
| Verified | `✅ *Verified: what was run (details at the end).*` | One short line |
| Output | a ` ```output ` code block right under the code that produced it | Dark box labelled OUTPUT |

- A bold first line inside a callout becomes its title.
- Leave a blank line after `<summary>…</summary>` and before `</details>`, or the bullets will not render.

## Chapter shape

1. Title, then a one-line italic subtitle
2. **📍 At a glance** box: you will learn, you will build, level, time, builds on
3. **After this chapter you can** bullets
4. Numbered concept sections (`## N.1 …`):
   - bullets, with no paragraph longer than two lines
   - a short runnable snippet per concept, followed by its **output** (see Rules)
   - at least **one Mermaid diagram per chapter** (a loop, a flow, a sequence or a state machine)
   - comparison **tables** where they help (options, trade-offs, "pick X when")
   - ⚠️ pitfalls, 🔒 security and 🏭 in-production boxes where they apply
   - ✅ one-line verified marker instead of long "Checked" text
5. **Added by Claude, not from the sources** section (labelled; also end every 🏭 box with *Added by Claude*)
6. **Interview corner:**
   - a "What interviewers listen for" line
   - questions graded 🟢 Basic, 🟡 Intermediate and 🔴 Senior, as collapsible `qa` blocks
   - each answer is 2 to 4 bullets plus one *Stronger answer*
   - one 🧩 design question in a TIP box
7. **Cheat sheet**: one code block or a small table
8. **Recap**, **Practice**, **How this chapter was checked** (full test details live here), **Sources and further reading** (web sources for any industry claim), Previous/Next links

## Rules

- Keep section numbers stable where possible. If they change, update the master's "Where covered" in the same batch.
- **Condensed on request stays condensed.** Where Hitesh had a chapter or a run of sections turned into one table (noted in its "How this page was checked", and usually in an HTML comment above the table), a later pass that re-reads the same lecture, notebook or tutorial adds new facts as bullets in the matching row. It never expands the table back into sections, and never re-adds the screenshots that left with it. Current cases: SAP AI 4.2 (orchestration modules), 5.3 (SDK calls) and 12.4 to 12.5 (prompting in Launchpad and from Python).
- Class-specific sections ("Questions from the class" and the like) stay where they are, polished. They are not removed.
- **Code shows its output** (Hitesh's request, 21 Dec 2026):
  - every snippet that runs something is followed by a ` ```output ` block with what it prints or returns, intermediate steps included (`tool_calls`, `ToolMessage`s, state, stream chunks, the exact error)
  - output never goes inside the code block as `# → value` comments; label the prints instead (`print("finish_reason:", ...)`) so each output line maps to its code line
  - long code is split into steps: step, output, a few bullets on what to notice, then the next step
  - every output block comes from running the code. Where a key is needed, run it offline with a stand-in or scripted model and say so in the ✅ line ("the model's wording is scripted"); never write output by hand. Cut long output with `...` and say what was cut
  - no output block for code that only defines something (a schema, a class, a tool), for file contents, or in the Cheat sheet
  - no output block when the only output would be a real model's wording (a pirate reply, a few-shot answer): a stand-in can't show that honestly. Say so in one bullet instead
  - output that needs a live provider feature (server-side web search) may be the docs' own, in an output block followed by a line saying *from the LangChain docs, not run*
  - the reader styles ` ```output ` blocks (index.html) and skips them for syntax colouring; on GitHub they show as plain code blocks
- Any current-state claim (versions, companies, framework landscape) is web-checked and sourced.
- Emojis only as block markers and level badges, not sprinkled in text.

## Highlights (reader feature, nothing to do per chapter)
- Readers highlight by selecting text and tapping Highlight. Highlights live in the private repo `MyNotes-highlights` (`highlights.json`), not in chapter files.
- A highlight is found again by its exact text plus 40 characters either side, so adding sections or editing nearby lines keeps it.
- **Rewriting a sentence that may be highlighted:** keep the key phrase if the meaning is unchanged. A fully rewritten line moves to "Needs attention" on that page, so mention it in the batch summary.
- Chapter file names are part of the key: renaming a chapter file orphans its highlights, so avoid renames.
- Headings, bullets, table rows and callouts are all highlightable. "★ Marked only" shows just the highlighted lines under their headings.
- **My highlights page** (`#highlights`, also in the chapter menu and the ⚙ panel): every highlight across all books, grouped by book and chapter, with search, book filter, Open in chapter, Remove and Copy all. Chapter titles come from `SUMMARY.md`, so keep titles and file names there accurate.

## Flashcards (reader feature, made on request)
- The 🃏 Cards button builds a deck for the chapter from its interview Q&As, the glossary terms and the current-facts rows that point to it. Nothing to do per chapter.
- A chapter can also have **written cards**: `books/<book>/cards/<chapter-id>.md`, made with the `/cards <book> <chapter>` skill. The reader shows them first, as "Written", and the counts page (#lines) shows how many each chapter has.
- Format: a `# Cards: <chapter title>` heading, a `Written <date> from sections …` line, then one `### <question> <!-- <section> -->` heading per card with the answer as 1 to 4 bullets. The front text is the card's key, so progress is kept as long as the question wording stays.
- Cards come from the chapter text only. Never copy a question from the interview corner (it is already a card), never add facts the chapter doesn't have.

## Project chapters (Projects book)
Project chapters use a write-up shape instead of the lesson shape:
- Title, italic one-line subtitle, then a `> [!NOTE]` **📍 Project card**: Problem, Stack, You practise, Status (honest: class example / run locally / deployed), Level and time to rebuild, Builds on
- A `> [!WARNING]` **Short write-up** box when the material is thin
- An **Architecture** Mermaid diagram right after "What it is"
- The numbered body sections (keep their numbers: the master cites them)
- Unnumbered **From demo to production** table (area · in the project · needed for production)
- Unnumbered **Talking about this project** with a `> [!TIP]` **🎤 60-second pitch** (problem, what I built, key decisions, how I verified it, next or honest limits)
- Interview corner (graded `qa` blocks, senior questions, 🧩 design question), Added by Claude, Cheat sheet (files, commands or design choices), Recap, Practice, How checked, Sources

## Registering a new book (reader)
- Add one entry to `books.json`: `slug` (folder name under `books/`), `title`, `shelf` (Foundations, GenAI & Agents, Projects or SAP; add a new shelf name to `shelves` if needed; leave `shelf` out for a book on no shelf, such as Notes, which the reader lists first with no heading) and a one-line `blurb`.
- The book needs `books/<slug>/SUMMARY.md` and `README.md`. No change to `index.html` is needed; the library page and the "Book ▾" picker read `books.json`.
- Empty shelves are hidden, so the SAP shelf appears when its first book is registered.
